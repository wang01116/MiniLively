<p align="center"><img src="tools/icon/preview-256.png" width="128" alt="MiniLively 图标"></p>

<h1 align="center">MiniLively</h1>
<p align="center">极小、免安装、无需任何框架的 Windows 桌面壁纸软件<br>
<a href="https://github.com/wang01116/MiniLively">github.com/wang01116/MiniLively</a></p>

<p align="center">
<img alt="version" src="https://img.shields.io/github/v/release/wang01116/MiniLively?label=version&color=6a5af9">
<img alt="platform" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0078d4">
<img alt="language" src="https://img.shields.io/badge/language-C11%20%2B%20Win32-555">
<img alt="size" src="https://img.shields.io/badge/size-~140%20KB-brightgreen">
<img alt="license" src="https://img.shields.io/github/license/wang01116/MiniLively">
</p>

> 当前版本：**1.0.1**　|　系统：Windows 10 1809+ / Windows 11（仅 64 位）　|　许可：MIT　|　更新记录：[CHANGELOG.md](CHANGELOG.md)

## 特色
- **单文件、约 140 KB**：纯 C + 原生 Win32 / GDI+，不链接 C 运行库，不依赖 .NET、WinUI、VC++ 运行库，下载即用。
- **极低占用**：静态壁纸交给系统显示，后台只剩托盘；关闭主窗口即销毁界面并回收内存；所有定时器均为低频。
- **现代界面**：自绘 Fluent 风格，深色 / 浅色 / 跟随系统，Windows 11 上整页**云母（Mica）半透明**，透出桌面壁纸颜色；Win10 自动使用纯色。
- **视频硬件解码**：mp4 / mov / wmv 优先走 Media Foundation（DXVA 硬解，大文件也流畅），mkv / webm / avi 或失败时回退 MCI；两者都失败会提示原因，不会黑屏。
- **便携**：配置默认保存在 exe 旁的 `MiniLively.ini`（目录不可写时存 `%LocalAppData%\MiniLively`），可在「设置」页更改存储位置，也可用记事本直接编辑。
- **全面个性化**：壁纸、任务栏、窗口主题、鼠标四类，均可按手动 / 快捷键 / 深浅色 / 电池·插电 / 软件打开·关闭自动切换。
- **可交叉编译**：自带 Win32 声明，Linux / macOS / WSL 上用 clang + lld 一条命令出 exe，不需要 Windows SDK。

