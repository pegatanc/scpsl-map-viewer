# SCP:SL Seed Map Viewer

Enter an SCP: Secret Laboratory map seed and see the Light Containment, Heavy Containment and Entrance Zone layout.

**Live:** https://pegatanc.github.io/scpsl-map-viewer/ — link a seed directly with `?seed=355007146`.

Get the seed in-game: open the console (`~`) and type `seed`.

Static site, no build step. Serve the folder with any HTTP server (`python -m http.server`) to run locally.

## Credits

Map generation and layout data come from [kldhsh123/scpsl-map-seed](https://github.com/kldhsh123/scpsl-map-seed) (Apache-2.0, license in `src/LICENSE`), vendored in `src/` and `data/`. `src/templates.js` was modified to load data with `fetch` in the browser instead of `node:fs`.

Room icons in `icons/` are the SCP-079 map sprites extracted from the game's `sharedassets2.assets` (SCP: Secret Laboratory by Northwood Studios, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)). `icons/prefab-icons.json` maps each room prefab to its icon, read from the icon references inside the room prefabs. `HCZ_Intersection` and `HCZ_Intersection_Ramp` reference an icon in another asset file, so they are mapped to `HCZ_ThreeWay` by hand. Icons are drawn top-down (+x right, +z up) and rotated clockwise by the room's Y rotation; with that rule every icon lines up with the room's doorways.

Layout data matches game version 14.2.9; other versions may differ. Fan tool, not affiliated with Northwood Studios.
