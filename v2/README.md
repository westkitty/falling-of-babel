# The Falling of Babel

A real-time megastructure collapse in one self-contained HTML file. Raw WebGL2 and WebAudio, no libraries, no CDNs, no UI beyond a fading serif hint and a small fullscreen toggle.

A kilometre-tall spiral tower of brutalist slabs and pointed gothic arches rises from a misty golden-hour sea, ringed by three satellite towers and six hanging bridges. Press and hold the tower to load a seismic fault into one tier; it cracks, shears, and the floors above lean, buckle and fall into the sea. Hold anywhere during the fall to drop to 1/50 speed and fly through the wreckage. Tap after the dust settles and the tower rebuilds itself from the sea.

Stinky Weasel Productions.

## Controls

| Input | Action |
|---|---|
| Press and hold on the intact tower | Charge a tension point (about 1.5 s) that shears that tier |
| Hold anywhere during the collapse (or Space) | Bullet-time at 1/50 speed |
| Drag / one-finger drag | Orbit and rise or descend along the tower |
| Wheel / pinch, ↑ ↓ | Fly in and out, through the arches and the hollow core |
| ← → | Orbit; Shift + ↑ ↓ or PageUp / PageDown changes height |
| Tap after it settles | Rebuild (it also rebuilds by itself after 45 s) |

## What is in the file

- **Structure:** 24 tapering tiers, each with an outer and inner arcade of pointed arches built voussoir by voussoir, concrete floor slabs, crenellations, a spiral ramp with corbels, flying buttresses on pinnacles, a lantern and gilded needle spire, 17 swinging bells, three satellite towers and six catenary bridges. Block count adapts: 18,480 (low), 22,403 (medium, the phone default), 28,280 (high, the desktop default) or 39,506 (ultra, `?q=3`).
- **Physics:** each block's state lives on the GPU and is integrated every substep by transform feedback (position, orientation, velocity, spin, sea drag, sinking, stump collisions). A CPU support graph of 391 clusters (tier × 12 sectors, satellites, bridges) decides what is still standing: losing sectors overloads the neighbours, which crush progressively; the upper tower becomes a hinged rigid body that leans about its last support edge, breaks free, splits from bending, sheds masonry in the air, smashes the stump, satellites and bridges, and shatters tier by tier into the sea.
- **Rendering:** sun shadow map, planar sea reflection, HDR scene with procedural sky, full-screen analytic sea with Gerstner-style swell, radial splash rings, foam, underwater absorption and height mist, half-resolution lit dust (shadowed by the tower, forward scattering toward the sun), debris streaks, god rays, bloom, lens dirt, chromatic fringe, grain and filmic tone mapping. 16 shader programs.
- **Sound (all synthesized):** wind and arch whistling by altitude and closeness to the stone, stone groaning and creaks under load, masonry crushes delayed by distance at the speed of sound, cable whiplashes when bridges snap, water-impact roars, and inharmonic bell tolls with live Doppler shift. Bullet-time lowers pitch, stretches envelopes and opens a long reverb.
- **Adaptive quality:** render scale drops toward 42% and recovers when the frame rate allows; if the scale floor is still too slow before anything has happened, the tower is regenerated with fewer blocks.

## Run it

Open `index.html` in a browser with WebGL2. URL options: `?q=0..3` forces quality, `?noadapt` freezes the render scale.

## Notes

See `PERFORMANCE.md` for shader-compile and performance measurements, including which numbers come from a software renderer and which are untested on real phone and laptop GPUs.
