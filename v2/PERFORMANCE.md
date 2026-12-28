# The Falling of Babel: shader-compile and performance note

All numbers below were measured on 2026-12-28 in a cloud container with **no GPU**. The browser was headless Chromium 158 drawing WebGL2 through **SwiftShader**, a software renderer running on 4 CPU cores (`ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero)))`). Nothing here was run on a real phone or laptop GPU.

## Shader compile and link

| Check | Result |
|---|---|
| Programs compiled and linked | 16 of 16 (blocks, depth, bells, bell depth, birds, sky, sea + fog, particles, block physics transform feedback, particle transform feedback, god-ray mask, god-ray blur, composite, bloom down, bloom up, final) |
| Compile or link errors | 0 |
| Compile + link time, first load | 68–133 ms |
| Compile + link time, later loads (browser shader cache warm) | 11–17 ms |
| `gl.getError()` after a full collapse and a rebuild | 0 (`NO_ERROR`) |
| Console errors and page errors | 0 on desktop 1280×720 and phone 390×844 (3× density, touch) |
| Extensions used | `EXT_color_buffer_float` for HDR targets (an 8-bit fallback path is built in if it is missing). Transform feedback, instancing, depth textures and shadow samplers are core WebGL2. |

The only console output of any kind comes from the test harness itself: reading the block buffer back with `getBufferSubData` to count fallen blocks makes the driver print a "GPU stall due to ReadPixels" performance warning. The page never does that on its own.

## Block budget (adaptive instance count)

| Quality | Blocks | Default for |
|---|---|---|
| low | 18,480 | fallback when the scale floor is still too slow |
| medium | 22,403 | phones |
| high | 28,280 | desktops and laptops |
| ultra | 39,506 | `?q=3` |

Each block is one instance of a 14-vertex triangle-strip cube with face normals rebuilt in the fragment shader. Blocks are drawn three times a frame (sun shadow, sea reflection, main view); the shadow map is only redrawn when something moves.

## Frame rate

| Setup (software renderer) | Measured | How |
|---|---|---|
| Desktop 1280×720, high, render scale locked at 100% | 0.55 fps | 27 frames in 40.0 s of wall-clock time |
| Desktop 1280×720, high, adaptive | 1.08 fps, scale fell to 71% | 51 frames in 40.0 s |
| Phone 390×844 at 3×, medium, adaptive | 1.05 fps, scale fell to the 42% floor | 47 frames in 40.0 s |
| Offline video capture, 1280×720, high | 1.7–2.6 s per frame | 1,350 frames in 57 min |

The software renderer is vertex-bound: halving the resolution barely changes its speed. These figures say nothing about real GPUs, where instanced drawing of 28,000 boxes is light work.

**Untested:** the ≥30–60 fps target on real phone and laptop GPUs. It has not been measured on any GPU hardware. The adaptive system is in place to protect it: it lowers render resolution in steps when the frame rate falls under 50 fps, raises it again above 58.5 fps, and if the frame rate is still under 26 fps at the 42% floor before the first collapse, it regenerates the tower at the next lower block budget.

## Collapse verification

Captured run (the 45-second video, high quality, 28,280 blocks):

- Shear held on tier 7 at 5.5 s; the tier sheared at 7.0 s after a 1.45 s charge.
- The upper tower hinged and leaned for about 7 s, broke free, split in two from bending, and fell; up to 4 rigid bodies were in the air at once.
- 264 of 391 clusters shattered; 17,684 of 28,280 blocks fell, 17,689 ended below sea level; 20 of 24 tiers were hit; 15 of 17 bells tore loose.
- Bullet-time eased in from 16.5 s, held 0.0200× (1/50) until 29.0 s of video, then eased out, while the camera flew past a swinging bell, under its arch, up the hollow core and out through the arches.
- 4,259 sound events were logged and rendered offline into the soundtrack (peak normalized to −0.2 dBFS).

Rebuild test: after a full collapse settled (27 s of simulation), one tap rebuilt the tower in 12.5 s; all 28,280 blocks returned to their exact rest positions (largest error 0.0 m).

Real-input test: a real mouse hold (desktop) and a real touch hold (phone emulation) on tier 8 each sheared tier 8, and a second hold dropped time to 0.0201× within about 30 s of wall-clock time at the software renderer's frame rate.
