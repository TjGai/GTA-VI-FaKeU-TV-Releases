<p align="center">
  <img src="assets/logo.png" alt="法克鱿TV Logo" width="220" />
</p>

<h1 align="center">法克鱿TV（FaKeU-TV）— 在 GTA VI 的电视上看视频</h1>

<p align="center">
  <img src="https://img.shields.io/badge/License-Proprietary-red" alt="Proprietary" />
  <img src="https://img.shields.io/badge/C%2B%2B20-x86__64--pc--windows--msvc-00599C" alt="C++20 x64" />
</p>

<p align="center">
  <img src="assets/cover.jpg" alt="法克鱿TV Cover" width="780" />
</p>

在 **GTA VI**（VODKA / VISE 加载器）里，直接播放爱奇艺、优酷、腾讯视频、B站、毒舌电影等任意视频网站、电影、本地视频文件，或者任意一个打开的 Windows 窗口——画面直接渲染到游戏内的电视屏幕上，声音从电视扬声器位置发出，带 3D 空间音效。

> 本仓库只提供**发布包下载与使用说明**，不包含源代码（法克鱿TV 为闭源专有软件）。下载请到 [Releases](https://github.com/TjGai/GTA-VI-FaKeU-TV-Releases/releases)。

<p align="center">
  <img src="assets/screenshot_home.jpg" alt="法克鱿TV内置主页" width="780" />
</p>

---

## 功能

- **真正的游戏内电视渲染** —— 画面直接写入 GTA VI 电视的 Bink2 缓冲（`1920×1080`），保留游戏的光照、反射与透视。
- **电视 3D 空间音效** —— 声音从游戏内电视扬声器发出，看电视时按键盘 **`-` / `=`** 或手柄十字键 `↑` / `↓` 调音量，每步 25%，按住不放连续触发；也可在 `FaKeU-TV.toml` 中修改音量与键位；音频输出额外内置 **×2 增益**。
- **内置浏览器（`WebView2`）** —— 深色单行工具栏，可自定义的 **法克鱿TV主页**（预装爱奇艺、优酷、腾讯视频、B站、毒舌电影，百度搜索，自动抓取站点图标、增删书签）；Cookie 与登录状态保存在本机（`%LOCALAPPDATA%\FaKeU-TV\Profile\`）。
- **玩游戏时自动隐身** —— 按 `T`、点 `_` / `X`，或者直接点回 GTA VI，法克鱿TV就会悄悄躲到游戏后面，画面和声音继续投放。
- **本地文件与窗口采集** —— 播放磁盘上的 **MP4 / MKV / AVI / MPG / RMVB / TS / WMV / WebM / MOV / FLV** 等格式，或把任意窗口 / 显示器投到电视上。本地视频全部由随包内置的 **VLC 播放引擎**直接解码（画面嵌在模组窗口里，没有独立播放器窗口），**不需要转码 / 换封装**，任何格式都是立刻起播。
- **播放列表** —— 批量添加视频，支持上一首 / 下一首、**顺序 / 列表循环 / 单曲循环 / 随机** 四种播放模式。
- **播放能力** —— 画面比例调整（自动 / 16:9 / 4:3 / 16:10 / 21:9 循环切换）、多音轨切换（多音轨视频一键切下一条音轨）、4K 硬件解码（自动启用）；不提供内嵌 / 外挂字幕，也不做倍速播放。
- **AdGuard 广告拦截与浏览器扩展** —— 内置 AdGuard 浏览器扩展负责网页广告拦截，工具栏右侧的盾牌按钮即为扩展按钮（启用时亮起、关闭时置灰），点击弹出扩展标准面板；菜单 ☰ →「AdGuard 广告拦截」可开关，`FaKeU-TV.toml` 中 `adguard = true` 设定默认状态。同时支持解压后的 Chrome / Edge 扩展（uBlock Origin、SponsorBlock、7TV 等）。
- **GTA VI 原生电视提示** —— 靠近或观看电视时，右下角出现游戏原生提示：`[F]` 暂停 / 播放。
- **手柄快捷键（Xbox 布局）** —— 十字键 `←` / `→` 快退 / 快进 10 秒（按住不放＝遥控器长按手感：先一格，约 0.4 秒后连续跳并越按越快，松手即停），`LT` / `RT` 上一个 / 下一个视频，十字键 `↑` / `↓` 音量 + / −，`A` 播放 / 暂停；只在看电视时接管这几颗键。

## 安装

1. 从 [Releases](https://github.com/TjGai/GTA-VI-FaKeU-TV-Releases/releases) 下载最新压缩包（文件名带版本号，例如 `FaKeU-TV_v3.3.0.zip`）。
2. 把压缩包里的 `FaKeU-TV.asi`、`FaKeU-TV.toml`、`vlc` 文件夹、`AdGuard.crx`、`AdGuard-LICENSE.txt`、`AdGuard-NOTICE.txt` 一起复制到 VODKA / VISE 的 `mods` 目录（通常是 `%LOCALAPPDATA%\VODKA\mods\`），即最终为 `mods\FaKeU-TV.asi`、`mods\FaKeU-TV.toml`、`mods\vlc\libvlc.dll` 等、`mods\AdGuard.crx`。
3. **从旧版本升级**：先删掉 `mods` 目录里旧版本留下的模组文件（旧命名的 `.asi` 与 `.toml`，以及已不再使用的 `ffmpeg.exe`），再放入新包里的 `FaKeU-TV.asi`、`FaKeU-TV.toml` 与 `vlc` 文件夹；旧配置与本地数据会自动接管，无需重新设置。
4. 在游戏里打开电视，按 **`T`** 呼出法克鱿TV窗口。
5. 本地视频播放所需的**播放组件 (VLC)** 已随包提供（就是第 2 步里的 `mods\vlc` 文件夹，约 49 MB），无需单独安装任何解码组件，也没有转码等待；**以后更新时把新包里的 `vlc` 文件夹一并覆盖过去**。如果只覆盖了 `FaKeU-TV.asi` 导致缺少 `vlc` 文件夹，播放本地视频时会提示「无法播放该视频：缺少播放组件 (VLC)……请确认 mods\vlc 目录完整（重新解压完整发布包即可恢复）」。

> 每个 Release 都附带 `SHA256SUMS.txt`，可用 `Get-FileHash FaKeU-TV.asi -Algorithm SHA256` 与其中的 `FaKeU-TV.asi` 行核对（每次构建哈希不同，只以同一 Release 的校验表为准）。

## 支持的本地视频格式

所有格式都由随包的 **VLC 播放引擎**直接解码播放，**没有转码、没有换封装、没有起流等待**：打开即播，进度条随时可拖，快进 / 快退立即到位。

| 类别 | 格式 |
|---|---|
| 常见封装 | `mp4` `m4v` `mkv` `webm` `mov` `avi` `wmv` `asf` `flv` `f4v` `ts` `m2ts` `mts` `tp` `trp` `mpg` `mpeg` `mpe` `m2v` `vob` `dat` `rmvb` `rm` `divx` `xvid` `3gp` `3g2` `mxf` `dv` `ogv` `ogg` `ogm` `wtv` `dvr-ms` |
| 编码 | H.264 / H.265 (HEVC) / VP9 / AV1 / MPEG-2 / VC-1 / WMV3 / RealVideo 等（VLC 自带解码器全覆盖） |
| 音频 | AAC / MP3 / AC-3 / E-AC-3 / DTS / FLAC / Opus / Vorbis / PCM 等，多音轨可切换 |
| 高分辨率 | 4K / HDR 视频自动启用硬件解码（D3D11VA） |

- 播放组件为 **libVLC 3.0.21**（VideoLAN 官方 win64 版，LGPLv2+，包内附 `COPYING.txt` / `AUTHORS.txt`）：只保留引擎本体与本地播放所需插件，约 49 MB；随包静默加载，**不会启动 `vlc.exe`、不会出现独立播放器窗口、不会碰你电脑上自己装的 VLC**。
- 不提供内嵌 / 外挂字幕，也不做倍速播放。

## 浏览器扩展

- **内置 AdGuard 广告拦截**：AdGuard Browser Extension 5.6.4.25 随发布包提供（`AdGuard.crx`，GPL v3，许可证与来源见 `AdGuard-LICENSE.txt` / `AdGuard-NOTICE.txt`）。启动时自动解压到固定目录 `%LOCALAPPDATA%\FaKeU-TV\FaKeU-TV_Extensions\AdGuard` 并加载，首次使用静默完成配置，不弹安装向导；扩展配置随浏览器配置目录保存，后续更新无需重新配置。
- **扩展按钮**：工具栏右侧的盾牌按钮打开 AdGuard 标准面板（无边框小弹窗，点击别处自动关闭；面板里的「设置」「过滤日志」「关于」等页面会在主浏览器窗口打开）。盾牌亮起表示广告拦截已启用，置灰表示已关闭。
- **开关**：菜单 ☰ →「AdGuard 广告拦截」可随时开关（关闭后立即停止拦截并刷新当前页面）；`FaKeU-TV.toml` 的 `adguard = true` 设定默认是否启用。旧版内置的 AdBlock 开关已由 AdGuard 取代。
- 扩展目录：`%LOCALAPPDATA%\FaKeU-TV\FaKeU-TV_Extensions\`（首次运行自动创建，里面带一份 `README.txt` 说明）。把解压后的 Chrome / Edge 扩展（每个扩展单独一个文件夹、内含 `manifest.json`）放进去，重启法克鱿TV即可自动加载；菜单 ☰ →「Chrome / Edge 扩展文件夹...」或托盘「扩展文件夹...」可直接打开该目录。
- 也支持把扩展放在 `mods\FaKeU-TV_Extensions\` 下，同样会被加载。

## 播放列表与播放模式

播放本地视频时，画面下方会出现一条控制栏：`☰ 列表`（播放列表抽屉）、`＋ 添加视频`（多选批量追加）、`⏮ 上一首 / 下一首 ⏭`、以及 `顺序` / `列表循环`（默认） / `单曲循环` / `随机` 四种模式。

- 进度条对所有格式一视同仁：拖动松手后立刻定位到该时间点继续播放（没有转码等待）；键盘 `,` / `.` 以及手柄十字键 `←` / `→` 快退 / 快进同样即时生效。
- 控制栏还提供：**⏸ 暂停 / ▶ 播放** 按钮、**画面比例**（自动 / 16:9 / 4:3 / 16:10 / 21:9）、**音轨切换**（多音轨视频可用）。
- 菜单 ☰ / 托盘里的「清空播放列表」可一次清空列表；播放列表播放中切到别的模式会自动清空列表。

## 按键

| 按键 | 作用 |
|---|---|
| **`T`** | 显示 / 隐藏法克鱿TV窗口 |
| **`Y`** | 开 / 关游戏内电视投屏 |
| 电视前按 **`,` / `.`** | 快退 / 快进 10 秒（所有格式同样有效）。**按住不放（安卓电视遥控器手感）**：先跳一格 10 秒，约 0.4 秒后开始连续跳——先每 0.3 秒一格，按住超过约 1.6 秒后加速到每 0.15 秒一格，松手即停；画面右下角累计显示 `⏩ +40 秒` |
| 电视前按 **`[` / `]`** | 上一个 / 下一个视频（随机播放时随机切换） |
| 电视前按 **`F`**，或按 **`P`** | 暂停 / 播放 |
| 电视前按 **`-` / `=`** | 音量 − / +（每步 25%，按住不放连续触发） |

### 手柄快捷键（Xbox 布局）

| 手柄按键 | 作用 | 对应键盘 |
|---|---|---|
| **十字键 ← / →** | 快退 / 快进 10 秒（按住不放＝遥控器长按手感：先一格，约 0.4 秒后连续跳，先每 0.3 秒一格，按住超过约 1.6 秒后加速到每 0.15 秒一格，松手即停） | `,` / `.` |
| **LT / RT** | 上一个 / 下一个视频 | `[` / `]` |
| **十字键 ↑ / ↓** | 音量 + / −（每步 25%，长按连发） | `-` / `=` |
| **A** | 播放 / 暂停 | `F` / `P` |

- **只在「电视投屏中 + 窗口收起」时生效**；看电视时这几颗键会被接管（屏蔽游戏响应），离开电视立刻恢复原样。摇杆、其他按键始终照常传给游戏。
- 支持 Xbox 手柄与走 XInput 的第三方手柄；PS / Switch 手柄需先经 Steam Input 或 DS4Windows 映射成 XInput。
- 全部按键、音量、手柄、日志档位、扩展开关等都可以在 `FaKeU-TV.toml` 中调整（每一项在文件里都有中文注释）；写 `"none"` 表示解绑该热键。

### 日志与诊断

- 日志**默认常开**（`log_level = "basic"`），写在 `mods\FaKeU-TV.log`；单文件上限 512 KB，超出后旧文件自动改名为 `FaKeU-TV.log.prev`。
- 档位：`log_level = "off" | "basic" | "verbose"`，或环境变量 `FAKEU_LOG=verbose` 临时覆盖。
- `%LOCALAPPDATA%\FaKeU-TV\version.txt` 记录当前运行的版本号与最近一次界面初始化时间。

## 排障

- **按 `T` 没反应**：确认游戏是通过 VODKA / VISE 加载器启动的（直接 Steam 启动不会加载模组）；进入游戏、能操作角色后再按（启动画面/加载阶段按热键本来就没反应，模组最多等 150 秒 Bink2 加载）；看 `mods\FaKeU-TV.log` 里是否有 `FaKeU-TV v3.3.0 starting`。
- **画面黑屏 / 没声音**：确认游戏内电视已打开并按了 `Y`；确认 `mods\vlc` 文件夹（`libvlc.dll` 等）与 `FaKeU-TV.asi` 在同一目录。

---

> 感谢原作者 **[Yuskay0](https://libertycity.net/user/Yuskay0/)** 的开源作品 [YuTV-GTA-VI](https://github.com/Yuskay0/YuTV-GTA-VI)，本项目在其基础上重制；上游部分的 MIT 声明见 [LICENSE-YuTV-GTA-VI.txt](LICENSE-YuTV-GTA-VI.txt)。
>
> 法克鱿TV（FaKeU-TV）自 v3.1.11 起为闭源专有软件，许可条款见 [LICENSE](LICENSE)。
