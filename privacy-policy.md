# NOICpp 隐私政策（模板 · 可直接发布）

> 使用方法：把下面的内容整体复制到一个**公网可访问**的网页（GitHub Pages 最省事），
> 然后把网址填进 Partner Center 的「属性 → 隐私策略 URL」和「商店一览」。
> 把文末 `【】` 里的占位内容替换掉。**提交前请自己打开链接确认能访问**（审核员会点）。

---

## 中文版

# NOICpp 隐私政策

最后更新：2026-11-30

NOICpp 是一款面向信息学竞赛学习者的 C++ 集成开发环境。本政策说明 NOICpp 如何处理数据。

## 一、我们不收集什么

NOICpp **不收集、不上传、不共享任何个人信息**：

- 不收集姓名、邮箱、电话、身份证件等身份信息
- 不收集设备标识、硬件指纹、位置信息
- 不含遥测、埋点、广告、崩溃自动上报
- 不要求注册账号或登录，**没有服务端账号体系**

## 二、数据保存在哪里

应用产生的数据**全部保存在你自己的电脑上**，我们无法访问：

| 数据 | 位置 |
|---|---|
| 配置、会话恢复、最近打开文件 | `%AppData%\NOICpp\` |
| 工作目录（源码、编译产物） | 你选择的目录（默认是桌面下的 `mycode`） |
| 内置 MinGW64 编译链与 clangd 语言服务器的解压副本 | `%AppData%\NOICpp\` 下的缓存目录 |

从 Microsoft Store 安装的版本因为运行在 MSIX 容器中，上述路径会落在
`%LOCALAPPDATA%\Packages\<包家族名>\LocalCache\` 下；卸载应用时 Windows 会清理这部分数据。

## 三、编译与智能补全

NOICpp 内置 MinGW64 编译工具链和 clangd 语言服务器。编译、补全、诊断、格式化**全部在你的电脑上本地完成**：

- 编译产物由 g++ 在本地生成，不上传
- clangd 以本地进程运行，对话通过本机回环管道传递，**不访问互联网**
- 格式化（astyle）同样在本地执行

## 四、网络访问

NOICpp **不会主动发起任何网络请求**。应用没有网络功能，也不读取远程内容。
如果你自己把源码目录放在网盘同步盘里，那是网盘软件的行为，与 NOICpp 无关。

## 五、第三方组件

NOICpp 以内嵌资源形式分发以下开源组件（均为本地运行，不联网）：

- MinGW-w64 / GCC 工具链（GPL + GCC Runtime Library Exception）
- LLVM/clangd（Apache-2.0 with LLVM Exceptions）
- Avalonia 框架与 AvaloniaEdit（MIT）
- CommonMark.NET（BSD-2-Clause）、LZMA/7-Zip 压缩库

## 六、卸载

在「设置 → 应用」中卸载 NOICpp 即可删除程序。你自己创建的工作目录不会被删除，需要时请自行处理。

## 七、联系我们

如对本政策有任何疑问，请联系：【你的邮箱】
在 Microsoft Store 中提交评论也可以直接与我们取得联系。

---

## English version

# NOICpp Privacy Policy

Last updated: 2026-11-30

NOICpp is a C++ integrated development environment for students preparing for informatics
olympiad competitions. This policy explains how NOICpp handles data.

## What we do NOT collect

NOICpp **does not collect, upload, or share any personal information**:

- No names, email addresses, phone numbers, or identity documents
- No device identifiers, hardware fingerprints, or location data
- No telemetry, no analytics, no advertising, no automatic crash reporting
- No account registration or sign-in — NOICpp has no server-side account system

## Where your data lives

All data produced by the app is stored **on your own computer** and is never transmitted to us:

| Data | Location |
|---|---|
| Settings, session restore, recently opened files | `%AppData%\NOICpp\` |
| Workspace (source code, build output) | The folder you choose (default: `mycode` on your Desktop) |
| Extracted copy of the bundled MinGW64 toolchain and clangd language server | A cache folder under `%AppData%\NOICpp\` |

The Microsoft Store version runs inside an MSIX container, so these paths are redirected to
`%LOCALAPPDATA%\Packages\<package family name>\LocalCache\`. Windows removes that data when
you uninstall the app.

## Compilation and IntelliSense

NOICpp bundles the MinGW64 toolchain and the clangd language server. Building, completion,
diagnostics, and formatting all happen **locally on your machine**:

- Build output is produced by g++ locally and is never uploaded
- clangd runs as a local process and talks over a local pipe — it never reaches the internet
- Formatting (astyle) also runs locally

## Network access

NOICpp **does not initiate any network requests**. The app has no networking features and does
not load remote content. If you keep your sources in a cloud-synced folder, that is your sync
client's behaviour, not NOICpp's.

## Third-party components

NOICpp ships the following open-source components as embedded resources (all local, all offline):
MinGW-w64 / GCC (GPL + GCC Runtime Library Exception), LLVM/clangd (Apache-2.0 with LLVM
Exceptions), Avalonia and AvaloniaEdit (MIT), CommonMark.NET (BSD-2-Clause), and LZMA/7-Zip.

## Uninstalling

Uninstall NOICpp from Settings → Apps to remove the program. Workspace files you created are
not deleted.

## Contact

Questions about this policy? Email us at: 【your email】
You can also reach us by leaving a review on the Microsoft Store.
