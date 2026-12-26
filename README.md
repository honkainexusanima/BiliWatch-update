# BiliWatch 版本清单

当前版本 **2.9.243**（versionCode 273），YouTube 扩展 1.5。

- Android 常规版（minSdk 24）：https://aka.doubaocdn.com/s/DTLOvlDmmU
- Android lite（minSdk 19）：https://aka.doubaocdn.com/s/4Go37n8ZUB
- Windows x64：https://aka.doubaocdn.com/s/8uOJ2NDmLU
- Debian/Ubuntu：https://aka.doubaocdn.com/s/3oiphQDrq0
- 通用便携包：https://aka.doubaocdn.com/s/4HLMQXSXV0
- macOS Intel：https://aka.doubaocdn.com/s/00URo7uzVe
- macOS Apple 芯片：https://aka.doubaocdn.com/s/MpxRtTk5D5
- 桌面 jar：https://aka.doubaocdn.com/s/ZXw0WAu7ba

应用内「检查更新」读本仓库 `update.json`：比对 `versionCode`，按 `Build.VERSION.SDK_INT` 选 `apkUrl` / `apkLiteUrl`，下载后校验大小与 SHA-256 再交给安装器；桌面版读 `desktop.jarUrl` 与 `jarSha256` 自更新。

本轮（2.9.243）：本地文件页新增「导出」——已下载的视频/音乐/录制长按多选后可导到自选路径：Android 5.0+ 弹系统选目录界面并记住授权，4.4（lite）导到 应用目录/导出；后台复制、只发 toast、重名自动加序号、MIME 按扩展名给对；选中栏按钮改横向可滑动。

完整说明见 [Releases](https://github.com/honkainexusanima/BiliWatch-update/releases/tag/v2.9.243)。
