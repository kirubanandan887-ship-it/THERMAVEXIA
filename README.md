# THERMAVEXIA — Thermal Intelligence Platform

A static dashboard for the THERMAVEXIA ESP32 passive-cooling experiment.

## Files
- `index.html` — dashboard layout
- `style.css` — responsive dark UI
- `app.js` — Web Serial JSON reader, chart, CSV logger, alarm threshold and offline simulation
- `firmware/THERMAVEXIA.ino` — ESP32 firmware

## Deploy to Vercel
1. Upload this folder to a GitHub repository.
2. In Vercel choose **Add New → Project**, import that repository.
3. Framework Preset: **Other**. Build Command: leave empty. Output Directory: `.` (or leave default for static site).
4. Click Deploy.

## ESP32 serial format
The firmware must print one JSON object per line, for example:
`{"t1":65.20,"t2":38.40,"delta":26.80}`

## Important
Web Serial works in supported desktop browsers such as Chrome/Edge on a secure origin (HTTPS or localhost). The serial connection is made from the browser to the USB-connected ESP32. Vercel hosts the dashboard; it does not itself read the ESP32 USB port. Simulation data is synthetic and visibly marked.
