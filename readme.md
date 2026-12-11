# NEXUS // REFLEX — Esports Aim, Keybind & Controller Trainer

An interactive, zero-build browser-based reflex and input trainer built for PC and console gamers. Practice mouse flicks, tracking, genre-specific keyboard combos (FPS, MOBA, RTS), and Xbox/PlayStation controller inputs with real-time telemetry and multi-theme customization.

## Features

- **Aim Trainer (`Mouse + Gamepad`)**
  - **Game Modes**: Target Count (`15`, `25`, `40`), Timed Rush (`30s`), **Multi-3** (up to 3 simultaneous targets), and **Wave Rush** (5 timed 7-second waves).
  - **Target Sizes & Motion**: Small, Medium, and Large targets with **Static**, **Strafe**, or unpredictable **Random** directional changes.
  - **Custom Crosshairs**: Pro Cross (`+`), Precision Dot (`•`), Circle + Dot (`⊙`), and Tactical X (`✕`).
  - **Live Controller Tuning**: Real-time sliders for analog stick sensitivity and radial deadzone.
- **Keybind & Genre Presets**
  - Curated drills for **FPS** (*Movement & Strafe*, *Combat & Utility*, *Tactical Combos*), **MOBA** (*Core Abilities*, *Spells & Camera*, *Items & Self-Cast*), **RTS** (*Control Groups*, *Army & Micro*, *Macro & Hotkeys*), and **General: Mixed Pro**.
  - Live modifier indicator bar (`CTRL`, `SHIFT`, `ALT`) and browser shortcut interception.
- **Xbox & PlayStation Controller Drill**
  - Auto-detects connected gamepads via the HTML5 Gamepad API (`A/Cross`, `B/Circle`, `X/Square`, `Y/Triangle`, `LB/L1`, `RB/R1`, and `D-Pad`).
- **Telemetry & Performance Dashboard**
  - Tracks Average Reaction (`ms`), Fastest Split (`ms`), Accuracy (`%`), Consistency (`±ms` Std Dev), and Actions Per Minute (`APM`).
  - Interactive Chart.js split curves, historical progression bars, bottleneck diagnostics, and **CSV / JSON** export.
- **6 Built-In Visual Themes**
  - Switch between **Cyber**, **Classic 2003 Steam**, **GTA 6 / Vice City**, **NES (1985)**, **SNES**, and **Google**.

## Quick Start

1. **Run Locally**:
   Open `nexus_reflex_trainer.html` (or rename it to `index.html`) directly in any modern browser (Chrome, Edge, Firefox, Brave), or serve it locally:
   ```bash
   npx serve .
   ```
2. **Deploy to GitHub Pages**:
   1. Rename `nexus_reflex_trainer.html` to `index.html` in the root of your repository.
   2. Push your files to GitHub.
   3. Go to **Settings → Pages**, set the source branch to `main` (`/root`), and save.

## Project Structure

```text
├── index.html          # Main application (rename nexus_reflex_trainer.html to index.html for GitHub Pages)
├── README.md           # Project documentation
├── LICENSE             # MIT License
├── package.json        # Optional local dev server script metadata
└── .gitignore          # Standard OS, editor, and dependency ignores
```

## License

Distributed under the MIT License. See `LICENSE` for more information.