# WHCPSim Studio

Standalone desktop **Wellhead Control Panel (WHCP)** hydraulic schematic CAD editor, real-time implicit nodal physics simulator, PLC ladder logic engine, BOM/Excel catalog manager, and multi-sheet engineering print composer for Windows.

[**Download (Releases)**](https://github.com/whcpsim/whcpsim-studio/releases) · [**Website**](https://whcpsim.com) · [**Online Documentation**](https://whcpsim.com/docs/) · [**User Guide (PDF)**](https://github.com/whcpsim/whcpsim-studio/releases/download/v1.0.0/WHCPSim-Studio-v1.0.0-User-Guide.pdf) · [**Report a Bug**](https://github.com/whcpsim/whcpsim-studio/issues)

![WHCPSim Studio CAD Editor](https://whcpsim.com/screenshots/cad_editor.png)

---

## Key Features

- **ISO 1219-1 Hydraulic CAD**: 36 hydraulic, instrumentation, actuator, and electrical control components with magnetic snapping, wire-drop Tee/Cross-Tee insertion, port-based Align & Distribute, upright horizontal mirroring (`X`), orthogonal routing with bridge jumpers, Dark/Light/Follow Windows UI themes, and dockable/floatable toolbars & sidebars.
- **Inline Tubing Size Callouts (`U`) & Spec Pill**: Compact P&ID tubing specs (`1/4"x.035"`, `1/4"x.070"C&T`) rendered once per continuous header and at size transitions, plus a live hover/selection spec, MAWP, and pressure pill.
- **Live Design Rule Check (DRC)**: 21 configurable background DRC rules covering pressure-zone PRV coverage, under-rated and oversized tubing MAWP, component MAWP, instrument ranges, suction sizing, open drain/vent ports, and PLC syntax — with 1-click Auto-Fixes and single-step Undo.
- **Real-Time Nodal Physics & Charging Time Analysis (`Ctrl+Shift+C`)**: Sparse implicit hydraulic solver with integral pump discharge check valves, accumulator polytropic gas compression (`n = 1.12`), 1:1 intensifier free-flow bypass, and `0.5x`–`8x` simulation speed.
- **PLC Ladder Logic & Floating Console**: Standalone PLC Ladder editor with live rung highlighting, SVG/PNG export, and an interactive floating PLC & Electrical Console (`ESD`, `PSD`, `F&G`, pushbuttons, timers, solenoids).
- **BOM, In-App Catalog Editor & Multi-Sheet Exports**: Natural 2-letter BOM IDs, in-app Catalog Editor with reviewed 2-way `Catalog_Data.xlsx` sync, Sheet Composer with custom 2D titleblock grid & vector SVG logos, and multi-page **PDF**, **SVG**, **PNG**, and **AutoCAD DXF** export.

## Quick Start (Windows x64)

1. Download `WHCPSim-Studio-v1.0.0-win64.zip` from the [**Releases**](https://github.com/whcpsim/whcpsim-studio/releases) page (optional: verify against the accompanying `.sha256` file).
2. Extract the archive to any folder — no installer and no external VC++ runtime DLLs required.
3. Run **`whcpsim_studio.exe`**.
4. Open a sample schematic from `schematics/` (or start from scratch using the [**Online Tutorial**](https://whcpsim.com/docs/tutorial.html)).
5. Press **`Space`** to start/pause live simulation, press **`F1`** for offline contextual Help, or read the bundled `WHCPSim-Studio-v1.0.0-User-Guide.pdf` (also downloadable separately via [**User Guide (PDF)**](https://github.com/whcpsim/whcpsim-studio/releases/download/v1.0.0/WHCPSim-Studio-v1.0.0-User-Guide.pdf)).

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Space` / `F5` | Start / Pause simulation · Reset system pressure |
| `Ctrl + Shift + C` | Charging Time Analysis |
| `Ctrl + N / O / S` | New / Open / Save (`Ctrl + Shift + S` Save As) |
| `Ctrl + Z / Y` | Undo / Redo (Schematic & Sheet Composer) |
| `Ctrl + C / X / V / D` | Copy / Cut / Paste / Duplicate |
| `Ctrl + F` / `Ctrl + ,` | Find Component · Preferences |
| `R` / `Shift + R` / `X` | Rotate 90° CW / CCW / Flip Horizontal |
| `I` / `T` / `U` | Toggle Component IDs / Tags / Tubing Sizes |
| `F8` / `G` | Toggle Ortho Lock / Canvas Grid |
| `B` / `L` | Toggle BOM / PLC Ladder Window |
| `S` / `Ctrl + P` | Toggle Sheet Composer · Print / Export PDF |
| `F` / `Z` / `1` / `+` / `-` | Fit View / Zoom Selection / Zoom 100% / Zoom In / Out |
| `F1` / `Esc` | Offline User Guide / Cancel or Clear Selection |

## Support & Feedback

- **Bug Reports & Feature Requests**: Open an issue in the [**Issues**](https://github.com/whcpsim/whcpsim-studio/issues) tab.
- **Documentation**: [whcpsim.com/docs](https://whcpsim.com/docs/)
- **Contact**: `support@whcpsim.com`
- **Support Development**: [Buy Me a Coffee](https://www.paypal.com/ncp/payment/LEYDLHD5KQLNC)

> This repository hosts public Windows release distributions and user issue tracking for **WHCPSim Studio**.
