# Changelog

## v1.0.0 — Initial Public Release

### Engine & DirectX 12 Stack
- Portable **`x86-64-v3`** Windows x64 DirectX 12 production build (`DAIRI.exe`) with PGO + fat-LTO optimization.
- **Full Startup Shader Pre-Warming:** Pre-warms every saved shader pair in parallel during startup behind a title-screen progress indicator and input gate (`Preparing shaders X / Y`).
- **World-Streaming & Storage:** Expanded in-memory streaming cache to eliminate redundant block re-reads during traversal, enabled **DirectStorage 1.3** and **RTXMU** compaction by default, and capped the entire DirectStorage disk cache cleanly (`16 GB` default, `0 GB` disables completely).
- **NVIDIA RTX & Blackwell Integration:**
  - **Streamline v2.14.16** with **DLSS Frame Generation (`2×–6×` & `Dynamic`)**, VRR refresh-rate cap, fixed FG camera matrix timing (eliminating FG silhouette ghosting), and **NVIDIA Reflex**.
  - **DLSS 5 Neural Rendering** (opt-in, RTX 50) with semantic G-Buffer & stencil HUD/character protection and verified on-demand official runtime support.
  - **Pre-UI Film Colour & 3D LUT (`.cube`)** supporting HDR10 & SDR prior to UI and Frame Generation.
  - **DAIRI Ultra** verified high-detail graphics profile.

### Graphite Launcher (`DAIRI-Launcher.exe`)
- New Obsidian & Warm Amber **Graphite** interface with live interactive visualizers (Resolution/Ultrawide `720p–4K`, Draw Distance, Gamma, Frame Pacing & VRR, DLSS 5 protection diagram, and interactive `Before | Graded` Film Colour preview).
- **Zero-Cost Idle (`0%` GPU):** Freezes animations, timers, and off-tab console DOM work while the game is running or minimized.
- **Graphite Runtime Manager:** One-click official downloads and streamlined local runtime import with background integrity checks.
- **Atomic One-Click Updater & Rollback:** `SHA-256`-verified staged updates with `Last Known Good` rollback preserving saves, settings, shader caches, and runtimes.

### In-Game `F10` & `F9` Experience
- Redesigned full-screen **`F10`** settings menu with full Gamepad, Keyboard, and Mouse navigation, Pause-menu quick entry (`Click` or `View + A`), and automatic two-way sync with Graphite.
- Redesigned Post-FG **`F9`** telemetry overlay with 4 modes (`Off`, `Minimal`, `Detailed`, `Full`) and automatic hide while `F10` is open.
