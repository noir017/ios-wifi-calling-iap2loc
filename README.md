# ios-wifi-calling-iap2loc

面向 Agent 与开发者的操作指南（Skill）：在海外通过蓝牙 iAP2 外接 GPS 刷新 `countryd` 国家码并配合 ePDG UDP 代理分流，为限制漫游地使用 WiFi Calling 的海外运营商（如英国 VOXI / Vodafone UK）在 iOS 26/27+ 设备上开启 `WiFiCall`。

## 包含内容

- **原理说明**：为什么 iOS 26/27+ 下传统 DVT 模拟定位无法覆盖 `countryd`，以及 iAP2 外接 GPS 生效的原因。
- **Linux + Windows 蓝牙桥接要点**：BlueZ `ProfileManager1` RFCOMM 阻塞模式处理、CSM `0x1D01` 注入蓝牙传输组件 TLV 17 与校验和重算。
- **端到端操作与保活排查**：定位缓存刷新顺序、`CommCenter` 重注册、防止室内真实 GPS 污染国家码及切卡/添加 eSIM 注意事项。

完整内容见 [`skills/ios-wifi-calling-iap2loc/SKILL.md`](./skills/ios-wifi-calling-iap2loc/SKILL.md)。

## 作为 Agent Skill 安装

支持 Claude Code、Codex、OpenCode 等兼容 `SKILL.md` 目录结构的 Agent：

```bash
git clone https://github.com/noir017/ios-wifi-calling-iap2loc.git
ln -s "$(pwd)/ios-wifi-calling-iap2loc/skills/ios-wifi-calling-iap2loc" ~/.agents/skills/ios-wifi-calling-iap2loc
# 如使用 Claude Code：
ln -s "$(pwd)/ios-wifi-calling-iap2loc/skills/ios-wifi-calling-iap2loc" ~/.claude/skills/ios-wifi-calling-iap2loc
```

或使用 `skills` CLI：

```bash
npx skills add noir017/ios-wifi-calling-iap2loc
```

## 免责声明

本仓库仅提供技术研究与排查文档，不含任何第三方工具二进制或认证密钥。请在遵守当地法律法规及运营商服务条款的前提下使用。

## License

[MIT](./LICENSE)
