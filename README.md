# BiliWatch 版本清单

当前版本 **2.9.245**（versionCode 275），YouTube 扩展 1.5。

- Android 常规版（minSdk 24，430,522 字节）：https://aka.doubaocdn.com/s/n8DrerFQei
- Android lite（minSdk 19，438,913 字节）：https://aka.doubaocdn.com/s/Tp0QnF7ubd
- Windows x64：https://aka.doubaocdn.com/s/zc4MxGZEQC
- Debian/Ubuntu：https://aka.doubaocdn.com/s/nE8oKIPnDw
- 通用便携包：https://aka.doubaocdn.com/s/ktopANBPmq
- macOS Intel：https://aka.doubaocdn.com/s/jMaGgg0uQv
- macOS Apple 芯片：https://aka.doubaocdn.com/s/Ty5ZUGZZfo
- 桌面 jar：https://aka.doubaocdn.com/s/nGR4KaG5Pa

应用内「检查更新」读本仓库 `update.json`：比对 `versionCode`，按 `Build.VERSION.SDK_INT` 选 `apkUrl` / `apkLiteUrl`，下载后校验大小与 SHA-256 再交给安装器；桌面版读 `desktop.jarUrl` 与 `jarSha256` 自更新。

本轮（2.9.245）纯瘦身：安装包 434,703 → 430,522 字节，功能与前版完全一致（混淆类提到根包、去重复启动图标、去堆栈打印）。体积已到编译器极限——91% 是 dex，46,186 行代码压到 812 KB。

完整说明见 [Releases](https://github.com/honkainexusanima/BiliWatch-update/releases/tag/v2.9.245)。
