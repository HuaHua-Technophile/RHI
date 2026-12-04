<a name="rhi--reshade-hdr-installer"></a>

# 🖥️ RHI · ReShade HDR Installer

<p align="center">
  <a href="https://huahua-technophile.github.io/RHI/">
    <img src="docs/showcase/banner.jpg" width="1200" alt="RHI 项目横幅，旁边展示上游历史界面的组件列表">
  </a>
</p>

**在 Windows 上按游戏查看图形组件。** RHI 由 [RankFTW](https://github.com/RankFTW) 开发。打开一款游戏的详情，可以在同一处查看 ReShade、RenoDX、帧率限制器等组件的安装状态和版本。

> [!IMPORTANT]
> 仅用于单人游戏。ReShade 加载项、帧生成或其他图形修改可能触发反作弊，也可能违反游戏规则。请勿在多人或反作弊环境中使用这些修改。

<p align="center">
  <a href="#先看界面">🖼️&nbsp;界面</a>
  · <a href="#一款游戏怎么开始">🎮&nbsp;单人</a>
  · <a href="#获取官方发行版">⬇️&nbsp;发行</a>
</p>

<p align="center">
  <a href="https://huahua-technophile.github.io/RHI/">项目图文介绍</a>
  · <a href="#源码导航">🧰&nbsp;C# 源码</a>
</p>

这里是 HuaHua-Technophile 的源码 fork。安装包、发行说明和目前支持的游戏由原项目维护。

<a name="先看界面"></a>

## 🖼️ 先看界面

**先认一张详情页。** 核对游戏名称和安装路径，再看组件列表里的名称、安装状态与版本。截图可点击放大。

<p align="center">
  <a href="https://github.com/RankFTW/RHI/blob/2801216d44e93146a315b0eae3989cd8c9a2b68b/screenshots/game_view.png">
    <img src="docs/showcase/workbench.png" width="706" alt="RHI 历史版本的组件列表，可按行查看组件名称、状态和版本">
  </a>
</p>

*组件列表截取自 RankFTW 的 RHI v2.0.0 历史界面。操作与适用范围请以你安装的版本为准。* [查看上游发行记录](https://github.com/RankFTW/RHI/releases)

**怎么看这张图**

- **名称**帮助定位 ReShade、RenoDX 等组件。
- **状态**用来判断这一项在对应游戏里的安装情况。
- **版本**便于与上游发行说明或自己记录的配置对照。

<a name="从哪里读起"></a>

## 🧭 从哪里读起

| 你想做什么 | 建议先看 |
| --- | --- |
| 找 Windows 安装包 | [上游发行版](#获取官方发行版)，核对发布者和你打开的版本。 |
| 了解界面与组件 | [组件面板](#先看界面)和[单款游戏的操作顺序](#一款游戏怎么开始)。 |
| 读这个 fork 的 C# 源码 | [源码导航](#源码导航)，从检测、游戏卡片或组件服务切入。 |
| 查原版参数与排错说明 | [原英文参考](#原英文参考)和[详细指南](docs/DETAILED_GUIDE.md)。使用新版时，也可从[上游 README](https://github.com/RankFTW/RHI/blob/main/README.md)找对应入口。 |

<a name="一款游戏怎么开始"></a>

## 🎮 一款游戏怎么开始

[![RHI 单人游戏图形设置流程示意：核对游戏、查看组件、记录更改](docs/showcase/component-flow.png)](docs/showcase/component-flow.png)

1. **从游戏库确认目标。** 先找一款你只在单人环境游玩的游戏，核对名称和安装路径。库中找不到时，先查[原版排错表](https://github.com/HuaHua-Technophile/RHI/blob/2801216d44e93146a315b0eae3989cd8c9a2b68b/README.md#troubleshooting)的 Game not detected 项。
2. **打开这款游戏的详情。** ReShade 提供着色器与加载项框架，RenoDX 为有对应适配的游戏提供 HDR 模组。帧率限制器每款游戏选一项。想比较 ReLimiter 和 Display Commander，可先查[上游帧率控制说明](https://github.com/RankFTW/RHI/blob/main/docs/DETAILED_GUIDE.md#frame-limiters)，再看这款游戏的组件详情。
3. **先看清已有配置，再改动一项。** 如果游戏目录已有图形组件、自定义预设或先前手动安装的文件，先记下你要保留的配置。一次只检查和更改一项，更容易判断变化来自哪里。画面异常时，先回到所选游戏的详情查看这项组件的状态，再查[上游指南](https://github.com/RankFTW/RHI/blob/main/README.md)或[发布说明](https://github.com/RankFTW/RHI/releases)。

组件是否适用取决于具体游戏、图形 API、硬件、驱动和模块版本。游戏库找到游戏后，先对照[所用版本的发行说明](https://github.com/RankFTW/RHI/releases)，再看该游戏详情页里每项组件的说明。

<a name="获取官方发行版"></a>

## ⬇️ 获取官方发行版

| 项目 | 说明 |
| --- | --- |
| 发行 | [RankFTW/RHI 的 GitHub Releases](https://github.com/RankFTW/RHI/releases/latest)。在发行页打开 Assets，找 Windows 安装程序及该版说明。 |
| 系统 | 上游文档列出 64 位 Windows 10 或 11，以及 [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0)。如果程序提示缺少 Windows App Runtime 2.5，按所选版本的上游说明补齐运行时。 |
| 源码 | [HuaHua-Technophile/RHI](https://github.com/HuaHua-Technophile/RHI) 是源码 fork。它的 C# 工程和原英文参考对应这个分支，和上游最新发行版可能不同。 |

<a name="源码导航"></a>

## 🛠️ 源码导航

- **识别游戏。** [游戏检测服务](RenoDXCommander/Services/GameDetectionService.cs)收集检测结果，[游戏库服务](RenoDXCommander/Services/GameLibraryService.cs)维护游戏库记录。
- **从详情页找到状态。** [详情页构建](RenoDXCommander/DetailPanelBuilder.cs)组织各组件的界面，[游戏卡片 ViewModel](RenoDXCommander/ViewModels/GameCardViewModel.cs)管理显示的安装状态。
- **追踪配置数据。** 找游戏与组件条目，从 [manifest.json](manifest.json) 和[字段参考](docs/manifest-field-reference.md)开始。找保存的着色器配置，从[着色器配置服务](RenoDXCommander/Services/ShaderProfileService.cs)开始。
- **读工程与已有测试。** [解决方案](RenoDXCommander.sln)列出项目，[WinUI 工程](RenoDXCommander/RenoDXCommander.csproj)定义应用目标，[核心逻辑测试](RenoDXCommander.Tests/CoreLogicTests.cs)给出多个检测和配置相关的用例。

<a name="作者与授权"></a>

## 📜 作者与授权

原项目由 [RankFTW](https://github.com/RankFTW/RHI) 及贡献者维护，源码授权见本仓库的 [GPL-3.0 LICENSE](LICENSE)。ReShade、RenoDX 等组件各有自己的作者与授权，具体可查[原英文文档的第三方组件表](https://github.com/HuaHua-Technophile/RHI/blob/2801216d44e93146a315b0eae3989cd8c9a2b68b/README.md#third-party-components)。

<a name="原英文参考"></a>

## 📚 原英文参考

原文保留了功能列表、排错说明与致谢。旧截图、组件数量、适用范围和操作说明记录了此 fork 当时的状态。正在使用当前发行版时，请先查[上游当前文档](https://github.com/RankFTW/RHI/blob/main/README.md)。

<details>
<summary>RankFTW original README</summary>


One app to manage HDR mods across your entire PC game library. RHI auto-detects games from eight storefronts, installs and updates ReShade, RenoDX, frame limiters, DLSS/Streamline, OptiScaler, and more — all with per-game control and zero manual configuration.

![RHI](screenshots/game_view.png)

> **⚠ Single-player only.** RHI installs ReShade with addon support, which may trigger anti-cheat in online games. Uninstall before playing multiplayer.

---

## Why RHI?

- **8-store detection** — Steam, GOG, Epic, EA App, Ubisoft Connect, Xbox/Game Pass, Battle.net, Rockstar. No manual setup.
- **10 managed components** — ReShade, RenoDX, RenoDX Upgrade, ReLimiter, Display Commander, OptiScaler, RE Framework, Luma Framework, DXVK, DOF Fix. One-click install, update, and removal for each.
- **46 shader packs** — RHI Managed (built-in packs), Custom (your own shaders), or Off (no shader deployment). Global or per-game. Per-file selection lets you tick only the individual shaders you want. Save, load, and share named shader profiles — export to a zip and paste into Discord.
- **Generic Luma for all DX11 UE games** — every DX11 Unreal Engine game in your library gets a Luma row. Game-specific Engine.ini tweaks and launch args are applied automatically on install.
- **DLSS & Streamline management** — swap SR, Ray Reconstruction, and Frame Generation independently. Update or downgrade Streamline as a set. Per-game DLSS presets without NVIDIA Profile Inspector.
- **Nvidia Profile Overrides** — VSync, Low Latency, Smooth Motion, Power Mode, ReBAR, Multi Frame Generation, DLSS render scale (33–100%). All per-game, written directly to NVIDIA driver profiles.
- **Batch deploy** — update DLSS/Streamline versions and presets across multiple games at once.
- **DLSS & Streamline Defaults** — configure preferred versions, presets, and render scales. One-click Quick Apply per game.
- **Profile Export/Import** — back up all per-game NVIDIA profile settings to JSON. Restore after driver updates.
- **Drag-and-drop** — drop an exe, addon, preset, Luma archive, or URL. RHI figures out what to do.
- **Two view modes** — Detail and Compact. Toggle between them in one click.
- **Game Launch** — Steam uses `-applaunch` (with overlay and playtime tracking), Epic uses its protocol, everything else launches directly. Custom exe and arguments per game.
- **HDR Auto-Toggle** — automatically enables Windows HDR on game launch and disables on exit. Global or per-game. No more manual toggling in Windows Settings.
- **Running game indicator** — sidebar highlights green when a game launched through RHI is running.
- **System Tray & Jump List** — minimize to the system tray on close. Right-click the tray or taskbar icon to launch recent games instantly.
- **Automatic background updates** — all mod and app updates re-checked every 4 hours while running.
- **Custom Addons** — drop `.addon64`/`.addon32` files in the Custom folder. They appear in the Addon Manager with on/off toggles.
- **Digital Vibrance** — per-display color saturation control (0–100) restored automatically on startup.
- **DLSS / Streamline Auto-Update** — games on the latest version are automatically swapped when a new release appears. Manually chosen older versions are left alone.
- **Peak Brightness** — set your monitor's peak nits once, automatically written to all reshade.ini files on every deploy.
- **Luma + RenoDX coexistence** — for compatible games, both frameworks run side by side.
- **Ryubing emulator support** — 9 Switch game addons from Souperman9, downloaded and deployed in one click. Addons self-select which game is running.
- **RTX HDR per-game toggle** — enable NVIDIA's driver-level HDR injection for any game. Configure Peak Brightness, Contrast, Saturation, Middle Grey, and Debanding. Requires NVIDIA App with Overlay and Game Filters enabled.
- **Custom ReShade auto-redeploy** — update a custom ReShade DLL in the Custom folder and it's automatically redeployed to all games using it. Checked on Refresh and every 4 hours.
- **Start with Windows** — launch minimized to the system tray on Windows startup.
- **UE-Extended auto-configuration** — reshade.ini `[renodx]` section and Engine.ini HDR settings are written automatically.
- **Nexus Mods update alerts** — GraphQL API, no API key required.
- **Remote manifest** — game-specific fixes pushed over the air without app updates.
- **Foreign DLL protection** — binary signature scanning prevents accidental overwrites of DXVK, Special K, ENB, etc.
- **Addon file watcher** — auto-detects new addons in your Downloads folder and prompts to install.
- **Message of the Day** — important notices delivered on launch when something changes.

---

## Managed Components

| Component | What it does |
|-----------|-------------|
| [ReShade](https://reshade.me) | Post-processing injection framework. Channels: Stable, Nightly, Custom (user DLLs), Legacy (pin to 6.0.0+), No Addons. |
| [RenoDX](https://github.com/clshortfuse/renodx) | HDR mod framework. Game-specific mods matched from the RenoDX wiki with generic Unreal/Unity/UE-Extended fallbacks. |
| [ReLimiter](https://github.com/RankFTW/ReLimiter) | Frame pacing addon with configurable OSD hotkey and shared presets. |
| [Display Commander](https://github.com/pmnoxx/display-commander) | Alternative frame rate limiter. Mutually exclusive with ReLimiter. |
| [OptiScaler](https://github.com/optiscaler/OptiScaler) | Upscaler redirection (DLSS ↔ FSR ↔ XeSS) and frame generation on any GPU. Stable and Nightly channels. Per-game FG settings, presets, and DLSS SR/RR/Render Scale controls via the ⚙ cog. |
| [RE Framework](https://github.com/praydog/REFramework-nightly) | Required for ReShade on RE Engine games (Monster Hunter Wilds, Resident Evil, DMC5, SF6, etc.). |
| [Luma Framework](https://github.com/Filoppi/Luma-Framework) | HDR modding framework for DX11 games. Supported for named mods and all DX11 Unreal Engine games (generic). ReShade and DLSS managed by RHI on all Luma games. |
| [DXVK](https://github.com/doitsujin/dxvk) | DirectX-to-Vulkan translation for DX8–DX10 games. Variants: Development, Stable, Lilium HDR (scRGB output). Per-game selection. |
| [DOF Fix](https://github.com/RankFTW/rhi-repo/releases) | Fixes depth-of-field stepping/tiling artifacts in Unreal Engine 5.0–5.6 games. One-click install, participates in Update All. |
| [RenoDX Upgrade](https://github.com/OopyDoopy/renodx) | Inverse tone mapping and resource upgrades for HDR in DX9+ games. Use with RenoFX shader for full HDR conversion. Not needed with RenoDX/Luma mods. |

---

## Key Features

### DLSS & Streamline

- Swap DLSS SR, Ray Reconstruction, and Frame Generation to any version independently
- Update or downgrade Streamline as a complete set
- DLSS presets per game — SR: Default/J/K/L/M · RR: Default/D/E · FG: Default/A/B
- DLSS render scale override: 33–100% per game for both SR and RR
- Multi Frame Generation (RTX 50 Series): Mode (Default/Fixed/Dynamic), Frame Count (2x–6x), Target FPS
- Quick Apply deploys your configured defaults to any game in one click
- Batch Deploy updates versions + presets across multiple games simultaneously
- Backup/restore per game (`.original` files)

### Nvidia Profile Overrides

All per-game via NVIDIA driver profiles. Requires admin (Task Scheduler-based persistent elevation available).

- **VSync** — Mode + Tear Control
- **Low Latency** — Off / On / Ultra
- **Smooth Motion** — Enable + APIs + Flip Pacing
- **Power Mode** — Adaptive / Prefer Max Performance / Optimal
- **ReBAR** — Enable / Mode / Size Limit
- **FPS Limit** — VRR-optimal presets or custom value. Auto-disabled per-game when ReLimiter/DC installed.
- **G-Sync** — Per-game disable toggle
- **Profile Export/Import** — back up all settings to JSON, restore after driver updates

### Global Nvidia Settings (Settings page)

- Shader Cache Size
- Shader Pre-Compile
- G-Sync Mode
- Preferred Refresh Rate
- Global ReBAR (On/Off + Size)
- DLSS On-Screen Indicator
- FPS Limit (Frame Rate Limiter V3)
- G-Sync Enable
- G-Sync On-Screen Indicator
- Digital Vibrance (per-display)
- DMFG Defaults (Frame Count + Target FPS)

### Admin Mode

Task Scheduler-based persistent elevation. Toggle Off/On in Settings. When enabled, RHI silently relaunches elevated on startup — no per-operation UAC prompts. Required for ReBAR, Low Latency (ULL), Smooth Motion writes. Drop Helper provides Discord drag-and-drop in admin mode.

### Per-Game Overrides

DLL naming · Shader mode (Global/Custom/Select/Off) · Addon mode (Global/Select/Off) · Bitness · Graphics API · ReShade channel (Stable/Nightly/Custom/Legacy/No Addons) · DXVK variant · Launch exe + arguments · Update inclusion toggles · Wiki name mapping · HDR auto-toggle · G-Sync disable · Keep ReShade.ini Updated (per-game lock to prevent automatic reshade.ini changes)

### DOF Fix

One-click install for Unreal Engine 5.0–5.6 games that have depth-of-field stepping/tiling artifacts. Participates in Update All. Eligibility detected automatically from engine version or forced via manifest.

### OptiScaler

Upscaler redirection and frame generation with Stable and Nightly channels. The ⚙ cog provides per-game settings including FG Input/Output/Nvngx Override, HUD Fix, DLSS SR/RR presets, Render Scale, Streamline/DLSS Enabler deployment, and 4 user-configurable presets (Nightly). Engine.ini tweaks for Unreal Engine games. A two-combo upscaler selector lets you pick the upscaler per API (DX11, DX12, Vulkan) without editing the INI manually.

### HDR Gaming Database

The RenoDX Info button links directly to HDR Gaming Database entries for supported games.

### UW Fix & Ultra+ Links

Quick links to ultrawide fixes (Lyall, RoseTheFlower, p1xel8ted) and Ultra+ mods appear on game cards when available.

---

## Quick Start

1. **Download and run RHI** — your game library appears automatically.
2. **Pick a game** from the sidebar. Search or use filter chips to narrow the list.
3. **Click Install** on the components you want — ReShade, RenoDX, a frame limiter.
4. **Launch the game**, press **Home** to open ReShade, go to **Add-ons**, and configure RenoDX.
5. **Pick your shaders** — click the **Shaders/Addons** toolbar button and choose Global Shaders. Expand any pack to select individual `.fx` files, save the selection as a named profile, or export it to share.

---

## Download

Grab the latest release from the [GitHub Releases page](https://github.com/RankFTW/RHI/releases).

**Requirements:**
- Windows 10/11 (x64)
- [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0)
- NVIDIA GPU recommended for DLSS/Streamline and Profile Override features (AMD/Intel supported for everything else)

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Game not detected | **Add Game** in Settings — pick the game's exe and name it |
| Xbox games missing | Click **Refresh** — Game Pass detection may need a moment |
| ReShade not loading | Check the install path via 📁 — the DLL must sit next to the game exe |
| Black screen (Unreal) | ReShade → Add-ons → RenoDX → set `R10G10B10A2_UNORM` to `output size` |
| UE-Extended not working | Enable HDR in the game's display settings first |
| Downloads failing | Click **Refresh**, or clear cache from Settings → Open Downloads Cache |
| DLSS presets not applying | Enable Admin Mode in Settings, or run RHI as administrator |
| Everything out of sync | Settings → **Full Refresh** clears all caches and re-scans |

For the full reference covering every feature, see the [Detailed Guide](docs/DETAILED_GUIDE.md).

---

## Third-Party Components

| Component | Author | Licence |
|-----------|--------|---------|
| [ReShade](https://reshade.me) | Crosire | [BSD 3-Clause](https://github.com/crosire/reshade/blob/main/LICENSE.md) |
| [RenoDX](https://github.com/clshortfuse/renodx) | clshortfuse & contributors | [MIT](https://github.com/clshortfuse/renodx/blob/main/LICENSE) |
| [ReLimiter](https://github.com/RankFTW/ReLimiter) | RankFTW | Source-available |
| [Display Commander](https://github.com/pmnoxx/display-commander) | pmnoxx | [GPL-3](https://github.com/pmnoxx/display-commander/blob/main/LICENSE) |
| [RE Framework](https://github.com/praydog/REFramework-nightly) | praydog | [MIT](https://github.com/praydog/REFramework/blob/master/LICENSE) |
| [Luma Framework](https://github.com/Filoppi/Luma-Framework) | Pumbo (Filoppi) | Source-available |
| [OptiScaler](https://github.com/optiscaler/OptiScaler) | OptiScaler contributors | Source-available |
| [DXVK](https://github.com/doitsujin/dxvk) | doitsujin & contributors | [Zlib](https://github.com/doitsujin/dxvk/blob/master/LICENSE) |
| [DXVK HDR-mod](https://github.com/EndlesslyFlowering/dxvk) | EndlesslyFlowering (Lilium) | [Zlib](https://github.com/EndlesslyFlowering/dxvk/blob/HDR-mod/LICENSE) |
| [DOF Fix](https://github.com/RankFTW/rhi-repo/releases) | Lazorr | Source-available |
| [7-Zip](https://www.7-zip.org/) | Igor Pavlov | [LGPL-2.1 / BSD-3-Clause](https://www.7-zip.org/license.txt) |

> RHI is an unofficial third-party tool, not affiliated with or endorsed by the RenoDX project, Crosire, or the Luma Framework. All mod files are downloaded from their official sources at runtime and are not redistributed.

---

## Acknowledgements

RHI would not be possible without the hard work of the entire RenoDX team and [Crosire](https://reshade.me), the creator of ReShade. Thank you to every mod author, contributor, and tester who keeps pushing PC HDR forward.

---

## Links

[RenoDX](https://github.com/clshortfuse/renodx) · [RenoDX Wiki](https://github.com/clshortfuse/renodx/wiki/Mods) · [ReShade](https://reshade.me) · [Luma Framework](https://github.com/Filoppi/Luma-Framework) · [Luma Mods List](https://github.com/Filoppi/Luma-Framework/wiki/Mods-List) · [ReLimiter](https://github.com/RankFTW/ReLimiter) · [HDR Guides](https://www.hdrmods.com)

[RenoDX Discord](https://discord.gg/gF4GRJWZ2A) · [HDR Den Discord](https://discord.gg/k3cDruEQ) · [RHI Support](https://discordapp.com/channels/1296187754979528747/1475173660686815374) · [Ultra+ Discord](https://discord.gg/pQtPYcdE)

[Support RHI on Ko-Fi ☕](https://ko-fi.com/rankftw)


</details>
