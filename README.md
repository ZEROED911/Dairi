<div align="center">

# DAIRI

**Standalone Windows x64 DirectX 12 Compatibility Runtime & Graphite Launcher**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0E0E10?style=for-the-badge&logo=windows&logoColor=E09F3E)](https://github.com/ZEROED911/dairi/releases)
[![CPU](https://img.shields.io/badge/CPU-x86--64--v3%20Portable-0E0E10?style=for-the-badge&color=E09F3E)](https://github.com/ZEROED911/dairi/releases)
[![Renderer](https://img.shields.io/badge/Renderer-DirectX%2012%20%7C%20Vulkan%20Soon-0E0E10?style=for-the-badge&logo=directx&logoColor=E09F3E)](https://github.com/ZEROED911/dairi/releases)
[![NVIDIA RTX](https://img.shields.io/badge/NVIDIA-RTX%2020--50%20Full%20Support-0E0E10?style=for-the-badge&logo=nvidia&logoColor=76B900)](https://github.com/ZEROED911/dairi/releases)
[![License](https://img.shields.io/badge/License-GPL--3.0--or--later-0E0E10?style=for-the-badge&color=E09F3E)](LICENSE)

*Built from the ground up for low-overhead DirectX 12 execution, modern NVIDIA RTX & Blackwell pipelines, full startup shader pre-warming, and the zero-cost-idle **Graphite** launcher.*

</div>

---

## GPU Support Matrix

| GPU Tier | Status | Supported Stack |
|---|---|---|
| **NVIDIA RTX 50 Series** *(Blackwell)* | **Full First-Class Support** *(Primary Target)* | Complete stack: **DLSS 5 Neural Rendering** *(verified on-demand official download)*, **Multi-Frame Generation (`2×–6×` / `Dynamic`)**, **Auto-VRR Refresh-Rate Cap**, **DLSS Super Resolution & Ray Reconstruction**, **NVIDIA Reflex**, **DirectStorage 1.3**, **RTXMU**, **Pre-UI Film Colour / 3D LUT**, **DAIRI Ultra**, **F10 / F9 Suite**. |
| **NVIDIA RTX 40 Series** *(Ada)* | **Full Support** | **DLSS Frame Generation (`2×`)**, **DLSS SR / RR**, **NVIDIA Reflex**, **Auto-VRR Cap**, **DirectStorage 1.3**, **RTXMU**, **Pre-UI Film Colour / 3D LUT**, **DAIRI Ultra**, **F10 / F9 Suite**. *(RTX 50-only features stay cleanly locked).* |
| **NVIDIA RTX 20 / 30 Series** *(Turing / Ampere)* | **Full Support** | **DLSS SR / RR**, **NVIDIA Reflex**, **DirectStorage 1.3**, **RTXMU**, **Pre-UI Film Colour / 3D LUT**, **DAIRI Ultra**, **F10 / F9 Suite**. |
| **AMD Radeon & Intel Arc** *(DX12)* | **Basic / Untuned** *("Pray & Play")* | Runs via **AMD FSR**, **Intel XeSS**, or **Built-in** upscaling with **DirectStorage 1.3**, **Pre-UI Film Colour / 3D LUT**, **Graphite Launcher**, and **F10 / F9**. *(See Team Red note below!)* |

> [!TIP]
> **A Friendly Note to Team Red (AMD Radeon GPU Owners) ❤️**
> Look, we genuinely respect the price-to-performance hustle — and yes, **DAIRI does boot and run on Radeon DX12 cards** with FSR, DirectStorage 1.3, Film Colour, and the full Graphite / F10 / F9 suite.
> That said, DAIRI v1.0 was forged inside an **RTX Blackwell bunker** with **zero dedicated AMD GPU tuning** so far. So if you're rolling on Team Red today: enjoy FSR, keep a lucky charm next to your PC for Adrenalin driver timeouts, try not to look too closely when your RTX friends flip on **`DLSS 5 + 6× Dynamic MFG`**, and maybe casually browse RTX deals while shaders warm up 😉.
> *(Plot twist: **AMD Ryzen CPUs** are 100% first-class citizens here — and real logs from brave Radeon pioneers are genuinely welcome for future updates!)*

- **CPU Support:** Portable **`x86-64-v3`** build (runs cleanly across modern Intel Core & AMD Ryzen CPUs).
- **Display Support:** Full **`720p–4K`** and Ultrawide (**`16:9 / 16:10 / 21:9 / 32:9`**) with **automatic VRR refresh-rate detection** for any monitor (`60 / 120 / 144 / 165 / 240 / 360 Hz`).

---

## What Sets DAIRI Apart

### DirectX 12 Core (`DAIRI.exe`)
- **Full Startup Shader Pre-Warming + Title Input Gate:** Pre-warms every saved shader pair in parallel during startup behind a clean **`Preparing shaders X / Y`** progress bar, holding title-screen input until `100%` ready so players never jump into the world mid-compile.
- **Expanded World-Streaming Cache + DirectStorage 1.3 (`16 GB` Default Cap):** Eliminates redundant mid-drive block re-reads and caps the entire DirectStorage disk cache cleanly (`16 GB` default, configurable down to `0 GB` so it never silently fills your drive).
- **Smooth Frame Generation & Auto-VRR Pacing:** Corrected FG camera timing for clean silhouette edges, paired with `2×–6×` / `Dynamic` Multi-Frame Generation, automatic per-monitor VRR capping, and NVIDIA Reflex.
- **DLSS 5 Neural Rendering (Opt-In, RTX 50):** Semantic G-Buffer & stencil masks preserve HUD and character pixels bit-for-bit while enhancing scene lighting and materials.
- **Pre-UI Film Colour & 3D LUT (`.cube`):** HDR10 & SDR compatible cinematic grading applied prior to UI and Frame Generation, keeping HUD elements untouched.
- **DAIRI Ultra Profile:** Verified high-detail profile raising genuine engine-read quality levers with zero placebo switches.

### Graphite Launcher (`DAIRI-Launcher.exe`)
- **Interactive Live Visualizers:** Real-time resolution & aspect framing, Draw Distance radar, Gamma curve, Dynamic MFG / VRR cadence timeline, DLSS 5 protection diagram, and an interactive **`Before | Graded`** Film Colour preview sharing the exact same math as the engine.
- **Zero-Cost Idle (`0%` GPU):** Freezes every animation, timer, and off-tab console DOM update the instant the session launches or the window is minimized.
- **Graphite Runtime Manager:** One-click official runtime downloads and streamlined local imports verified with background Authenticode integrity checks.
- **Atomic One-Click Updater & Instant Rollback:** `SHA-256`-verified staged updates with a dedicated **Rollback to Last Known Good** button — never touching saves, settings, shader caches, or runtimes.
- **Active Renderer:** DirectX 12 (`Vulkan` is cleanly marked **`Soon`** for a future release).

### In-Game `F10` Settings & `F9` Telemetry Suite
- **`F10` Full-Screen Settings Menu:** Native-style two-column layout with full Gamepad (`LB/RB`, `D-Pad`, `A/B`), Keyboard, and Mouse navigation, live contextual descriptions, smart mutual-exclusion locks, Pause-screen quick entry (**Click** or **`View + A`**), and automatic two-way sync back to Graphite after exit.
- **`F9` Post-FG Telemetry Overlay (4 Modes):** Switch seamlessly between **`Off`**, **`Minimal`**, **`Detailed`**, and **`Full`** (frame-time sparkline, CPU/GPU pass breakdown, Ray Tracing / PTLAS / RTXMU metrics, Reflex PCL latency, segmented VRAM/RAM usage, and shader progress) — rendered after Frame Generation and auto-hidden whenever `F10` is open.

---

## Quick Start

1. Download **`DAIRI-v1.0.zip`** from [**Releases**](https://github.com/ZEROED911/dairi/releases) and verify its digest against **`SHA256SUMS.txt`**.
2. Extract the entire archive into one clean folder (keep `DAIRI-Launcher.exe`, `DAIRI.exe`, `shader-replace/`, and the included runtime DLLs together).
3. Open **`DAIRI-Launcher.exe`** and confirm **`PC Setup`** shows all checks clean.
4. *(Optional — RTX 50)* Open **`Runtimes`** to download the official signed **DLSS 5** runtime directly from NVIDIA in one click.
5. Click **`Play`**!
   - Press **`F10`** (or **`View + A`** while paused) for in-game settings.
   - Press **`F9`** to cycle `Off / Minimal / Detailed / Full` telemetry.

---

## Independence, Integrity & Licensing

- **Independent Open-Source Project:** DAIRI is an independent DirectX 12 compatibility runtime and launcher. It is **not** affiliated with, endorsed by, sponsored by, or associated with any game publisher, console manufacturer, or GPU vendor. All third-party product names and trademarks belong to their respective owners and are used solely for descriptive compatibility reference.
- **Zero Copyrighted Game Files & Zero Proprietary Redistribution:** This repository and its releases contain **no** game executables, **no** copyrighted game assets, and **no** proprietary NVIDIA runtime DLLs (`nvngx_dlssnr.dll`, `nvngx_latewarp.dll`). Users must supply their own legally owned software and fetch optional vendor runtimes directly from their official publishers via the Runtime Manager.
- **Integrity Verification:** Every release ships with **`SHA256SUMS.txt`** and a signed/verified **`DAIRI-update.json`** manifest.
- **License:** Distributed under **GPL-3.0-or-later**. See [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md) for complete terms and upstream third-party notices.
