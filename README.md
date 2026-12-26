# Portfolio

Personal engineering portfolio — built with plain HTML/CSS, no framework or build step.

Live site: [asbatty.github.io/project-portfolio](https://asbatty.github.io/project-portfolio/)

## Projects

Hardware and engineering:
- **Mohr's Circle Teaching Tool** — strain gauges, ESP32 and a MATLAB app that redraws Mohr's circle live (capstone, ASEE paper)
- **BLE Macro Keyboard** — Bluetooth macro keyboard with an OLED screen and 3D printed enclosure, v1–v3
- **CCTV Camcorder** — CCTV camera turned into a battery-powered handheld camcorder
- **Remote Beach Closure Sign** — Arduino with a cellular shield that updates from SMS (team project)
- **LED Matrix** — 64×32 RGB panel on an ESP32 in a 3D printed frame (in progress)

Software and systems:
- **Home Server** — Home Assistant on a Mac mini with Thread/Matter devices
- **Fire TV HUD** — custom Kotlin launcher for Fire TV
- **WorksOut** — offline-first lifting tracker (React, TypeScript)

## Structure

```
project-portfolio/
├── index.html                  ← landing page
├── assets/
│   └── css/style.css           ← all styles
└── projects/
    ├── mohrs-circle/index.html
    ├── macro-pad/index.html
    └── cctv-camcorder/index.html
```

See [CLAUDE.md](CLAUDE.md) for full structure, CSS reference, and how to add a new project.

## Running Locally

No build step needed. Open `index.html` directly in a browser, or use any static file server:

```
npx serve .
# or
python -m http.server
```

## Deploying to GitHub Pages

1. Push to GitHub:
   ```
   git remote add origin https://github.com/asbatty/project-portfolio.git
   git push -u origin main
   ```

2. Go to repo **Settings → Pages → Source → Deploy from branch → `main` / `/ (root)`**.

3. Site goes live at `https://asbatty.github.io/project-portfolio/` in ~2 minutes.
