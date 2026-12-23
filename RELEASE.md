# Islet v0.10.2

**Windows 10 / 11 x64** · 屏幕顶边工作台

### 下载与启动

在本页下方 **Assets** 中下载 **Islet-v0.10.2-x64.msi**。安装包未签名。安装后从 Windows 开始菜单打开 **Islet**，按向导选择卡片、停靠方式和本机集成。GitHub 自动生成的 Source code 仅为产品说明页存档。

### 版本亮点

- 前台窗口占据顶边时默认 0.5 秒后缩成 2 像素，支持跨屏点击跟随、全屏避让与设备状态提示。
- 每日简报、全局搜索、速记转日程和提醒中心。开始专注可切换工作场景，结束时自动恢复。
- 中转站支持拖入拖出、临时剪贴板记录和 Windows 本地 OCR。剪贴板默认关闭。
- 音乐队列与视频播放独立成页，支持选集、自动连播和播放进度恢复。
- 可自定义主题、卡片顺序、侧栏分类和拓展卡片。非必需的本机集成可以保持关闭。

### 文件校验

在下载目录打开 PowerShell 并执行以下命令，将结果与下方校验值核对。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Islet-v0.10.2-x64.msi
```

SHA-256　`0518215bef52ff679e613ed349d82051a2587976adb9903bb88c620acc46be7c`

### 使用提示

- 建议先从托盘退出旧版本。数据目录为 `%LOCALAPPDATA%\Islet`。如需从旧版迁移，先备份原数据。
- 视频功能依赖 WebView2 Runtime，图片识别依赖 Windows 本机识别语言。硬件状态显示取决于驱动。
- 天气、在线翻译及视频需要联网。可选校园集成仅读取本机已有数据。


### 致谢

特别感谢 [Adondon2026 的一亩 Muu](https://github.com/Adondon2026/Muu-releases/releases/tag/v0.1.3) 对桌面陪伴和专注记录的启发。交互层级与界面细节还参考了 [Apple Live Activities](https://developer.apple.com/design/human-interface-guidelines/live-activities)、[OpenAI Codex App](https://openai.com/index/introducing-the-codex-app/) 和 [GitHub Primer](https://primer.style/product/getting-started/foundations/color-usage/)。感谢分享桌面灵动岛与文件中转动效的创作者。
