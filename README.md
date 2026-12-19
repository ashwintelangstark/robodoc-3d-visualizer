# RoboDoc MAYA+ — Interactive 3D Visualizer

Interactive Three.js 3D viewer for the **RoboDoc MAYA+** healthcare kiosk robot, reconstructed pin-to-pin from front, back, left, and right reference views.

## Features

- **Pin-to-Pin 3D Reconstruction:** Pan-tilt optical camera head with multi-element glass lens and IR sensors, 16.1° sloped front torso with interactive 4-tile touchscreen UI (`Emergency`, `Pharmacy`, `First Aid`, `Mental Health`), speaker & sensor array, bolted side service hatches with finger-pull latches, lockable rear battery door, recessed rear I/O bay (illuminated rocker switch, DC jack, dual USB 3.0, RJ45 Ethernet, HDMI), front & rear louvered exhaust grilles, 8-bolt machined aluminum drive wheels with treaded tires, and twin rear swivel casters.
- **Preset Camera Views:** `3/4 Hero`, `Front`, `Back`, `Left Side`, `Right Side`, and `Top` (also accessible via keys `1`–`6` or URL query parameters `?view=hero|front|back|left|right|top`).
- **Interactive Controls:** Orbit/pan/zoom, auto-rotate (`Space`), interactive head pan slider, side panel finish switcher (`Ref Dual`, `Both Dark`, `Both White`), and one-click `.GLB` export.

## Deploy on Vercel

1. Go to [vercel.com/new](https://vercel.com/new) and import `ashwintelangstark/robodoc-3d-visualizer`.
2. Leave **Framework Preset** as `Other` and **Build Command** empty (static site).
3. Click **Deploy**.

## Local Preview

```bash
python3 -m http.server 8765
```

Then open `http://localhost:8765/`.
