<p align="center">
  <img src="OneMuteMic/Assets.xcassets/AppIcon.appiconset/icon_256x256.png" width="128" alt="OneMuteMic icon">
</p>

<h1 align="center">OneMuteMic</h1>

<p align="center">
  Mute your Mac microphone with one click or one global hotkey.<br>
  一个点击，一个快捷键，随时让 macOS 默认麦克风闭麦。
</p>

<p align="center">
  Native macOS menu bar utility · Swift · macOS 13+ · MIT License
</p>

<p align="center">
  <a href="https://linux.do" title="LINUX DO 社区"><img src="https://img.shields.io/badge/LINUX-DO-FFB003.svg?logo=data:image/svg%2bxml;base64,DQo8c3ZnIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyIgd2lkdGg9IjEwMCIgaGVpZ2h0PSIxMDAiPjxwYXRoIGQ9Ik00Ni44Mi0uMDU1aDYuMjVxMjMuOTY5IDIuMDYyIDM4IDIxLjQyNmM1LjI1OCA3LjY3NiA4LjIxNSAxNi4xNTYgOC44NzUgMjUuNDV2Ni4yNXEtMi4wNjQgMjMuOTY4LTIxLjQzIDM4LTExLjUxMiA3Ljg4NS0yNS40NDUgOC44NzRoLTYuMjVxLTIzLjk3LTIuMDY0LTM4LjAwNC0yMS40M1EuOTcxIDY3LjA1Ni0uMDU0IDUzLjE4di02LjQ3M0MxLjM2MiAzMC43ODEgOC41MDMgMTguMTQ4IDIxLjM3IDguODE3IDI5LjA0NyAzLjU2MiAzNy41MjcuNjA0IDQ2LjgyMS0uMDU2IiBzdHlsZT0ic3Ryb2tlOm5vbmU7ZmlsbC1ydWxlOmV2ZW5vZGQ7ZmlsbDojZWNlY2VjO2ZpbGwtb3BhY2l0eToxIi8+PHBhdGggZD0iTTQ3LjI2NiAyLjk1N3EyMi41My0uNjUgMzcuNzc3IDE1LjczOGE0OS43IDQ5LjcgMCAwIDEgNi44NjcgMTAuMTU3cS00MS45NjQuMjIyLTgzLjkzIDAgOS43NS0xOC42MTYgMzAuMDI0LTI0LjM4N2E2MSA2MSAwIDAgMSA5LjI2Mi0xLjUwOCIgc3R5bGU9InN0cm9rZTpub25lO2ZpbGwtcnVsZTpldmVub2RkO2ZpbGw6IzE5MTkxOTtmaWxsLW9wYWNpdHk6MSIvPjxwYXRoIGQ9Ik03Ljk4IDcwLjkyNmMyNy45NzctLjAzNSA1NS45NTQgMCA4My45My4xMTNRODMuNDI2IDg3LjQ3MyA2Ni4xMyA5NC4wODZxLTE4LjgxIDYuNTQ0LTM2LjgzMi0xLjg5OC0xNC4yMDMtNy4wOS0yMS4zMTctMjEuMjYyIiBzdHlsZT0ic3Ryb2tlOm5vbmU7ZmlsbC1ydWxlOmV2ZW5vZGQ7ZmlsbDojZjlhZjAwO2ZpbGwtb3BhY2l0eToxIi8+PC9zdmc+" alt="LINUX DO 社区" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/gongfpp/OneMuteMic?label=License" alt="License" /></a>
  <a href="https://github.com/gongfpp/OneMuteMic/releases/latest"><img src="https://img.shields.io/github/v/release/gongfpp/OneMuteMic?label=Release" alt="Latest release" /></a>
</p>

<p align="center">
  <a href="https://github.com/gongfpp/OneMuteMic/releases/download/v1.0.0/OneMuteMic-1.0.0.zip"><strong>Historical preview v1.0.0</strong></a>
  ·
  <a href="https://github.com/gongfpp/OneMuteMic/releases/download/v1.0.0/OneMuteMic-promo.mp4">Watch demo video</a>
</p>

<p align="center">
  <img src="docs/menubar-toggle.gif" width="720" alt="按下 ⌃⌥M，菜单栏麦克风图标从使用中切换到已静音，再按一次切回">
