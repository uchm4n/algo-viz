# Visualize Famous Algorithms

A small macOS desktop app written in Blood that visualizes classic algorithms step by step.

Each algorithm shows its syntax-highlighted code in Blood, Python, or JavaScript next to a live geometric animation, with a caption for the current step, play/pause and loop controls, and a speed control (0.25×–4×). Animations run once and stop on the final step unless looping is turned on. Light theme is the default; dark theme is in Settings.

What it visualizes:

- **Bubble Sort** — bars compare and swap adjacent values until the list is sorted.
- **Binary Search** — numbered tiles narrow a sorted range around the target.
- **Quick Sort** — bars partition around a pivot and settle values into place.
- **BFS** — a wave expands through a maze grid and highlights the shortest path.
- **Dijkstra** — weighted maze cells settle cheapest-first to reveal the lowest-cost path.

The drawer menu opens on launch, pushes the page aside, switches algorithms, and opens Settings.

## Demo

A 30-second hero film made entirely in code with [Bloodshot](https://github.com/anomalyco/bloodshot): the app UI tours all five algorithms, then the Play click dives from 2D into a path-traced 3D Dijkstra maze. Film sources live in [`film/hero_algo_viz/`](film/hero_algo_viz).

https://github.com/user-attachments/assets/e3b8bed1-3aed-419f-99f3-65a084b7b371

## Run

```sh
blood run algo_viz.main
```
