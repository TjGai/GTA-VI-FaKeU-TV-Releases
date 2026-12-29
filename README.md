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

在 **GTA VI**（VODKA / VISE 加载器）里，直接播放爱奇艺、优酷、腾讯视频、B站等任意视频网站、电影、本地视频文件，或者任意一个打开的 Windows 窗口——画面直接渲染到游戏内的电视屏幕上，声音从电视扬声器位置发出，带 3D 空间音效。

> 本仓库只提供**发布包下载与使用说明**，不包含源代码（法克鱿TV 为闭源专有软件）。下载请到 [Releases](https://github.com/TjGai/GTA-VI-FaKeU-TV-Releases/releases)。

<p align="center">
  <img src="assets/screenshot_home.jpg" alt="法克鱿TV内置主页" width="780" />
</p>

---

## 功能

- **真正的游戏内电视渲染** —— 画面直接写入 GTA VI 电视的 Bink2 缓冲（`1920×1080`），保留游戏的光照、反射与透视。
- **电视 3D 空间音效** —— 声音从游戏内电视扬声器发出，窗口内提供 `0–400%` 音量滑块，右侧数值框可直接输入数字（如 `175`）精准设定，超出 0–400 或非法输入会自动恢复上一个数字；音频输出额外内置 **×2 增益**。
- **内置浏览器（`WebView2`）** —— 深色单行工具栏，可自定义的 **法克鱿TV主页**（预装爱奇艺、优酷、腾讯视频、B站，百度搜索，自动抓取站点图标、增删书签）；Cookie 与登录状态保存在本机（`%LOCALAPPDATA%\FaKeU-TV\Profile\`）。
- **玩游戏时自动隐身** —— 按 `T`、点 `_` / `X`，或者直接点回 GTA VI，法克鱿TV就会悄悄躲到游戏后面，画面和声音继续投放。
- **本地文件与窗口采集** —— 播放磁盘上的 **MP4 / MKV / AVI / MPG / RMVB / TS / WMV / WebM / MOV / FLV** 等格式，或把任意窗口 / 显示器投到电视上。
- **播放列表** —— 批量添加视频，支持上一首 / 下一首、**顺序 / 列表循环 / 单曲循环 / 随机** 四种播放模式。
- **广告拦截与浏览器扩展** —— 内置去广告，并支持解压后的 Chrome / Edge 扩展（uBlock Origin、SponsorBlock、7TV 等）。
- **GTA VI 原生电视提示** —— 靠近或观看电视时，右下角出现游戏原生提示：`[F]` 暂停 / 播放。
- **手柄快捷键（Xbox 布局）** —— 十字键 `←` / `→` 快退 / 快进 5 秒（可长按连续触发），`LT` / `RT` 上一个 / 下一个视频，十字键 `↑` / `↓` 音量 + / −，`A` 播放 / 暂停；只在看电视时接管这几颗键。
- **首次使用激活** —— 首次启动弹出激活小窗并显示本机**机器码**，把机器码发给作者换取**验证码**，粘贴后点「激活」（离线验签，一机一码）；激活后写入 `mods\yutv.license`，以后启动不再询问。**重装系统或重新安装后机器码会变 / 许可文件被删，需要重新激活。**

## 安装

1. 从 [Releases](https://github.com/TjGai/GTA-VI-FaKeU-TV-Releases/releases) 下载最新压缩包（文件名带版本号，例如 `FaKeU-TV_v3.1.13-debug.zip`）。
   > 目前发布页提供的是带激活验证的最新预发布包（预发布标记）；旧版 `v3.1.0` 因不含激活验证已下架。
2. 把压缩包里的 `yutv.asi`、`yutv.toml`、`ffmpeg.exe` 一起复制到 VODKA / VISE 的 `mods` 目录（通常是 `%LOCALAPPDATA%\VODKA\mods\`），即最终为 `mods\yutv.asi`、`mods\yutv.toml`、`mods\ffmpeg.exe`。
3. 启动 GTA VI：首次使用会弹出「法克鱿TV · 首次激活」小窗，点「复制机器码」把机器码发给作者换取**验证码**，粘贴后点「激活」（成功后会生成 `mods\yutv.license`，下次启动不再询问）。
4. 在游戏里打开电视，按 **`T`** 呼出法克鱿TV窗口。
5. 播放 AVI / MPG / RMVB / WMV / TS 等格式所需的**视频解码组件 (FFmpeg)** 已随包提供（就是第 2 步里的 `ffmpeg.exe`）；**以后更新时把新包里的 `ffmpeg.exe` 一并覆盖过去**。如果只覆盖了 `yutv.asi` 导致缺少 `ffmpeg.exe`：第一次打开这类视频时会弹窗提示，点「是」即可自动下载补装到 `%LOCALAPPDATA%\FaKeU-TV\ffmpeg\ffmpeg.exe`；也可以手动把 `ffmpeg.exe` 放到 `mods` 目录（与 `yutv.asi` 同目录）。

> 每个 Release 都附带 `SHA256SUMS.txt`，可用 `Get-FileHash yutv.asi -Algorithm SHA256` 与其中的 `yutv.asi` 行核对（每次构建哈希不同，只以同一 Release 的校验表为准）。

## 支持的本地视频格式

| 播放方式 | 格式 | 说明 |
|---|---|---|
| **原生直放**（无需组件） | `mp4` `m4v` `webm` `mov` `ogv` `ogg` | WebView2(Chromium) 直接解码，按字节流播放，可拖动进度条 |
| **只换封装**（需组件） | `mkv` `ts` `m2ts` `mts` `flv` `f4v` `tp` `trp` | 用 FFmpeg `-c copy` 无损换封装为 MP4 流，几秒内起播；浏览器解不了时自动回退为实时转码 |
| **实时转码**（需组件） | `avi` `mpg` `mpeg` `mpe` `m2v` `vob` `dat` `wmv` `asf` `rmvb` `rm` `divx` `xvid` `3gp` `3g2` `mxf` `dv` `ogm` `wtv` `dvr-ms` | FFmpeg 实时转成 H.264 + AAC（≤1080p）的 MP4 流投到电视，首帧约 1~3 秒；底部会多出一条**自定义进度条**，可正常快进 / 快退 |

- 组件缺失时，播放器会提示「无法播放该视频：缺少视频解码组件 (FFmpeg)…」。
- FFmpeg 的报错会写到 `%LOCALAPPDATA%\FaKeU-TV\ffmpeg\last-error.log`。
- 组件包为 BtbN 的 `ffmpeg-master-latest-win64-gpl` 静态构建（含 `libx264`），遵循 GPL v3（包内附 `LICENSE.txt` 与来源说明）；Release 附件里也保留单独的 `FaKeU-TV_FFmpeg_win64.zip` 以备手动补装。

## 浏览器扩展

- 广告拦截由自带的「内置广告拦截 (AdBlock)」开关负责（菜单 ☰ →「内置广告拦截 (AdBlock)」）。
- 扩展目录：`%LOCALAPPDATA%\FaKeU-TV\FaKeU-TV_Extensions\`（首次运行自动创建，里面带一份 `README.txt` 说明）。把解压后的 Chrome / Edge 扩展（每个扩展单独一个文件夹、内含 `manifest.json`）放进去，重启法克鱿TV即可自动加载；菜单 ☰ →「Chrome / Edge 扩展文件夹...」或托盘「扩展文件夹...」可直接打开该目录。
- 也支持把扩展放在 `mods\FaKeU-TV_Extensions\` 下，同样会被加载。

## 播放列表与播放模式

播放本地视频时，画面下方会出现一条控制栏：`☰ 列表`（播放列表抽屉）、`＋ 添加视频`（多选批量追加）、`⏮ 上一首 / 下一首 ⏭`、以及 `顺序` / `列表循环`（默认） / `单曲循环` / `随机` 四种模式。

- 转码 / 换封装的视频（MKV、TS、AVI、RMVB 等）不支持 HTTP Range，播放器会在底部自动显示一条自定义进度条，拖动松手后从该时间点继续播放；键盘 `,` / `.` 以及手柄十字键 `←` / `→` 快退 / 快进同样有效。
- 菜单 ☰ / 托盘里的「清空播放列表」可一次清空列表。

## 按键

| 按键 | 作用 |
|---|---|
| **`T`** | 显示 / 隐藏法克鱿TV窗口 |
| **`Y`** | 开 / 关游戏内电视投屏 |
| 电视前按 **`,` / `.`** | 快退 / 快进 5 秒（转码 / 换封装的视频同样有效；按住不放约 0.45 秒后每 0.5 秒连续触发一次） |
| 电视前按 **`[` / `]`** | 上一个 / 下一个视频（随机播放时随机切换） |
| 电视前按 **`F`**，或按 **`P`** | 暂停 / 播放 |

### 手柄快捷键（Xbox 布局）

| 手柄按键 | 作用 | 对应键盘 |
|---|---|---|
| **十字键 ← / →** | 快退 / 快进 5 秒（长按连续触发） | `,` / `.` |
| **LT / RT** | 上一个 / 下一个视频 | `[` / `]` |
| **十字键 ↑ / ↓** | 音量 + / −（每步 25%，长按连发） | 音量滑块 |
| **A** | 播放 / 暂停 | `F` / `P` |

- **只在「电视投屏中 + 窗口收起」时生效**；看电视时这几颗键会被接管（屏蔽游戏响应），离开电视立刻恢复原样。摇杆、其他按键始终照常传给游戏。
- 支持 Xbox 手柄与走 XInput 的第三方手柄；PS / Switch 手柄需先经 Steam Input 或 DS4Windows 映射成 XInput。
- 全部按键、默认音量、日志档位与过滤器都可以在 `yutv.toml` 中调整；写 `"none"` 表示解绑该热键。

### 日志与诊断

- 日志**默认常开**（`log_level = "basic"`），写在 `mods\FaKeU-TV.log`；单文件上限 512 KB，超出后旧文件自动改名为 `FaKeU-TV.log.prev`。
- 档位：`log_level = "off" | "basic" | "verbose"`，或环境变量 `YUTV_LOG=verbose` 临时覆盖。
- `%LOCALAPPDATA%\FaKeU-TV\version.txt` 记录当前运行的版本号与最近一次界面初始化时间。

## 排障

- **按 `T` 没反应**：确认游戏是通过 VODKA / VISE 加载器启动的（直接 Steam 启动不会加载模组）；进入游戏、能操作角色后再按（启动画面/加载阶段按热键本来就没反应，模组最多等 150 秒 Bink2 加载）；看 `mods\FaKeU-TV.log` 里是否有 `FaKeU-TV v3.1.x starting` 与 `activation: machine=… status=ok`。
- **激活窗口**：把窗口里显示的机器码完整复制（`XXXX-XXXX-XXXX-XXXX`）发给作者换取验证码；粘贴后点「激活」或按回车。激活成功后生成 `mods\yutv.license`。重装系统 / 更换硬件 / 删掉许可文件后需要重新激活。
- **画面黑屏 / 没声音**：确认游戏内电视已打开并按了 `Y`；确认 `ffmpeg.exe` 与 `yutv.asi` 在同一目录。

---

> 感谢原作者 **[Yuskay0](https://libertycity.net/user/Yuskay0/)** 的开源作品 [YuTV-GTA-VI](https://github.com/Yuskay0/YuTV-GTA-VI)，本项目在其基础上重制；上游部分的 MIT 声明见 [LICENSE-YuTV-GTA-VI.txt](LICENSE-YuTV-GTA-VI.txt)。
>
> 法克鱿TV（FaKeU-TV）自 v3.1.11 起为闭源专有软件，许可条款见 [LICENSE](LICENSE)。
