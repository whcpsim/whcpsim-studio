# WHCPSim Studio

Standalone desktop **Wellhead Control Panel (WHCP)** interactive hydraulic and PLC interlock simulator, ISO 1219-1-style schematic CAD editor, BOM/Excel catalog manager, and multi-sheet engineering print composer for Windows — plus a zero-install WebAssembly Live Simulator in your browser.

[**Microsoft Store**](https://apps.microsoft.com/detail/9P1PPD8BBRTD) · [**Portable .zip (Releases)**](https://github.com/whcpsim/whcpsim-studio/releases) · [**Live Web Demo**](https://whcpsim.com/play/) · [**Website**](https://whcpsim.com) · [**Online Documentation**](https://whcpsim.com/docs/) · [**User Guide (PDF)**](https://github.com/whcpsim/whcpsim-studio/releases/download/v1.2.0/WHCPSim-Studio-v1.2.0-User-Guide.pdf) · [**Report a Bug**](https://github.com/whcpsim/whcpsim-studio/issues)

![WHCPSim Studio CAD Editor](https://whcpsim.com/screenshots/cad_editor.png)

---

## Key Features

- **ISO 1219-1 Style Hydraulic CAD & Parametric Well Assembly**: 52 palette components (53 total including internal Tubing Junctions) spanning hydraulic, pneumatic, instrumentation, actuator, electrical control (including Process Pressure Pilot `PP`/`PS`, Electrical Heat Detector `HD`/`TSH`, and 2/2 NC LP Hydraulic Pushbutton `PB`/`PBV`), and a parametric **Well Assembly (X-Mas Tree)** (`WELL`) with API 6A-style valve silhouettes, valve-mounted actuator ports, HIPPS/ESDV/SDV/Angle Choke, and closed-loop flowline PLC feedback — plus magnetic snapping, wire-drop Tee/Cross-Tee insertion, uniform-spec 2-way bends, port-based Align & Distribute, upright horizontal mirroring (`X`), orthogonal routing with bridge jumpers, Dark/Light/Follow Windows UI themes, and dockable/floatable toolbars & sidebars.
- **Annotation Layers, Multi-Text Notes & Tubing Callouts (`U`)**: Active-layer dropdown (`Components & Tubings`, `Labels`, `Tubing Sizes`, `Notes`, `Boxed Notes`), WYSIWYG freeform & pipe-avoided Boxed Notes (with rotated 8-handle resize and bullets/numbering), toggleable compact P&ID tubing specs (`1/4"x.035"`, `1/4"x.070"C&T`) across 28 built-in SS316 and Coned & Threaded (`C&T`) presets, and a live hover/selection spec, MAWP, and pressure pill.
- **Live Design Rule Check (DRC)**: 22 configurable background DRC rules covering pressure-zone PRV coverage, under-rated and oversized tubing MAWP, component MAWP & Burst < MAWP, 2-way bend spec uniformity, Panel Limit wall crossings (`Insert BH`), per-port Well Assembly pressure-zone isolation, instrument ranges, suction sizing, open drain/vent ports, and PLC syntax — with 1-click Auto-Fixes and single-step Undo.
- **Real-Time Nodal Physics, Field Servicing & Charging Time (`Ctrl+Shift+C`)**: Sparse direct LU implicit hydraulic solver with non-reversing pump backflow modeling, pump dry-run wear & seizure (`15 s` electric / `30 s` air-driven), uniform SRK real-gas N₂ accumulators (`27 °C` default `T_amb`/`T₀`, top gas-port bleed depletion, and depressurized `<= 5 bar` field N₂ recharge), gradual hydraulic filter fouling (`500 L` default capacity) & element replacement, 1:1 intensifier free-flow bypass, and `0.5x`–`16x` simulation speed.
- **PLC Ladder Logic, Floating LCP & Web Live Simulator**: IEC-style text PLC interlock engine (16 PLC-eligible device types) with live rung highlighting, SVG/PNG Ladder export, interactive Floating Local Control Panel (`P`), and a zero-install WebAssembly player at [whcpsim.com/play/](https://whcpsim.com/play/) featuring plain-English `"Why Isn't It Moving?"` live diagnostics and a live event announcer ticker.
- **BOM (with Field Umbilicals), Catalog Editor & AutoCAD R2000 DXF**: Native `.whcpsim` schematics (full legacy `.json` compatibility), natural 2-letter BOM IDs with separate Panel Tubing (`TUB-`) vs. Field Umbilical (`UMB-`) rollups, in-app Catalog Editor with reviewed 2-way `Catalog_Data.xlsx` sync, Sheet Composer with custom 2D titleblock grid, vector **SVG / 2D DXF** logos, Show/Hide LCP toggle, bundled Liberation Mono TrueType **PDF**, standalone schematic **SVG**, **AutoCAD R2000 DXF** (`BLOCKS`/`INSERT` + 6 `ATTRIB` tags, `PHANTOM` panel boundary, `BORDER`, `TITLEBLOCK`, `REVISION`, full-color `LOGO`, `BOM`), and bundled context-sensitive offline HTML `F1` Help (`help/`).

## Quick Start (Windows x64)

1. Install directly from the [**Microsoft Store**](https://apps.microsoft.com/detail/9P1PPD8BBRTD) (Microsoft-signed with automatic updates), or download the portable `WHCPSim-Studio-v1.2.0-win64.zip` from the [**Releases**](https://github.com/whcpsim/whcpsim-studio/releases) page (verify against `.sha256`).
2. Extract the archive to any folder — no installer and no external VC++ runtime DLLs required.
3. Run **`whcpsim_studio.exe`**.
4. Open any of the 10 bundled `.whcpsim` WHCP & HPU sample schematics via **Help → Open Schematic Samples** (or start from scratch using the [**Online Tutorial**](https://whcpsim.com/docs/tutorial.html)).
5. Press **`Space`** to start/pause live simulation, press **`F1`** anytime for bundled context-sensitive offline HTML Help (`help/`), or download the printable [**User Guide (PDF)**](https://github.com/whcpsim/whcpsim-studio/releases/download/v1.2.0/WHCPSim-Studio-v1.2.0-User-Guide.pdf).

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
| `B` / `L` / `P` / `S` | Toggle BOM / PLC Ladder Window / Floating LCP / Sheet Composer |
| `Ctrl + P` | Print / Export Multi-Page PDF (Sheet Composer) |
| `F` / `Z` / `1` / `+` / `-` | Fit View / Zoom Selection / Zoom 100% / Zoom In / Out |
| `F1` / `Esc` | Context-Sensitive Offline Help / Cancel or Clear Selection |

## Support & Feedback

- **Bug Reports & Feature Requests**: Open an issue in the [**Issues**](https://github.com/whcpsim/whcpsim-studio/issues) tab.
- **Documentation**: [whcpsim.com/docs](https://whcpsim.com/docs/)
- **Live Browser Demo**: [whcpsim.com/play](https://whcpsim.com/play/)
- **Contact**: `support@whcpsim.com`
- **Support Development**: [Buy Me a Coffee](https://www.paypal.com/ncp/payment/LEYDLHD5KQLNC)

> This repository hosts public Windows release distributions and user issue tracking for **WHCPSim Studio**.
