# BiliWatch 版本清单

当前版本 **2.9.244**（versionCode 274），YouTube 扩展 1.5。

- Android 常规版（minSdk 24）：https://aka.doubaocdn.com/s/yU7jox6uWX
- Android lite（minSdk 19）：https://aka.doubaocdn.com/s/k4IGBgmWVl
- Windows x64：https://aka.doubaocdn.com/s/8FXuCssECa
- Debian/Ubuntu：https://aka.doubaocdn.com/s/utbYmTBQOx
- 通用便携包：https://aka.doubaocdn.com/s/2EseQmmV7f
- macOS Intel：https://aka.doubaocdn.com/s/5J7SVuVIqN
- macOS Apple 芯片：https://aka.doubaocdn.com/s/JQFBiCNynn
- 桌面 jar：https://aka.doubaocdn.com/s/dlyPEYtTSa

应用内「检查更新」读本仓库 `update.json`：比对 `versionCode`，按 `Build.VERSION.SDK_INT` 选 `apkUrl` / `apkLiteUrl`，下载后校验大小与 SHA-256 再交给安装器；桌面版读 `desktop.jarUrl` 与 `jarSha256` 自更新。

本轮（2.9.244）：下载画质不再卡 720P——4K/1080P60/HDR 只在 DASH 里，现在要高清时自动分轨下载（视频轨 + 音频轨）并用系统 MediaMuxer 合成 mp4；清晰度列表合并 DASH 可用档位；账号权限不足会明确告知降档。

完整说明见 [Releases](https://github.com/honkainexusanima/BiliWatch-update/releases/tag/v2.9.244)。