</p>

---

OneMuteMic 是一个轻量的 macOS 菜单栏工具，用来快速切换系统默认输入设备的静音状态。

不需要打开主窗口。左键点击菜单栏图标即可切换静音，也可以在任意应用中使用全局快捷键。它直接控制默认输入设备，因此使用同一输入设备的会议、语音和录音应用会同步受到影响。

## Features / 功能

- **一键闭麦**：左键点击菜单栏图标直接静音 / 取消静音。
- **全局快捷键**：默认使用 `⌃⌥M`，并提供多个预设组合。
- **自定义快捷键**：可以直接录入自己的组合键。
- **状态可见**：菜单栏图标会跟随当前麦克风静音状态变化。
- **自动跟随默认输入设备**：切换 Mac 默认麦克风后会自动重新读取设备状态。
- **反馈可选**：可开启 / 关闭提示音与系统通知。
- **原生轻量**：使用 AppKit、Core Audio 与系统全局快捷键能力实现，没有常驻主窗口。
- **本地运行**：不会读取或录制音频内容，当前代码也没有网络请求。

## Demo / 演示

按下 `⌃⌥M`，菜单栏图标会在「使用中」（绿）与「已静音」（红）之间切换，再按一次切回：

![菜单栏图标切换演示](docs/menubar-toggle.gif)

仓库 Release 另附一段完整的宣传视频：

