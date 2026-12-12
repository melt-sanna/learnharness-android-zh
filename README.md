# LearnHarness 安卓中文独立版

非官方简体中文版本，适用于 **Android 13 及以上的 ARM64 手机**。手机本地运行学习服务，不需要电脑或自建服务器。可使用教学与练习、知识图谱、闪卡和学习路径。

**[下载 r7 安装包（102.6 MiB）](https://github.com/melt-sanna/learnharness-android-zh/releases/download/v0.8.0-r7/LearnHarness-student-mobile-0.8.0-r7-arm64.apk)**　·　[SHA-256 文件](https://github.com/melt-sanna/learnharness-android-zh/releases/download/v0.8.0-r7/LearnHarness-student-mobile-0.8.0-r7-arm64.apk.sha256)　·　[发布记录](https://github.com/melt-sanna/learnharness-android-zh/releases)

## 安装和首次使用

1. 在手机上下载并打开 `.apk` 文件，按系统提示安装。首次启动需要解压应用，请预留足够空间。桌面显示名为 LearnHarness。
2. 在首页点「添加模型服务密钥」，选择服务商并填入自己的 API 密钥，或使用支持的订阅连接，再选择模型。安装包不含付费额度。在线模型需要联网，服务商可能按量计费，并会收到你发给模型的内容。
3. 打开侧栏进入设置。四个内置插件默认可用。学习路径、熟练掌握等七个社区插件已随包提供，首次使用前需自行启用。社区插件可访问应用数据和网络，只启用你信任的插件。

学习记录保存在本机，此版无电脑同步。更新前请备份重要资料。同包名、同签名的 r6 可尝试直接更新。如果系统提示签名冲突，请先核对安装来源，卸载或清除应用数据会丢失本地记录。

## 核对安装包

| 项目 | r7 |
| --- | --- |
| 版本 | 0.8.0-student-mobile.7（121118） |
| 包名 | `ai.learnharness.android.v080.pluginqa.mobile` |
| 架构 | `arm64-v8a` |
| 文件 SHA-256 | `3fe6a9f226c3548658d16e750dc3f817b04b0dbec6ea8eb38200221e8648c487` |
| 签名证书 SHA-256 | `fb26f58bd4810bdfccfddb850fc03d2a09432bc3e40be0fd24aa516a6fe73cbe` |

Windows 可用 `Get-FileHash .\LearnHarness-student-mobile-0.8.0-r7-arm64.apk -Algorithm SHA256` 核对文件。Linux 可将两个文件放在同一目录，执行 `sha256sum -c LearnHarness-student-mobile-0.8.0-r7-arm64.apk.sha256`。

## 验证范围

r7 沿用 r6 签名，关闭 Android 应用调试和 WebView 远程调试。已检查 APK v3 签名、文件对齐和 ARM64 原生库对齐。从签名包提取运行时，在本机隔离环境用合成数据验证启动、重启、360 至 1024 像素的五种布局、模型设置、草稿、题卡、插件页面和学习路径笔记。旧版合成数据中的图谱节点和闪卡原文保留。

本次未在 Android 真机上安装或测试，未验证真实登录、模型回答、系统后台行为或不同厂商的兼容性。窄屏已有图谱数据时，搜索框可能遮挡侧栏按钮，相关测试通过键盘进入侧栏。服务商、用户输入和外部插件的内容可能保留原文。

## 来源与许可

本版基于 [Amos Blomqvist 的 LearnHarness](https://github.com/amosblomqvist/learnharness) 和 [Vyas Devgna 的安卓移植](https://github.com/vyas-devgna/learnharness-android)，由社区独立维护。主程序与本版修改采用 [GNU AGPL v3](LICENSE)。详见[署名和第三方许可](NOTICE.md)。

**对应源码随 APK 提供。** 用 ZIP 工具打开 APK，提取 `assets/source.zip`，其中的 `BUILD.md` 说明了构建方法。GitHub 自动生成的仓库压缩包只含本下载页与许可文件。
