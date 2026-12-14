# Jelly Cube

An interactive, tactile 3D translucent jelly-candy Rubik's cube digital fidget toy built with a single WebGL2 raymarched fragment shader and synthesized Web Audio ASMR sound effects.

**Live demo:** https://lucyellu.github.io/jelly-cube/

## Features

- **Raymarched Subsurface Scattering (WebGL2):** 3×3×3 rounded jelly cubies with persistent per-cubie colour tracking and 90°-rotation-invariant surface/marbling textures (zero external libraries or 3D meshes).
- **Interactive Controls:**
  - **Drag** to orbit freely in 3D; **scroll** from extreme macro close-up (`1.8`) to far zoom-out (`48`).
  - **Twist Slices** collapsible panel — dockable as a **Side panel** or **Top shelf** (camera smoothly slides and frames around it). Double-press a slice button for a smooth 180° double-spin.
  - **Right-click** any slice button (or the cube itself) to smoothly snap into a flat **orthographic** view of that face.
  - **Colour picker:** Original palette, Mint, Mango, Grape, Pink, Hue slider, and custom colour well.
  - **10 Synthesized Web Audio ASMR Sound Packs:** Thocky Key, Typewriter, Golf, Bubble Wrap, Kalimba, Bamboo, Raindrop, Jelly, Speedcube, and Glass (plus Mute).
  - **Light / Dark theme** and **Hide UI (`H`)** zen mode.

## Running locally

Serve the directory over HTTP (any static server works):

```sh
python -m http.server 8765
# open http://localhost:8765/
```

## Credits

Raymarched subsurface-scattering Rubik's cube shader inspired by [Matthias Hurrle (`@atzedent`)](https://codepen.io/atzedent/pen/jEWmNOd).