**[▶ Watch OneMuteMic demo](https://github.com/gongfpp/OneMuteMic/releases/download/v1.0.0/OneMuteMic-promo.mp4)**

## Install / 安装

### Download / 直接安装

历史预览包（保留原 v1.0.0 附件）：

**[Download historical preview v1.0.0](https://github.com/gongfpp/OneMuteMic/releases/download/v1.0.0/OneMuteMic-1.0.0.zip)**

1. 解压 `OneMuteMic-1.0.0.zip`。
2. 把 `OneMuteMic.app` 拖入「应用程序」文件夹。
3. 启动应用，菜单栏出现麦克风图标。
4. 按 `⌃⌥M` 或左键点击菜单栏图标切换静音。

**v1.0.0 是历史开发预览包。** 它使用 ad-hoc 签名，未开启 Hardened Runtime，未经过 Apple Notarization，并包含 `com.apple.security.get-task-allow=true` 调试 entitlement。该附件保留原样；本次添加 MIT 许可证与文档没有重新构建、签名或公证应用，也不代表重新通过了 Mac 实机或麦克风测试。

建议开发者先审阅源码并在自己的 Mac 上构建。下载预览包前请确认自己信任来源；macOS 的安全提示不应被视为应用已经通过 Apple 安全验证。

### Build from source / 从源码构建

```bash
git clone https://github.com/gongfpp/OneMuteMic.git
cd OneMuteMic
open OneMuteMic.xcodeproj
```

在 Xcode 中选择 **OneMuteMic** Scheme 后运行。也可以执行下面的命令做本地未签名构建：

```bash
xcodebuild \
  -project OneMuteMic.xcodeproj \
  -scheme OneMuteMic \
  -configuration Release \
  -derivedDataPath build/DerivedData \
  CODE_SIGNING_ALLOWED=NO \
  build
```

要求：

- macOS 13 Ventura 或更高版本
- 能打开当前工程格式的 Xcode（`objectVersion = 77`；工程记录的工具版本为 27.0，未声明旧版 Xcode 已验证）

命令行产物位于 `build/DerivedData/Build/Products/Release/OneMuteMic.app`。上述命令只生成本地未签名产物，不生成 Developer ID 签名或已公证的分发包。当前项目没有第三方包依赖。

## Usage / 使用

1. 启动 OneMuteMic 后，它会常驻 macOS 菜单栏。
2. **左键点击图标**：切换麦克风静音状态。
3. **右键点击图标**：打开设置菜单。
4. 默认全局快捷键为 **`⌃⌥M`**。
5. 在 **快捷键 → 自定义快捷键…** 中可以录入新的组合键。

内置预设：`⌃⌥M`（默认）、`⇧⌘M`、`⌃⌥Space`、`⇧⌘Space`、`⌃⌥D`。

菜单中还可以：

- 开启或关闭提示音
- 开启或关闭通知提醒
- 从预设快捷键中快速切换
- 打开 macOS 通知设置

## How it works / 工作方式

OneMuteMic 通过 Core Audio 控制 macOS 当前默认输入设备：

1. 优先使用设备原生的 **Mute** 属性。
2. 如果设备没有可写的 Mute 属性，则尝试通过输入音量实现静音。
3. 当系统默认输入设备发生变化时，重新检测新设备的能力和状态。

因此它不读取麦克风的音频数据，也不会把音频发送到任何地方。

## Compatibility / 兼容性

OneMuteMic 支持 macOS 13+。

大多数暴露标准 Core Audio 输入控制属性的内置麦克风、USB 麦克风和音频设备都可以工作。但部分虚拟音频设备、专业声卡或由厂商驱动完全接管的设备，可能不提供可写的系统静音 / 输入音量属性，此时应用会显示设备不支持静音控制。

在 macOS 26 及更新系统中，如果应用已经运行但菜单栏图标不可见，也请检查「系统设置 → 菜单栏」中 OneMuteMic 的显示权限。

## FAQ

### 为什么快捷键没有反应？

组合键可能已经被 macOS 或其他应用注册。右键打开 OneMuteMic 菜单，进入 **快捷键** 后换一个组合即可。

### OneMuteMic 会监听或录制我的声音吗？

不会。当前实现只读写 Core Audio 的设备控制属性，不读取音频 sample，也没有录音、上传或网络通信逻辑。

### 为什么某个麦克风无法静音？

不同音频设备暴露给 macOS 的 Core Audio 属性并不完全一致。OneMuteMic 目前依赖可写的 Mute 或输入音量属性；不提供这些属性的设备会被标记为不支持。

### 为什么第一次打开会被 macOS 拦截？

v1.0.0 是 ad-hoc 签名的历史预览包，未启用 Hardened Runtime、未经过 Apple Notarization，并保留了调试 entitlement。详情见[安装说明](#install--安装)。后续正式分发包仍需移除调试 entitlement、启用 Hardened Runtime，并完成 Developer ID 签名与 Notarization。

## Development / 开发

项目目前保持很小的原生结构：

```text
OneMuteMic/
├── AppDelegate.swift
├── HotKeyManager.swift
├── MicController.swift
├── ShortcutRecorder.swift
├── StatusItemController.swift
└── main.swift
```

核心职责：

- `MicController`：检测并控制默认输入设备
- `HotKeyManager`：注册系统级快捷键
- `ShortcutRecorder`：录入自定义组合键
- `StatusItemController`：菜单栏 UI、状态和设置

### Validation / 验证范围

当前仓库没有自动化测试 target 或 GitHub Actions 工作流。许可与文档更新只进行源码结构、文件完整性和文档链接检查；没有把 Linux 环境下的静态检查当作 macOS 构建或设备验证。

在 Mac 上提交行为改动前，请检查：

- Xcode 构建与启动，菜单栏图标和菜单是否正常
- 左键切换、默认快捷键、预设和自定义快捷键
- 提示音与通知开关，以及通知未授权的情况
- 默认输入设备切换、无输入设备或不支持控制的设备
- 在实际会议或录音应用中确认静音与恢复输入，不仅观察菜单栏图标

## Roadmap / 下一步

- [ ] Developer ID 签名与 Apple Notarization
- [ ] 登录时自动启动
- [ ] GitHub Actions 构建检查
- [ ] Core Audio 关键逻辑的单元测试
- [ ] 更明确的设备兼容性诊断
- [ ] 中英文界面本地化
- [x] README 核心交互演示 GIF（菜单栏图标切换）
- [ ] 稳定后考虑自动更新

## Contributing

Issue 和 Pull Request 都欢迎。

如果提交设备兼容性问题，建议同时提供：

- macOS 版本
- Mac 型号
- 麦克风 / 音频设备型号
- OneMuteMic 显示的状态
- 是否能在 macOS 系统设置中直接调节该输入设备音量

## License

本项目采用 [MIT License](LICENSE)。

Copyright (c) 2026 gongfpp
