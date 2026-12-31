# Algo-viz Hero Film

A 30-second, 1080p60, sound-on hero film for **algo-viz**, built as a code-first
Bloodshot film (`hero_algo_viz`). The entire picture and soundtrack are computed
from Blood code: deterministic frames, real algorithm states, synthesized audio,
no screen recording and no stock assets.

## What it is

- `0.0–10.0 s` — light-theme app UI tour: drawer, code panel, and live
  visualizations for Bubble Sort, Binary Search, Quick Sort, BFS and Dijkstra.
- `10.0–13.0 s` — Dijkstra page: code types line by line while the explanation
  card slides out beside the app; cursor moves to Play.
- `13.0 s` — Play click (declared cut): the 2D app pushes in 5% on the maze
  (13.0–13.4 s), then a match cut at 13.4 s lands on the 3D maze in exact
  registration while the camera dives from top-down to a 3/4 studio view.
- `15.0–25.5 s` — real Dijkstra frames run in path-traced 3D: frontier ochre,
  settled pink, current brick pulse, path deep red reveals S→T.
- `25.5–28.0 s` — camera lifts out of the maze; cream wash 27.6–28.0 s.
- `28.0–30.0 s` — end card: `algo-viz` wordmark, subtitle, five palette chips,
  settling dust.
- Sound: synthesized score and foley on one 120 BPM BeatGrid, mastered once to
  −16.5 LUFS / −1.6 dBTP.

## Source layout

Film source of truth lives in this folder (`film/hero_algo_viz/`), mirrored into
a Bloodshot `dev` checkout to build and render:

```
film/package.blood   isolates film sources from the algo-viz package test scope
film/hero_algo_viz/
  main.blood         entry, FilmRig, Scene builder, 2D/3D branch, CLI
  palette.blood      app light palette, sRGB→linear
  model.blood        five algorithm models, captions, Blood code snippets
  timeline.blood     120 BPM grid, cue/click times, Dijkstra step clock + cell events
  ui2d.blood         tokenizer, 2D app UI, tour, explanation card, dust, end card
  maze3d.blood       3D maze geometry, label decals, cameras, lights, state shading
  sound.blood        synthesized score + foley, master, WAV writer
  model_tests.blood  pure tests (models, timeline, palette, tokenizer, layout)
```

Working copy used for builds/renders:
`/Users/u/www/blood/bloodshot/src/examples/studies/hero_algo_viz/`

## Setup

macOS arm64 (Apple Silicon), Xcode Command Line Tools:

```sh
git clone --branch dev https://github.com/anomalyco/bloodshot /Users/u/www/blood/bloodshot
cd /Users/u/www/blood/bloodshot
./scripts/bloodshot setup
```

`setup` installs Bloodshot's pinned Blood 0.0.23 toolchain and packages; it does
not touch the algo-viz app or its Blood 0.0.28 toolchain.

Sync the film sources from this repo into the checkout:

```sh
cp film/hero_algo_viz/*.blood /Users/u/www/blood/bloodshot/src/examples/studies/hero_algo_viz/
```

## Build, test, verify

Run from the Bloodshot checkout:

```sh
./scripts/bloodshot build hero_algo_viz
./scripts/bloodshot test --only src/examples/studies/hero_algo_viz/model_tests.blood
./scripts/bloodshot verify hero_algo_viz      # expect CLEAN, 1800 frames
./target/hero_algo_viz --lint --json          # expect clean, 0 findings
```

## Stills and render

```sh
# key stills (lookdev can drop samples with BLOODSHOT_SPP=8)
./target/hero_algo_viz --stills target/stills --at f0,f300,f600,f720,f780,f803,f804,f830,f1200,f1530,f1650,f1730,f1799 --json

# full 30 s 1080p60 H.264 + AAC film (~40 min on this Mac; 3D frames ~2.6 s each)
./scripts/bloodshot render hero_algo_viz target/hero_algo_viz.mp4

# audio checks
./target/hero_algo_viz --audio-out target/hero_algo_viz.wav
./scripts/bloodshot qa --audio target/hero_algo_viz.wav --json
```

Final render verified: 1800 frames, 1920x1080, 60 fps, 30.0 s, H.264 + AAC;
`qa --video --check-audio` passed (picture + audio, 0 flash violations, audio
−16.52 LUFS / −1.24 dBTP decoded). The rendered film is delivered at
`film/out/hero_algo_viz.mp4`; `film/out/` is gitignored and not committed.

## Notes

- Palette (light theme): bg `#F7F3EE`, surface `#FFFFFF`, ink `#2B2320`,
  muted `#7A6A60`, line `#E3D8CC`, brick `#B23A2B`, brick_deep `#7A241C`,
  brick_soft `#EAC9C1`, ochre `#C98A3C`, olive `#5B7A4F`, wall `#D9CEC2`,
  tile `#F1EAE2`.
- The 2D tour samples a few key frames per algorithm with smooth height tweens
  so captions, labels and badges stay readable and pass Bloodshot's motion and
  WCAG contrast gates on the light theme.
- 3D uses 24 spp, 4 bounces, à-trous denoise, studio-neutral AgX grade; labels
  are textured cutout decals; tiles/walls rise from flat during the dive.
- Dijkstra's 3D states come from the real model (`GRID`, `WEIGHTS`, start 0,
  target 47, final cost 25) via the same step clock as the audio ticks.
- Film is built in a separate Bloodshot checkout; do not commit there. Only
  `film/hero_algo_viz/` (plus this README) belong to algo-viz.
