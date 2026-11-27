---
name: ios-wifi-calling-iap2loc
description: "在海外通过 iAP2 外接 GPS 与代理分流，为 iOS 26/27+ 设备开启限制漫游地 WiFi Calling（如 VOXI）的完整流程、Linux+Windows 桥接方案与保活排查。"
---

# iOS 海外开启限制漫游地 WiFi Calling（iAP2 外接 GPS + 代理分流）

> 免责声明：本文档仅用于网络协议与定位机制的技术研究。请在遵守当地法律法规及运营商服务条款的前提下使用；本仓库不提供或分发任何第三方工具二进制及认证密钥。

## 适用场景

为限制漫游地使用 WiFi Calling 的海外运营商（如英国 VOXI / Vodafone UK）在 iOS 26/27+ 设备上开启 `WiFiCall`。

## 核心原理

- **为什么 DVT 模拟定位无效**：iOS 26/27 上 `countryd` 会持久化基站国家码（`ServingCellMCC`），且系统配置 `AllowSimulatedLocations = 0`，`pymobiledevice3` 等基于 DVT 的模拟定位无法覆盖 `countryd`，导致 `CommCenter` 判定 `InHomeCountry = false`，只走 XCAP 而不发起 IMS 语音注册。
- **为什么 iAP2 有效**：通过蓝牙 iAP2 协议将电脑伪装为 MFi 外接 GPS 配件下发 NMEA，iOS 将其视为真实外接定位（优先级最高），配合断网清缓存即可将 `countryd` 刷新为目标国家。

## 前置条件

1. **已激活的 SIM/eSIM**：例如 VOXI 新卡必须在英国本地基站完成首次激活；已激活的卡可在海外飞行模式下重连。
2. **UDP 代理出口**：路由器将运营商 ePDG 域名（如 VOXI/Vodafone UK 的 `epdg.epc.mnc015.mcc234.pub.3gppnetwork.org` 或 `*.pub.3gppnetwork.org`，UDP 500/4500）走海外 UDP 代理。
   - **实测补充**：对于 VOXI / Vodafone UK，只要 `countryd` 成功刷新为英国，**并不强依赖英国出口 IP**，常规海外代理节点即可正常完成 ePDG 隧道与 `Voice+Sms` IMS 注册；仅在被运营商拦截时才需切换归属国节点。
3. **运行环境（二选一）**：
   - **有蓝牙的 Windows / macOS**：直接蓝牙配对 iPhone 后运行 [iap2loc](https://github.com/D1ngtalk/iap2loc)（Windows 使用 `iap2loc-windows-x64-bundled.exe`）。
   - **Linux 蓝牙宿主机 + 无蓝牙 Windows 辅助机**：Linux 通过 BlueZ `ProfileManager1` 连接 iPhone 的 iAP2 UUID（`00000000-deca-fade-deca-deafdecacafe`）桥接到 TCP，Windows 跑 `iap2loc --transport tcp`。

## 执行步骤

### 1. Linux + Windows 蓝牙桥接关键细节（无蓝牙 Windows 场景）

- **配对与信任**：Linux 端用 `bluetoothctl`（需 `DisplayYesNo` Agent 自动确认配对码）与 iPhone 完成配对并 `trust`。
- **RFCOMM fd 阻塞模式**：BlueZ `Profile1.NewConnection` 传入的 RFCOMM 文件描述符默认是 **non-blocking** 的，Python 桥接脚本必须显式调用 `rf_sock.setblocking(True)`，否则首次读取会立即触发 `Errno 11 (Resource temporarily unavailable)` 并断连。
- **注入蓝牙传输组件 TLV 17**：`iap2loc --transport tcp` 默认省略参数 17，会导致 iPhone 回复 `0x1D03 IdentificationRejected (17:0B)`。TCP 桥接层需拦截 CSM `0x1D01` 报文，在末尾追加 Group 17（`type="blue"`, `name="blue"`, 6 字节本机蓝牙 MAC），并重算 CSM 长度与 iAP2 Link 头/载荷校验和。
- **验证链路**：先用 `--probe -v` 确认出现 `0x1D02 IdentificationAccepted`，再正式启动持续下发目标国经纬度（如伦敦 `51.5074, -0.1278`；`--duration` 建议设长或不设，避免操作未完成前提前退出）。看到 `0xAA05 AuthenticationSucceeded` 和 `0xFFFA StartLocationInformation` / `0xFFFB` 即表示 iPhone 已采信外接 GPS。

### 2. 手机端切换定位与触发注册

1. 开启**飞行模式**和**蓝牙**。
2. 进「设置 → 隐私与安全 → 定位服务 → 系统服务」，关闭**网络与无线**（防止连 Wi-Fi 后被本地 BSSID 拉回真实国家）。
3. 关闭 **Wi-Fi**、关闭**定位服务**总开关，等待 **10 秒**以上。
4. 仅打开**定位服务**，打开苹果「地图」确认蓝点切到目标城市（此时 `iap2loc` 日志应开始持续发送 `0xFFFB` NMEA）。
5. 重新打开 **Wi-Fi**，等待 ePDG 隧道建立；若状态栏未立即出现 `WiFiCall`，重启 `CommCenter`（`pymobiledevice3 developer dvt pkill --tunnel "" CommCenter`）并在路由器连接表确认出现活跃的 `epdg...:500` / `epdg...:4500` UDP 连接。

### 3. 日常保活、防掉线与切卡注意事项

- **保持定位服务总开关开启（勿关闭保活）**：实测关闭「定位服务」总开关后，虽然能阻止内置 GPS 工作，但一旦断开并重连 Wi-Fi 或重启 `CommCenter`，系统向 `locationd` 查询国家会直接返回 `kUnknown` 并拒绝重新注册 `WiFiCall`。
- **防范室内真实 GPS 污染**：外接 GPS 停掉后，如果室内仍能收到真实 GPS 卫星信号，内置 GPS 拿到本地坐标会把 `countryd` 覆盖回本地国家（路由器上可观察到设备重新连接区域定位域名且不再发起 ePDG 请求）。长期稳住需将设备放在收不到 GPS 卫星的室内深处/屏蔽位置，或常驻蓝牙外接 GPS。
- **保持飞行模式 + Wi-Fi**：勿重新打开「系统服务 → 网络与无线」。
- **切卡 / 加新 eSIM**：支持双 eSIM 的机型在飞行模式下切换或扫码下载纯 Wi-Fi 激活的 eSIM 不会污染 `countryd`；若必须关飞行模式连本地基站，切回飞行模式后重跑一次上述定位刷新流程即可。

## 常见踩坑

- `iap2loc-windows-x64-bundled.exe` 在 Linux Wine 下会因 `ncrypt.dll` 缺 PKCS#8 支持报 `0x80090027`；内置密钥又绑定 Windows `MachineGuid`，无法直接在 Linux .NET 运行，必须使用真实 Windows（或 macOS 自备密钥）完成签名认证。
- BlueZ `ConnectProfile` 为一次性会话：若 TCP 断开，需等旧连接释放（或重启桥接服务）后再发起下一次 `ConnectProfile`。
