# SCP:SL Seed Map Viewer

Enter an SCP: Secret Laboratory map seed and see the Light Containment, Heavy Containment and Entrance Zone layout.

**Live:** https://pegatanc.github.io/scpsl-map-viewer/ — link a seed directly with `?seed=355007146`.

Get the seed in-game: open the console (`~`) and type `seed`.

Static site, no build step. Serve the folder with any HTTP server (`python -m http.server`) to run locally.

## Credits

Map generation and layout data come from [kldhsh123/scpsl-map-seed](https://github.com/kldhsh123/scpsl-map-seed) (Apache-2.0, license in `src/LICENSE`), vendored in `src/` and `data/`. `src/templates.js` was modified to load data with `fetch` in the browser instead of `node:fs`.

Layout data matches game version 14.2.9; other versions may differ. Fan tool, not affiliated with Northwood Studios.
