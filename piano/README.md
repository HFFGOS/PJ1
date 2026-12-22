# PATRICK Piano

A private build of [OpenPiano](https://github.com/qiao/openpiano) (MIT) for the Patrick site.

- Upstream base: `qiao/openpiano` commit `e868211`
- Branding: PTK monogram + PATRICK wordmark, in the original brass/wood gold
- First person camera: moved closer and framed so all 88 keys still fit while the
  forearms stay out of the bottom of the view; its baked POV lightmaps were
  re-rendered with Blender 5.2.6 (Cycles / OptiX)
- Library: 332 classical works plus 3 user-provided Genshin pieces (Radiant Dreams,
  Dance of Sabzeruz, Song to the Mirrored Moon). Music © HOYO-MiX / miHoYo; the
  MIDI files are user-provided.
- Page navigation: cross-document View Transitions from the main Patrick page
- Links: piece links use `?piece=...` so they survive GitHub Pages sub-paths
- Header: About and GitHub buttons removed; Open MIDI and back remain
- Unchanged: piano model, 550 lossless samples, hands and fingering solver, 4K video
  export, AI / MCP tools

Attribution and licenses: see `LICENSE`, `NOTICE`, `licenses/`, `music/credits.txt`
and `stage/credits.txt`. The source code is MIT; the piano samples are CC BY 3.0
(Accurate-Salamander Grand Piano V6.3); the 332 classical MIDI files are
CC BY-SA 3.0 DE (Bernd Krueger); the hand base mesh is CC0.

The modified OpenPiano source is kept with the build work; do not edit the
minified `assets/` files by hand. Rebuild with `vite build --base=/PJ1/piano/`.
