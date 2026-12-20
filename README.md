# Fog Vision

A single-file, client-side WebGL camera and photo image-enhancement demo with **3-level real-time Auto Fog detection**, responsive portrait/landscape phone UI, and zero uploads.

**Live demo:** https://fog-vision-kappa.vercel.app  
**Repository:** https://github.com/shubhamsoni24/fog-vision

> **Safety notice:** This is an experimental visual-effects demo, not an automotive safety or AI detection system. It cannot see through opaque fog, identify vehicles/lanes, or replace safe driving practices. **Never hold, operate, or watch the screen while driving.** Use only while parked, or have a passenger operate it.

---

## Features

### 3-Level Real-Time Auto Fog Engine
A lightweight offscreen `48×27` frame analyzer measures **fog density** (dark-channel floor + contrast spread + saturation), **headlight glare**, **darkness**, **flat-region noise**, and **scene airlight color** every ~260 ms, then smoothly adapts the GPU shader uniforms:

| Preset | Behavior |
| --- | --- |
| **Auto · Light** | Gentle mist reduction, natural color, minimal sharpening/denoise |
| **Auto · Med** | Balanced haze removal, glare flattening, shadow lift, taillight vibrance |
| **Auto · Heavy** | Stronger dense-fog floor cut, local contrast boost, glare guard, temporal/spatial denoise, subtle edge emphasis |

Manual presets (**Edge**, **Night**, **Cartoon**, **Off**) and full slider overrides are also available.

### Real-World Fog Image Pipeline (WebGL, 3-Pass)
1. **Motion-adaptive temporal denoise** (ping-pong FBO on live camera; fades blending on moving objects to reduce ghosting).
2. **Quarter-resolution separable Gaussian blur** (smooth local fog/headlight-glare illumination map).
3. **Main enhancement pass:**
   - Edge-preserving bilateral 3×3 spatial denoise
   - Scene-adaptive dark-channel haze veil removal (measured airlight tint prevents pink/magenta clipping)
   - Adaptive **fog floor cut** (black-point stretch restores dynamic range eaten by gray haze)
   - Local illumination flattening + **headlight glare guard** (soft-knee highlight compression)
   - Mid-radius local detail **clarity** & contrast gain
   - Luminance-preserving **exposure** shoulder + NaN-safe **gamma** shadow lift (`< 1` brightens darks)
   - **Taillight / color vibrance** (protects red/amber brake lights & yellow road paint)
   - Optional monochrome, cartoon posterization, and Sobel **edge highlight** (visual filter only, not AI lane detection)
   - Pixel-exact GPU **split-screen Compare** (mapped accurately in both **Fit** and **Fill** modes)

### Phone & Desktop UX
- **Landing page:** Interactive synthetic before/after preview, 3-level Auto starting picker, **Start camera**, **Open photo**, **Try demo scene**, and safety card.
- **Portrait phone:** Top status/FPS/utility bar, thumb-reachable bottom dock, and a **bottom-sheet Tune drawer** that keeps the upper preview visible while adjusting sliders.
- **Landscape phone & desktop:** Notch-safe spacing, single-row bottom preset dock, right-side floating **Tune** panel leaving the left preview clear for **Compare**.
- **Device extras:** **Screen Wake Lock**, hardware **Sensor EV** (exposure compensation) & **Zoom** sliders on supported devices (e.g. Android Chrome), **Save PNG** snapshot export, **Flip** camera, **Fit / Fill**, `640p`–`1080p` processing cap, `webglcontextlost`/`restored` handling, and keyboard shortcuts (`1`–`7` presets, `Space` compare, `T` tune, `F` fullscreen, `Esc` close).

---

## Run locally

```bash
python -m http.server 8000
```

Open `http://localhost:8000` (HTTPS or `localhost` is required by browsers for live camera access).
