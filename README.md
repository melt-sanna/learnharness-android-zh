<p align="center">
  <img src="assets/mark.png" alt="LearnHarness 圆环标志" width="76">
</p>

<h1 align="center">LearnHarness</h1>

<p align="center">
  <strong>把一道不会的题，变成能自己讲清楚的知识点。</strong><br>
  让 AI 分步讲解，自己先答一遍，再用知识图谱串起概念、用闪卡复习。
</p>

<p align="center">
  <a href="https://github.com/melt-sanna/learnharness-android-zh/releases/download/v0.8.0-r7/LearnHarness-student-mobile-0.8.0-r7-arm64.apk"><img src="assets/download.png" width="272" alt="下载 LearnHarness 安卓 r7 安装包"></a><br>
  <a href="https://github.com/melt-sanna/learnharness-android-zh/releases/download/v0.8.0-r7/LearnHarness-student-mobile-0.8.0-r7-arm64.apk"><strong>直接下载 APK · 102.6 MiB</strong></a>　·　<a href="https://github.com/melt-sanna/learnharness-android-zh/releases/tag/v0.8.0-r7">发布说明</a>
</p>

<p align="center">
  <strong>Android 13 及以上 · ARM64 手机</strong><br>
  安卓简体中文独立版 · 非官方<br>无需电脑或自建服务器。<br>
  需自备模型 API 密钥或受支持的订阅，在线服务可能收费。
</p>

<details>
<summary><strong>电脑上浏览？展开用手机扫码下载</strong></summary>

<p align="center">
  <a href="https://github.com/melt-sanna/learnharness-android-zh/releases/download/v0.8.0-r7/LearnHarness-student-mobile-0.8.0-r7-arm64.apk"><img src="assets/r7-qr.png" width="195" alt="扫码直接下载 r7 ARM64 APK"></a><br>
  与顶部下载按钮指向同一个 GitHub Release 安装包。
</p>

</details>

## 试一课 · 3/4 和 2/3 哪个大？

先看分蛋糕的例子，再把两块蛋糕都切成 12 等份。你能说清为什么这时可以直接比较份数吗？

<p align="center">
  <img src="assets/practice.gif" width="440" alt="模拟课动图。先用蛋糕理解通分，再写出 9/12 大于 8/12，最后翻开闪卡核对理由。">
</p>

**模拟课演示**　动图和下方截图来自 r7 安装包内的安卓界面，在电脑隔离环境中按手机尺寸运行。所有内容均为合成数据，未调用在线模型。动图分段录制，闪卡已预先准备。

## 从安装到第一次提问

