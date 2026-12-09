# Image → Particle Point Cloud 2.0 (Plaster Sphere Studio)

[中文](README.md) | **English**

Turn any image's color palette into an **interactive 3D cluster of matte plaster spheres**. Pure front-end, single self-contained HTML file, zero installation, ready to share — just download `index.html` and double-click to open in your browser. All image processing stays 100% local on your machine.

> **A note from the author**: I don't know how to program. Every line of code, every feature — and this document — was written by AI. Please forgive any amateurish mistakes — and feel free to open an issue if you spot anything wrong.

---

## What It Is

This is version 2.0 of [particle-pointcloud](https://github.com/AfeiIsFine/particle-pointcloud), built with three.js.

Instead of sampling every pixel of an image directly, 2.0 lets you **drag a sampling line across any image** to extract a smooth 512-step palette and map it onto up to 3,600 **matte plaster spheres**. Each sphere uses procedurally generated micro-grain bump and high-roughness maps (non-emissive), lit by a procedural studio softbox environment with real-time 3D spatial-hash collision avoidance so spheres stay cleanly separated.

---

## Quick Start (Single-File & Offline-Ready)

1. Download [`index.html`](index.html) from this repository (bundles three.js, OrbitControls, and a built-in default sample image).
2. **Double-click `index.html`** to open it in a modern browser (Chrome / Edge / Safari) — no build tools, local server, or internet connection required.
3. A sample image loads automatically on launch; drag and drop any JPG / PNG / WebP image onto the window to replace it.

### Controls

- **Preview Canvas**: Click and drag anywhere to draw a color sampling line (plus presets for Horizontal / Vertical / Diagonal and Swap Ends).
- **3D Viewport**: Left-drag to orbit · Scroll to zoom · Middle/Right-drag to pan.
- **Shortcut**: Press `Space` to pause or resume motion.
- **Per-Slider Reset**: Click the small `↺` beside any slider to restore the default for the active motion mode.
- **Hide UI**: Click the collapse button on either panel header to hide both panels for clean viewing or screen recording.
- **Bilingual UI**: Toggle `中 / EN` at the top-left of the left panel.

---

## Features

### 1. Line Color Sampling & Palette Grading
- **Freeform Sampling Line**: Extract a 512-step color gradient along any line across the source image.
- **12 Editable Swatches**: Click any of the 12 swatches along the strip to fine-tune local colors; hover and click `×` to reset individual swatches, or reset the full strip at once.
- **Global Color Grading**: Adjust Hue Shift (−180° to +180°), Saturation, and Lightness across all spheres' diffuse albedo.

### 2. Four 3D Motion Patterns (Independent Parameter Presets)
| Pattern | Behavior |
|---|---|
| **Flock** (default) | Murmuration-style flocking in open space; brightest spheres lead when *Bright First* is active |
| **3D Orbit** | Interwoven 3D orbital sphere with varied inclinations and speeds; brightest spheres move to the front layer |
| **Torus Knot** | Multi-strand flow along a breathing 3D (2,3) trefoil torus knot |
| **Möbius** | Continuous single-sided flow along a twisted 3D Möbius strip |

- **Color Order**: Switch between *Random* and *Bright First* (sorted by perceptual luminance).
- **Anti-Overlap Spacing**: Built-in zero-allocation 3D spatial-hash repulsion keeps spheres cleanly separated without intersecting.
- **Particle Controls**: Count (100–3,600), Size, Spacing, Size Variation, Path Variation, and Speed Variation.

### 3. Studio Lighting & Soft Floor Reflection
- **Matte Plaster Material**: Procedural PMREM studio softboxes + key/fill/rim lights + 512×512 procedural plaster micro-grain bump and roughness textures, rendered with ACES Filmic tone mapping.
- **Environment Controls**: Custom background color and adjustable light intensity.
- **Optional Floor Reflection**: Planar mirror pass via `WebGLRenderTarget` with 9-tap soft blur, radial fade, Fresnel attenuation, and soft contact shadows.

### 4. Offline High-Resolution Export
- **Still Frame**: Export PNG or JPEG at `1920×1080`, `2560×1440`, `3840×2160` (4K), or current window size (direct download supported).
- **Image Sequence**: Frame-accurate offline rendering (24 / 30 / 60 fps, 1–120 s) saved as `frame_00001+` into a chosen local folder for video compositing.

---

## Browser Requirements

- Any modern browser with **WebGL2** (latest Chrome / Edge / Safari).
- Still frame export works via direct download in all modern desktop browsers. **Image sequence export** uses the File System Access API (`showDirectoryPicker`), which requires desktop Chrome or Edge.

---

## License

Licensed under the [MIT License](LICENSE) — free to use, modify, and distribute with attribution.

The single-file `index.html` bundles `three.js` (r160) and `OrbitControls` by the Three.js Authors, also licensed under the MIT License.