## 基础功能
| 选项卡 | 内容 |
|---|---|
| 通用 | 开机自启动、隐藏托盘图标、应用主题（跟随系统 / 浅色 / 深色）、云母效果开关、全屏时暂停 |
| 壁纸 | 静态壁纸；动态壁纸（GIF、MP4 / MOV / WMV / AVI / MKV / WEBM…）；静音 / 音量 / 填充方式；壁纸库；自定义壁纸网站 |
| 个性化 | 四个二级页面：**壁纸切换**（手动 / 快捷键 / 深浅色 / 指定日期·时间·星期 / 文件夹轮播 / 软件打开关闭 / 电池·插电）；**任务栏**（位置、透明、自动隐藏、完全透明、任务栏深浅色，可按手动 / 快捷键 / 软件 / 电源 / 深浅色切换）；**窗口主题**（应用窗口深色·浅色·跟随系统、标题栏 / 任务栏 / 窗口边框强调色、主题色）；**鼠标**（指针方案） |
| 快捷键 | 壁纸快捷键；深浅色快捷键（强制浅色 / 强制深色 / 暂停自动切换）；个性化预设快捷键（任务栏 / 窗口主题 / 鼠标）；均可开关、自定义、可选通知 |
| 应用程序 | 为指定软件添加规则：运行时暂停 / 停用动态壁纸、换壁纸、改任务栏 / 窗口主题 / 鼠标，软件关闭后自动恢复 |
| 设置 | 配置导入导出、**更改配置存储位置**、恢复默认、检查更新并显示**最新版本更新内容** |
| 关于 | 软件介绍、作者其他软件推荐（[MiniDock](https://github.com/wang01116/MiniDock)） |

左侧导航栏可折叠为仅图标。

默认快捷键：`Ctrl+Alt+→` 下一张、`Ctrl+Alt+←` 上一张、`Ctrl+Alt+P` 暂停壁纸、`Ctrl+Alt+L` 强制浅色、`Ctrl+Alt+D` 强制深色、`Ctrl+Alt+S` 暂停 / 恢复自动切换、`Ctrl+Alt+T` / `Ctrl+Alt+W` / `Ctrl+Alt+M` 切换任务栏 / 窗口主题 / 鼠标预设。

## 使用方法
1. 运行 `MiniLively.exe`（免安装）。首次运行会弹出主窗口并在托盘显示图标。
2. **设置壁纸**：「壁纸」页点 *静态壁纸* 或 *动态壁纸* 选择文件；加入壁纸库后可用快捷键轮换。
3. **自动切换**：「个性化」页分为壁纸切换、任务栏、窗口主题、鼠标四页；每页可选手动、深浅色、电池 / 插电、软件打开关闭、快捷键预设等触发方式。优先级：手动 < 深浅色 < 电源 < 软件规则 < 快捷键预设。
4. **深浅色联动**：在各页「按深浅色模式切换」里分别设置浅色 / 深色时的值；「快捷键」页可强制切换。
5. **软件规则**：「应用程序」页添加，例如运行游戏时暂停动态壁纸并关闭透明任务栏，退出后自动恢复。
6. **托盘**：左键打开窗口，右键菜单可切换下一张 / 暂停 / 退出。隐藏托盘图标后，再次运行 exe 即可唤出窗口；开机自启使用 `--tray` 静默启动。
7. **备份迁移**：「设置」页导出 / 导入 `.ini` 配置、更改配置存储位置、检查更新、恢复默认。

## 更新
软件内「设置 → 检查更新」读取 GitHub Releases，并显示最新版本的更新内容（即 Release 的说明文字，可直接使用 `RELEASE_NOTES_v1.0.1.md`）。发布方式：修改 `src/version.h` 与 `res/MiniLively.rc` 的版本号，打 tag 并推送：
```bash
git tag v1.0.1 && git push origin v1.0.1     # GitHub Actions 自动编译并把 MiniLively.exe 发布到 Release
# 发布后把 RELEASE_NOTES_v1.0.1.md 的内容粘贴到该 Release 的说明里
```

## 框架与技术
| 项 | 说明 |
|---|---|
| 语言 | C11（clang，`--target=x86_64-pc-windows-msvc`），无 C++、无运行库 |
| 界面 | 原生 Win32 窗口 + GDI+ 自绘（预乘 alpha 缓冲，支持云母透明），DWM 深色标题栏 / 云母背景，Per-Monitor V2 DPI |
| 桌面壁纸 | 静态：`SystemParametersInfo`；动态：WorkerW 嵌入（兼容 Win11 24H2 新布局）；GIF：GDI+ 逐帧缓存；视频：MFPlay → MCI 回退 |
| 系统集成 | 托盘 `Shell_NotifyIcon`（含气泡通知）、全局热键 `RegisterHotKey`、注册表（自启 / 主题色 / 光标 / 深浅色）、`SetWindowCompositionAttribute`（透明任务栏）、`SHAppBarMessage`（自动隐藏） |
| 网络 | WinHTTP 访问 GitHub API，后台线程 |
| 构建 | clang + lld-link + llvm-dlltool + llvm-rc，`build.sh` 一条命令；GitHub Actions（ubuntu）自动编译 |

## 图标
蓝紫渐变圆角方块，内有太阳与山峦（壁纸）及右下角的播放标记（动态）。16 / 20 / 24 px 使用去掉播放标记的简化版，保证小尺寸清晰。源文件：`tools/icon/icon-full.svg`、`icon-small.svg`，成品 `res/AppIcon.ico`。

## 文件介绍
```
MiniLively/
├─ build.sh                 交叉编译脚本 → dist/MiniLively.exe
├─ sign.ps1                 用 certs/ 证书给 exe 签名（在 Windows 上运行）
├─ LICENSE                  MIT 许可
├─ CHANGELOG.md             更新记录
├─ RELEASE_NOTES_v1.0.1.md  v1.0.1 发布说明（可粘贴到 GitHub Release）
├─ .github/workflows/build.yml   云端编译与 tag 自动发布
├─ certs/                   自签名代码签名证书（pfx / cer / 生成脚本 / 说明）
├─ res/                     AppIcon.ico、app.manifest（DPI / 兼容性）、MiniLively.rc（图标 + 版本信息）
├─ tools/gendefs.py         从 win32.h 生成各 DLL 导入库定义
├─ tools/icon/              图标 SVG 源文件与预览
└─ src/
   ├─ win32.h               自带的精简 Win32 / GDI+ 声明（不需要 Windows SDK）
   ├─ crt.c                 替代 C 运行库的 memset / memcpy / __chkstk
   ├─ app.h  version.h      全局类型、配置结构、模块接口、版本号
   ├─ main.c                入口、单实例、常驻消息窗口、托盘 / 热键 / 定时器分发
   ├─ ui.c  ui.h            主窗口与自绘控件、云母、深浅色配色、DPI
   ├─ pages.c               通用 / 壁纸 / 个性化（4 个二级页）/ 快捷键 / 应用程序 / 设置 / 关于
   ├─ wallpaper.c           桌面嵌入、GIF、视频（MFPlay + MCI 回退）
   ├─ automation.c          切换逻辑、快捷键、规则引擎（深浅色 / 电源 / 软件 / 预设）、全屏检测、通知
   ├─ system.c              托盘与通知、自启、任务栏（透明 / 位置 / 隐藏）、主题色、光标、深浅色、电源状态
   ├─ settings.c            INI 配置读写、导入导出、配置位置
   ├─ update.c              WinHTTP 检查与下载更新
   └─ util.c                内存、字符串、文件工具
```

## 编译
需要：`clang`、`lld`、`llvm`（含 llvm-dlltool、llvm-rc）、`python3`（Ubuntu：`sudo apt install clang lld llvm`）。
```bash
./build.sh        # 输出 dist/MiniLively.exe
```
签名（Windows）：`powershell -ExecutionPolicy Bypass -File sign.ps1`。自签名证书不能消除 SmartScreen 提示，且私钥随源码公开，正式发布请用自己的证书（`certs/New-SigningCert.ps1`）。

## GitHub 仓库设置建议
- **About → Description**：`极小、免安装、无需任何框架的 Windows 桌面壁纸软件（纯 C + Win32，支持 GIF / 视频壁纸、云母界面、深浅色联动）`
- **About → Website**：留空，或填 Releases 页面
- **Release tag**：`v1.0.1`（语义化版本，以 `v` 开头；软件据此比较新旧；Release 里需上传名为 `MiniLively.exe` 的资源，GitHub Actions 会自动完成）
- **Topics**（逐个粘贴到 About → Topics）：
  `wallpaper` `live-wallpaper` `animated-wallpaper` `video-wallpaper` `desktop-wallpaper` `wallpaper-engine-alternative` `windows` `windows-10` `windows-11` `win32` `win32-api` `gdi-plus` `mica` `dark-mode` `taskbar` `c` `portable` `lightweight` `no-dependencies` `cross-compile`
- **Release 标题**：`MiniLively v1.0.1`，说明文字使用 `RELEASE_NOTES_v1.0.1.md`

## 已知限制
- 视频能否播放取决于系统自带解码器（Windows N 版需安装媒体功能包）；HEVC / AV1 需系统已装对应扩展。
- 云母效果需要 Windows 11；Win10 自动显示纯色背景。
- 任务栏位置通过修改注册表并重启资源管理器实现，Windows 11 对非底部位置支持有限；“窗口边框强调色”对应系统的窗口着色开关，Windows 11 上效果可能与标题栏强调色一致；Win11 新版任务栏只能部分透明；多显示器时动态壁纸铺满整个虚拟桌面。
- 本程序未在所有系统版本上做过完整测试，遇到问题请到 Issues 反馈。
