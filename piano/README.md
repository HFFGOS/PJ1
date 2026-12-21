# PATRICK Piano

A private build of [OpenPiano](https://github.com/qiao/openpiano) (MIT) for the Patrick site.

- Upstream base: `qiao/openpiano` commit `e868211`
- Branding: PTK monogram + PATRICK wordmark, in the original brass/wood gold
- First person camera: pulled back and widened to frame all 88 keys; its baked
  POV lightmaps were re-rendered with Blender 5.2.6 (Cycles / OptiX)
- Page navigation: cross-document View Transitions from the main Patrick page
- Links: piece links use `?piece=...` so they survive GitHub Pages sub-paths
- Unchanged: piano model, 550 lossless samples, 332 classical works, hands and
  fingering solver, 4K video export, AI / MCP tools

Attribution and licenses: see `LICENSE`, `NOTICE`, `licenses/`, `music/credits.txt`
and `stage/credits.txt`. The source code is MIT; the piano samples are CC BY 3.0
(Accurate-Salamander Grand Piano V6.3); the classical MIDI library is
CC BY-SA 3.0 DE (Bernd Krueger); the hand base mesh is CC0.

The modified OpenPiano source is kept with the build work; do not edit the
minified `assets/` files by hand. Rebuild with `vite build --base=/PJ1/piano/`.
