# BiliWatch 版本清单

当前版本 **2.9.242**（versionCode 272），YouTube 扩展 1.5。

- Android 常规版（minSdk 24）：https://aka.doubaocdn.com/s/alsAgR5luM
- Android lite（minSdk 19）：https://aka.doubaocdn.com/s/RBr0CMMKGe
- Windows x64：https://aka.doubaocdn.com/s/Kyd48wo9D3
- Debian/Ubuntu：https://aka.doubaocdn.com/s/UwWlxfhEHo
- 通用便携包：https://aka.doubaocdn.com/s/9kmgQ6d8FV
- macOS Intel：https://aka.doubaocdn.com/s/CvQNqr8VSh
- macOS Apple 芯片：https://aka.doubaocdn.com/s/D5VXQc8kNU
- 桌面 jar：https://aka.doubaocdn.com/s/pkgcpBUz6T

应用内「检查更新」读取本仓库 `update.json`：比对 `versionCode`，按 `Build.VERSION.SDK_INT` 选 `apkUrl` / `apkLiteUrl`，下载后校验大小与 SHA-256 再交给安装器；桌面版读取 `desktop.jarUrl` 与 `jarSha256` 自更新。

本轮（2.9.242）：修电台/电视台列表全空（空结果不再写内存缓存、后台重试三次、内置精简表兜底、页面内可「重新获取」）；修播放器切后台被回收后声音仍在但无界面可操作（主界面「正在播放」条、通知栏关闭=真正停止、销毁收服务）；定时关闭支持指定时刻；音乐加歌单/专辑（播放全部、全部下载带 .lrc）；青听电台 Referer 改 m.qtfm.cn 恢复播放、单源偶发 503 自动重试。

完整说明见 [Releases](https://github.com/honkainexusanima/BiliWatch-update/releases/tag/v2.9.242)。
