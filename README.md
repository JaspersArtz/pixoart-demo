# Pixoart Studio, Live Preview Demo

**Live Demo:** https://jaspersartz.github.io/pixoart-demo/
**Get Pixoart Studio Pro:** https://jaspersart.itch.io/pixoart-studio-pro

100% client-side interactive **Preview & Trial Demo** for indie 2D game developers (zero server uploads, runs locally in Web Workers).

> **Preview-Only Demo:** Try every conversion, AI De-Mixel, animation, sprite sheet, and 1:1 pixel retouch tool directly in your browser. All file downloads, clipboard copies, and engine export code are exclusively included in **Pixoart Pro** (not bundled in this preview build).

## Try Live in the Preview Demo
- **Auto-Grid De-Mixel (AI / Blurry Sprite Rescue):** Automatically detects native pixel grids & sub-pixel phase offsets, strips fake-transparent checkerboards, and previews crisp 1:1 sprites.
- **1:1 Pixel Retouch Editor & Live Palette Swap Preview:** Post-conversion pixel retouching directly on the native grid (Pencil, Eraser, Eyedropper, Bucket Fill, Global Color Replace, Horizontal Mirror, 150-step Undo/Redo, plus non-destructive live color-swap preview).
- **MP4 / WebM Video → Pixel Animation Preview:** Browser-native frame extraction with start/end trim, FPS sampling, OKLab Chroma Key, and live shared-palette animation playback (up to 16 frames in Demo).
- **Game-Ready Conversion & Atlas Preview:** 1:1 native texel output, OKLab perceptual quantization, Bayer 2×2/4×4/8×8 & Floyd-Steinberg/Atkinson dithering, orphan/jaggies cleanup, 1px outline, 13 built-in retro palettes, custom `.gpl/.hex/.pal` upload, and live MaxRects / Grid / Rows atlas preview.

## Pixoart Pro (One-Time Purchase — No Subscription)
- Unlimited **1:1 PNG / WebP / Animated GIF / Sprite Sheet** downloads & clipboard copy
- 1-click **Unity (`.png.meta`)**, **Godot 4 (`.png.import` + `SpriteFrames .tres`)**, **Aseprite (`.json` + Lua + `.gpl`)**, **Phaser / TexturePacker**, and **Tiled / LDtk (`.tsx`)** ZIP packages
- **Palette-Swap Variants & GPU Shader Pack:** Save named skin/biome variants, batch export Variants + LUT ZIP, and export ready-to-drop **Godot 4 (`.gdshader`)** & **Unity (`PaletteSwap.shader`)** runtime LUT shaders
- Unlimited-frame Video → Pixel Animation & single-ZIP PNG Frames export
- Full palette exports (`.GPL`, `.ASE`, `.ACO`, Unity C#, Godot GDScript, HEX) & TexturePacker metadata
- 100% Offline Desktop App + `pixoart` CLI (`build --watch` incremental asset pipeline & `--remap`)
