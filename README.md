# WindowInterp for macOS · 窗口插帧助手

**Frame interpolation for macOS windows and local videos.** WindowInterp generates intermediate frames to make motion smoother on Apple Silicon Macs. Version 1.7.15 uses FXFG optical flow and Metal for window capture, low-latency games, capture previews and local video playback.

**macOS 窗口插帧与本地视频补帧。** 选中窗口即可开启插帧，覆盖层允许鼠标和键盘继续操作源应用。内置播放器可直接处理本地视频的解码帧。

[Download the latest release · 下载最新版](https://github.com/lrylnx/WindowInterp-Releases/releases/latest)

简体中文 · English · [日本語](docs/languages.md#日本語) · [한국어](docs/languages.md#한국어) · [Español](docs/languages.md#español) · [Français](docs/languages.md#français) · [Deutsch](docs/languages.md#deutsch) · [Português](docs/languages.md#português) · [Русский](docs/languages.md#русский) · [Italiano](docs/languages.md#italiano)

![WindowInterp FXFG 1.7.15 game controls with sample windows](assets/fxfg-game-en.png)

## Features

- **Window frame interpolation.** Select a window and click **Start**. A click-through overlay follows the source while it moves or resizes.
- **Local video frame interpolation.** Open a file in the controller. The player includes seeking, full screen, single-file repeat, folder playback and an optional brightness boost.
- **Refresh synchronization and cadence detection.** WindowInterp estimates source cadence from changes in the captured picture and schedules frames against the display refresh. Seeking and variable-frame-rate playback use media timestamps in the local player.
- **Quality and performance controls.** Games and capture previews offer detail settings from 720p to 1440p. Try 900p HD with Performance flow. Choose Synced for steadier pacing or Fast for lower latency with possible tearing. Video and manual modes offer native processing or a 960p limit. The optional HUD reports real presentation FPS, frame gaps, dropped frames and GPU work.
- **English and Simplified Chinese interface.** The app follows the language macOS selects for it. This release translates the main controls and player. Some diagnostics and less-used messages are still in Chinese.

![WindowInterp playing an animated demo in its local video player](assets/video-player.webp)

## Install and use

1. Download and unzip the release. Move the app to **Applications**.
2. Open the app. The release is locally signed. The release has not been notarized by Apple.
3. Grant **Screen Recording** permission when macOS requests it for window capture.
4. Select a window and click **Start**, or click **Open Video** for a local file.

Requires **Apple Silicon and macOS 15 or later**. Playback smoothness depends on the source cadence, display, resolution and GPU load. Protected video may be unavailable for capture. Quit older versions before opening 1.7.15. Use Control + Option + P to pause or resume and Control + Option + S to start or stop. Moving a window across displays can briefly interrupt presentation.

## 功能

- **窗口插帧**支持目标窗口跟随，可在移动或调整大小时跟随源窗口。
- **本地视频直连**支持进度跳转、全屏、单片循环和同目录连播。
- **显示刷新同步**会估算源节奏并根据显示时点调度。1.7.15 使用 FXFG 光流内核，支持按屏幕时序播放和手动 2× 至 6× 倍率。
- **性能统计**可查看实际呈现帧率、长帧、丢帧和 GPU 开销。视频和手动模式支持原始分辨率或限制到 960p。
- **游戏与采集卡预览**可单独设置 720p 至 1440p 的画面清晰度。建议从性能档和 900p 高清开始。同步优先保持帧间隔均匀，极速可降低延迟，但可能出现撕裂。使用 ⌃⌥P 暂停或继续，⌃⌥S 开始或停止。
- **界面语言**跟随 macOS 的应用语言。主要界面支持简体中文和英文，部分诊断仍为中文。

需 Apple Silicon 和 macOS 15 或更新版本。下载并解压后将 App 放进「应用程序」。使用窗口插帧时，按系统提示授予屏幕录制权限。成品为本地签名，尚未完成 Apple 公证。

[查看简体中文界面截图](assets/fxfg-game-zh.png)

[发布记录](https://github.com/lrylnx/WindowInterp-Releases/releases) · [问题反馈](https://github.com/lrylnx/WindowInterp-Releases/issues)