1. **安装。** 在手机浏览器[下载 r7](https://github.com/melt-sanna/learnharness-android-zh/releases/download/v0.8.0-r7/LearnHarness-student-mobile-0.8.0-r7-arm64.apk)，打开下载的 `.apk` 文件。确认来源后，按系统提示允许该浏览器安装应用。安装完成后可关闭这项权限。
2. **启动。** 打开桌面上的 **LearnHarness**。首次启动会解压文件，请留出可用空间，等待首页出现。
3. **连接模型。** 点「添加模型服务密钥」，在「配置模型」中选择服务商，填入自己的 API 密钥，或在「订阅连接」下连接受支持的账号。选好模型后再开始提问。
4. **先听讲解。** 在首页选「教学」，把下面这句话粘进「你想学什么？」输入框，点发送。

   > 我总分不清 3/4 和 2/3 哪个大。请用两块一样大的蛋糕提示我，每次只问一个问题，等我回答后再继续。

5. **再自己做。** 打开侧栏，点「新建练习会话」，试着问「请出一道比较 5/6 和 7/9 的题，先别告诉我答案」。出现题卡时，在「你的答案」里写下理由，点「提交答案」。

## 在手机上怎么学

点图片可查看大图。

**讲解和练习**　上半屏看提示，下半屏写推理。回到**知识图谱**，搜索「通分」，看它与等值分数、公倍数的联系。

<p align="center">
  <a href="assets/lesson.png"><img src="assets/lesson.png" width="310" alt="教学与练习题卡，输入通分后的比较过程"></a>
  <a href="assets/graph.png"><img src="assets/graph.png" width="310" alt="知识图谱，等值分数和公倍数指向通分"></a>
</p>

**闪卡**　先回想为什么要通分，再显示答案，按回忆难度评分。想分几天学，可以启用**学习路径（可选社区插件）**，按「分数的意义」「分数的应用」逐项推进。

<p align="center">
  <a href="assets/cards.png"><img src="assets/cards.png" width="310" alt="闪卡复习，揭晓答案后可选重来、困难、良好或简单"></a>
  <a href="assets/path.png"><img src="assets/path.png" width="310" alt="可选的学习路径插件，两个模块中列出四个学习节点"></a>
</p>

## 常见问题

**需要电脑吗？可以离线问 AI 吗？**

学习服务在手机本地运行，不需要电脑。APK 不含模型或付费额度。使用在线模型需要联网，服务商会收到你发给模型的内容，可能按量收费。请勿发送密钥或不愿交给服务商的资料。

**看不到模型，或发送后没有回答？**

先到侧栏的「设置」→「模型服务」确认密钥或订阅已连接，再检查当前会话是否选了可用模型、网络是否通畅、账号是否有额度。排查时别把密钥贴进截图或公开讨论。

**找不到学习路径？**

四个内置插件默认可用，闪卡无需另外安装。学习路径、熟练掌握等七个社区插件随包提供，默认未启用。确认信任后，可在「设置」→「社区插件」中退出受限模式，再启用需要的插件。社区插件没有沙箱隔离，可以读写本地数据（包括会话和登录凭证）并访问网络。

**从 r6 更新会丢记录吗？**

学习记录保存在本机，此版无电脑同步。更新前请备份重要资料。同包名、同签名的 r6 可尝试直接更新。若系统提示签名冲突，请先核对安装来源。**卸载或清除应用数据会丢失本地记录。**

**下载了 ZIP，为什么装不了？**

请选择 [r7 发布页](https://github.com/melt-sanna/learnharness-android-zh/releases/tag/v0.8.0-r7) 下以 `.apk` 结尾的文件。GitHub 自动生成的仓库 ZIP 只含下载页、演示素材和许可文件。请确认手机为 ARM64 且系统为 Android 13 或更高版本。

## 核对安装包

[下载 SHA-256 校验文件](https://github.com/melt-sanna/learnharness-android-zh/releases/download/v0.8.0-r7/LearnHarness-student-mobile-0.8.0-r7-arm64.apk.sha256) · [全部发布记录](https://github.com/melt-sanna/learnharness-android-zh/releases)

| 项目 | r7 |
| --- | --- |
| 版本 | 0.8.0-student-mobile.7（121118） |
| 包名 | `ai.learnharness.android.v080.pluginqa.mobile` |
| 架构 | `arm64-v8a` |

**文件 SHA-256**

```text
3fe6a9f226c3548658d16e750dc3f817b04b0dbec6ea8eb38200221e8648c487
```

**签名证书 SHA-256**

```text
fb26f58bd4810bdfccfddb850fc03d2a09432bc3e40be0fd24aa516a6fe73cbe
```

Windows 下，在下载目录用 PowerShell 计算文件摘要，与上方文件 SHA-256 比较。

```powershell
Get-FileHash .\LearnHarness-student-mobile-0.8.0-r7-arm64.apk -Algorithm SHA256
```

Linux 下，把 APK 和校验文件放在同一目录，执行以下命令。

```sh
sha256sum -c LearnHarness-student-mobile-0.8.0-r7-arm64.apk.sha256
```

## 验证范围与已知限制

r7 沿用 r6 签名，关闭 Android 应用调试和 WebView 远程调试。已检查 APK v3 签名、文件对齐和 ARM64 原生库对齐。从签名包提取运行时，在本机隔离环境用合成数据验证启动、重启、360 至 1024 像素的五种布局、模型设置、草稿、题卡、插件页面和学习路径笔记。旧版合成数据中的图谱节点和闪卡原文保留。

本次未在 Android 真机上安装或测试，未验证真实登录、模型回答、系统后台行为或不同厂商的兼容性。窄屏已有图谱数据时，搜索框可能遮挡侧栏按钮，相关测试通过键盘进入侧栏。服务商、用户输入和外部插件的内容可能保留原文。

## 来源与许可

本版基于 [Amos Blomqvist 的 LearnHarness](https://github.com/amosblomqvist/learnharness) 和 [Vyas Devgna 的安卓移植](https://github.com/vyas-devgna/learnharness-android)，由社区独立维护。主程序与本版修改采用 [GNU AGPL v3](LICENSE)。详见[署名和第三方许可](NOTICE.md)。

**对应源码随 APK 提供。** 用 ZIP 工具打开 APK，提取 `assets/source.zip`，其中的 `BUILD.md` 说明了构建方法。本版由 melt-sanna 发布，未获上游背书。
