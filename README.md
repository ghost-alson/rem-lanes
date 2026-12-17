# REM LANES

Real-time 3D bowling in the browser, built by rem for Alson.

- Real-time 3D lane, pins and ball (Three.js + cannon-es)
- Slip-friction ball-motion model: coverstock, RG, differential, rev rate,
  axis rotation and the oil pattern decide skid, hook and roll
- Release panel with 10 spin-angle presets and a rev-rate meter
- Pinsetter sweep/table animation, full 10-frame scoring
- Synthesized sound, no audio files

Play it on GitHub Pages. Drag to position, flick up to throw.

Libraries (three, cannon-es) are vendored under `node_modules/` so the game
runs exactly as verified, with no CDN dependency.
