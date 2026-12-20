# Fog Vision

A single-file, client-side WebGL camera and photo image-enhancement demo. Everything runs locally inside the browser — no build step, package manager, backend server, or frame uploads are required.

> **Safety notice:** This is an experimental visual-effects demo, not an automotive safety system. It cannot see through dense fog, recover objects the camera cannot capture, or replace safe driving practices. **Never hold, operate, or watch the screen while driving.** Use only while parked, or have a passenger operate it.

---

## Project structure

```text
fog-vision/
├── index.html   # Complete self-contained app (HTML, CSS, JS, WebGL shaders)
└── README.md
```

Rename `index.html` only if you want a different filename; keeping `index.html` makes Netlify and GitHub Pages work out of the box.

---

## What's fixed and improved

Compared to the earlier `fog-vision-clone.html` prototype:

- **Full-bleed landing & live UI:** Clean dark amber welcome screen with safety notice, transitioning into a full-screen live viewer with floating preset toolbar and translucent **Tune** drawer.
- **True GPU split-screen compare:** Renders the untouched original frame on the left and the enhanced output on the right of a draggable vertical divider (supports mouse, touch, keyboard arrows, double-click to center, and exact coordinate mapping in both **Fit** and **Fill** modes).
- **Real motion-adaptive temporal denoise:** Two-frame WebGL ping-pong framebuffer blend reduces static sensor noise on live camera video while fading out blending on moving objects to reduce ghosting.
- **Multi-pass local illumination flattening & dehazing:** A quarter-resolution separable Gaussian blur builds a smooth local fog/glare map so bright headlight scatter is flattened, dark-channel-inspired haze removal cleans up milky veil, and luminance-preserving exposure roll-off avoids pink/magenta clipping.
- **Edge-preserving spatial denoise & Sobel edge highlight:** Bilateral-style 3×3 denoise keeps sharp edges intact while reducing grain; Sobel gradient magnitude powers both **Lane / edge highlight** (visual filter only, not AI lane detection) and **Cartoon** outlines.
- **Fixed photo & demo mode redraw:** Adjusting any slider, preset, toggle, resolution, or split divider immediately re-renders still photos and the built-in offline **synthetic foggy demo scene**.
- **Fixed per-frame resize thrashing:** Target canvas and framebuffer dimensions are computed with aspect ratio preserved, so buffers only reallocate when resolution actually changes.
- **Corrected gamma & exposure math:** `Exposure 1.00` is neutral; `Gamma < 1.0` now properly lifts dark shadows (as the presets expect) instead of crushing them.
- **Proper GLSL & lifecycle cleanup:** Renamed `sample()` to `texSample()`, revoked `URL.createObjectURL()` handles, reset file input so the same photo can be re-selected, fully cleaned up on **Stop**, handled `webglcontextlost`/`webglcontextrestored`, paused rendering when the tab is hidden, and synced `fullscreenchange`.
- **Extra controls:** **Save PNG** snapshot export, **Flip** camera (rear/front), **Fit / Fill** toggle, max processing resolution picker (`640p`–`1080p`), Cartoon mode toggle switch, **Balanced fog** quick profile, double-click slider label to reset, and desktop keyboard shortcuts (`1`–`6` presets, `Space` compare, `T` tune, `F` fullscreen, `Esc` close drawer).

---

## Requirements

- Modern browser with WebGL support (Chrome, Edge, Safari, Firefox)
- **HTTPS** (or `http://localhost`) for live camera access via `getUserMedia()`
- Opening `index.html` directly via `file://` works for **Photo** and **Demo scene** testing, though browsers may block live camera access without HTTPS or localhost.

---

## Run locally

From inside `fog-vision/`:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

---

## Deploy to Netlify

1. Go to [Netlify](https://www.netlify.com/) and sign in.
2. Drag and drop the `fog-vision/` folder into the manual deploy area (or connect a Git repo with no build command and publish directory `.`).
3. Open the generated `https://` URL on your phone or desktop.

---

## Presets

| Preset | Notes |
| --- | --- |
| **Light fog** | Mild haze removal, shadow lift, light temporal/spatial denoise |
| **Dense fog** | Strong haze removal, local brightness flattening, high contrast gain |
| **Lane assist** | Adds Sobel edge highlight overlay (visual filter only — **not** AI lane detection) |
| **Night boost** | Higher exposure with soft glare shoulder, low gamma shadow lift, strong denoise |
| **Cartoon** | Hue-preserving posterization + dark Sobel ink outlines |
| **Off** | Neutral pass-through (`Exposure 1.00`, `Gamma 1.00`, all effects `0`) |

---

## Limitations

- Does **not** use AI/ML, object detection, or real lane-keeping/lane-detection.
- Cannot see through opaque fog or recover information the camera sensor did not capture.
- Processing stays local in WebGL; no camera frames are uploaded by this code.
- No formal open-source license is bundled yet — add a `LICENSE` file (e.g. MIT) before redistributing.
