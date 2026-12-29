# Algorithm Explorer — Design

Date: 2026-12-30
Package: `vid_pro` (Blood 0.0.26, macOS desktop)

## Intent

Turn the prototype app (drawer + "Hello, World!" + dino demo) into an **algorithm explorer**: a drawer menu lists five famous algorithms plus **Settings** at the bottom; choosing one shows explanatory code (Blood / Python / JavaScript) beside a geometric animation of the algorithm, with a speed control. Default theme is **light**, switchable to **dark** in Settings. Accent language is brick red on warm neutrals.

It is a learning/showcase tool: no backend, no network, no user accounts.

## Goals

- Five algorithms: **Bubble Sort, Binary Search, Quick Sort, BFS, Dijkstra**.
- Code panel with **Blood / Python / JS** tabs (default Blood), monospace, scrollable.
- Animation per algorithm using simple geometric shapes (bars, tiles, maze cells), one-line caption per step, speed slider 0.25×–4× (default 1×).
- Drawer menu (existing `ui.kit.drawer`) with the five algorithms and **Settings** pinned at the bottom.
- Settings page: Light / Dark theme, default Light, applying immediately to titlebar and all panels.
- Window **1120×720**, minimum **900×600**.
- Extensible: each algorithm is an isolated module (logic, its own visualization UI, snippets); adding one is a new folder plus one registry entry.

## Non-goals

- No persistence between launches (theme, speed, selection reset to defaults).
- No in-app code editing or execution; snippets are display-only.
- No syntax colouring, no active-code-line highlighting, no step/play/pause buttons.
- No user-playable game; animations auto-loop.
- No dino / Hello World remnants.
- No new dependencies, no workspace packages.

## Constraints

- Existing manifest: deps `ui` (allow_ffi + callback `blood_ui_live_relayout_cb`), `ui.app` (allow_ffi), `ui.tokens`.
- `ui.app.Runner.next` loop + `Shell.every` timer; `Msg: Clone + Storable` (`@derive(Copy)` suffices), `State` is `@derive(Copy)`.
- No imports: nested namespaces use full paths (`vid_pro.algos.bubble.step_count`).
- All UI is layout-based (styled boxes + text), no canvas.
- Verified in a scratch package: function-pointer fields in a struct, `fn(u64, mut ui.View<vid_pro.Msg>, ui.tokens.Theme) -> ()` callbacks, `(spec.fn)(args)` call syntax, nested namespaces, `WindowSpec` theme/size, slider/tabs/segments callbacks.

## Approaches considered

1. **Shell navigation:** persistent sidebar vs existing overlay drawer. Chosen: keep `ui.kit.drawer` (user decision), widened to 260 pt; selecting an item closes it.
2. **Visualization rendering:** canvas pixel drawing vs layout primitives. Chosen: layout boxes/cells + text, because numbers/labels and theme colors come for free and the dino canvas can be deleted.
3. **Extensibility:** one file / central `match` dispatch / registry of descriptors. Chosen: `AlgoSpec` registry with function pointers (validated). Workspace-package-per-algorithm rejected: manifest, capability and grant overhead with no user-visible benefit.

## Architecture

```
main.blood                  Msg, State, apply, tick_ms, shell, draw, on, main, tests
shell/palette.blood         Palette struct + palette(theme)
shell/visuals.blood         shared primitives: bar, tile/cell, swatch/legend
shell/menu.blood            drawer: registry items + Settings pinned bottom
shell/algo_page.blood       title/summary, code | visualization split, caption, speed slider
shell/code_panel.blood      language tabs + scrollable monospace code lines
shell/settings.blood        Light / Dark page
algos/registry.blood        Lang, AlgoSpec, all() -> [AlgoSpec; 5], lang helpers
algos/bubble/{model,view,snippets}.blood
algos/binary_search/{model,view,snippets}.blood
algos/quick_sort/{model,view,snippets}.blood
algos/bfs/{model,view,snippets}.blood
algos/dijkstra/{model,view,snippets}.blood
```

Namespaces: `vid_pro`, `vid_pro.shell`, `vid_pro.algos`, `vid_pro.algos.<name>`.

### Registry contract (`vid_pro.algos`)

```blood
@derive(Copy, Eq)
pub enum Lang { Blood, Python, JavaScript }

pub struct AlgoSpec {
    pub title: str
    pub summary: str
    pub step_count: fn() -> u64
    pub caption: fn(u64) -> str
    pub view: fn(u64, mut ui.View<vid_pro.Msg>, ui.tokens.Theme) -> ()
    pub code: fn(Lang) -> str
}

pub fn all() -> [AlgoSpec; 5]
pub fn lang_at(i: u64) -> Lang          // 0 Blood, 1 Python, 2 JavaScript
pub fn lang_label(l: Lang) -> str       // "Blood" / "Python" / "JavaScript"
```

Calls through the registry use `(spec.step_count)()`, `(spec.caption)(step)`, `(spec.view)(step, mut v, theme)`, `(spec.code)(lang)`.

Each algorithm namespace `vid_pro.algos.<name>` exports exactly:
`pub fn step_count() -> u64`, `pub fn caption(step: u64) -> str`, `pub fn view(step: u64, mut v: ui.View<vid_pro.Msg>, theme: ui.tokens.Theme)`, `pub fn code(lang: vid_pro.algos.Lang) -> str`.
- `model.blood`: pure step model (frames, captions, step_count). No UI types.
- `view.blood`: only the visualization, using `vid_pro.shell.palette` and `vid_pro.shell.visuals`. Sends no messages, adds no page chrome.
- `snippets.blood`: raw string constants + `code(lang)`.

Adding an algorithm = new folder `algos/<name>/{model,view,snippets}.blood` + append one `AlgoSpec` entry in `all()`.

### App state (`vid_pro`)

```blood
@derive(Copy)
pub enum Msg {
    Open, Close
    Select(u64)            // registry index
    Settings
    SetTheme(ui.tokens.Theme)
    SetLang(vid_pro.algos.Lang)
    SetSpeed(f32)
    Tick
}

@derive(Copy)
pub struct State {
    open: bool = false
    settings: bool = false
    algo: u64 = 0
    lang: vid_pro.algos.Lang = .Blood
    theme: ui.tokens.Theme = .Light
    speed: f32 = 1.0
    step: u64 = 0
}
```

`apply` semantics:
- `Open` → `open = true`; `Close` → `open = false`.
- `Select(i)` → if `i < all().len()`: `algo = i`, `settings = false`, `step = 0`; always `open = false`.
- `Settings` → `settings = true`, `open = false`.
- `SetTheme(t)` → `theme = t`; `SetLang(l)` → `lang = l`; `SetSpeed(v)` → `speed = v`.
- `Tick` → when `!settings`: `step += 1; if step >= all()[algo].step_count() { step = 0 }`.

`tick_ms(speed) -> i64`: clamp speed to `[0.25, 4.0]`, return `(600.0 / speed).to_i64()` → 2400 / 600 / 150 ms at 0.25× / 1× / 4×.

### Window and timer (`main.blood`)

- `sh.window_with(.Main, "Algorithm Lab", ui.app.WindowSpec { kind: .Standard { initial_size: ui.Size { w: 1120.0, h: 720.0 }, min: .Some(ui.Size { w: 900.0, h: 600.0 }) }, theme: s.theme })`.
- `sh.every("anim", std.time.millis(tick_ms(s.speed)), Msg.Tick)` — interval follows the slider; ticks are ignored while Settings is shown.
- `main` uses `ui.app.Runner.open<Win, Msg>()`, `defer r.close()`, loops `r.next(mut s, shell, draw, on)`, returns 2 when the window cannot open.
- Root background uses `palette(s.theme).bg`; all content colors come from `palette(s.theme)`; kit widgets (drawer, buttons, tabs, slider, segments) receive `s.theme`.

## UI behaviour

- **Drawer** (`shell/menu.blood`): key `"menu"`, title `"Menu"`, edge `.Left`, size `260.0`, `on_close = Msg.Close`. Inside: a full-height column with buttons for every `all()` entry (key `item-<i>`, full-width, `.Primary` when active & not in Settings, else `.Ghost`), a filler spacer, `ui.kit.divider_h`, and a full-width `Settings` button (`.Primary` when `s.settings`, else `.Ghost`).
- **Algorithm page** (`shell/algo_page.blood`): title (22 pt semibold), summary (muted), then a row filling remaining height:
  - Left: code panel (equal share, gap 20).
  - Right: visualization panel: the module's `view` output, caption line, filler, speed row (`"Speed"`, `ui.kit.slider` min 0.25 max 4.0 step 0.25 width 220, value readout `1.0×`-style).
- **Code panel** (`shell/code_panel.blood`): `ui.kit.tabs` with labels Blood / Python / JavaScript (active index from `s.lang`, `.Pill`), sending `Msg.SetLang(lang_at(i))`; below, `v.scroll` containing one monospace text row per line of `(spec.code)(s.lang)` (`std.text.lines`, empty lines rendered as `" "`, font `ui.Font.sized(13.0, ui.FACE_MONO)`), on a themed surface with border/radius/padding.
- **Settings page** (`shell/settings.blood`): heading `"Settings"`, label `"Theme"`, `ui.kit.segments` with `["Light", "Dark"]`, active index from `s.theme`, picking sends `Msg.SetTheme(...)`.

## Palette (`shell/palette.blood`)

`@derive(Copy) pub struct Palette` with roles `bg, surface, ink, muted, line, brick, brick_deep, brick_soft, ochre, olive, wall, tile, on_brick`. `palette(theme: ui.tokens.Theme) -> Palette` (built with `ui.Color.from_rgb`).

| Role | Light | Dark |
|---|---|---|
| bg | `#F7F3EE` | `#1C1816` |
| surface | `#FFFFFF` | `#26211E` |
| ink | `#2B2320` | `#F2EAE2` |
| muted | `#7A6A60` | `#A8978B` |
| line | `#E3D8CC` | `#3B322D` |
| brick | `#B23A2B` | `#E0654F` |
| brick_deep | `#7A241C` | `#B23A2B` |
| brick_soft | `#EAC9C1` | `#4A2A24` |
| ochre | `#C98A3C` | `#E0A45A` |
| olive | `#5B7A4F` | `#8FAE7E` |
| wall | `#D9CEC2` | `#3D3531` |
| tile | `#F1EAE2` | `#2E2724` |
| on_brick | `#FFFFFF` | `#1A1412` |

Role meanings: neutral/unvisited = tile/surface; comparing/active = brick; swap/placed/committed = brick_deep; range/tint/visited = brick_soft; secondary accent (pivot/frontier) = ochre; success/sorted/found = olive; obstacles = wall; text on accent fills = on_brick (white also acceptable on light brick).

## Shared visual primitives (`shell/visuals.blood`)

Layout-based, theme-agnostic, reusable by every `view.blood` (exact parameter lists are the builder's call, these are the concepts):
- **bar**: fixed-width column with a proportional-height rounded rect sitting on a common baseline, value label below, optional tag label under it; takes fill color + label colors.
- **tile**: rounded square/rect with centered label, fill + ink colors, fixed size (used by Binary Search and grid cells).
- **swatch**: small color chip + label for an optional legend row.

## Algorithm specs

All algorithms use small fixed inputs; models expose `step_count()`, `caption(step)`, and a `frame(step)`-style accessor (internal or `pub`). Frame indices wrap via `step_count`.

### Bubble Sort (`algos/bubble`)
- Input `[7, 3, 9, 1, 5, 8, 2, 6]`, ascending, adjacent-pair bubble sort with early-exit-free passes.
- `step_count() == 30`: step 0 = initial state; steps 1..28 = one frame per comparison, values shown after the comparison/swap decision; step 29 = a separate done frame (`done = true`, `sorted_from = 0`).
- Frame fields: `values [i64; 8]`, `a`/`b` indices (`i64`, −1 on initial and done), `left`/`right` compared values (0 on initial and done), `swapped bool`, `sorted_from u64` (indices `>= sorted_from` are final; 8 initially, `7 - pass` after each pass (7 after pass 0 … 1 after pass 6), 0 on done), `done bool`.
- Captions: step 0 `"Start: compare each adjacent pair and swap when the left is larger."`; done `"Sorted! Every pair is in order."`; comparison `"Compare 7 and 3 → swap."` or `"Compare 3 and 7 → keep order."` (values from `left`/`right`).
- View: row of 8 bars (height from value/9), value labels below. Colors: sorted suffix → `olive`; active pair → `brick_deep` if swapped else `brick`; others → `tile` with `line` border; text `ink` (or `on_brick` if bar filled accent? Keep labels under bars in `ink` so no contrast issue).
- Snippets: straightforward triple-nested bubble sort (or classic two-loop) in Blood/Python/JS matching ascending adjacent swaps.

### Binary Search (`algos/binary_search`)
- Sorted array `[1, 3, 5, 7, 9, 11, 13, 15]`, target `13` (found at index 6).
- Frames: step 0 initial (`mid = -1`); then one frame per probe until found or range exhausted. For target 13: 4 frames total (initial, mid 3, mid 5, mid 6 found). Target `12` yields a not-found terminal frame.
- Frame fields: `lo i64`, `hi i64`, `mid i64` (−1 when none), `found bool`, `done bool`, decision kind (found / go left / go right / absent).
- Captions: `"Search for 13 in the sorted array."`; `"mid = 3 → 7 < 13: search the right half."`; `"Found 13 at index 6."`; absent `"12 is not in the array."`.
- View: row of 8 numeric tiles; in-range tiles normal (`surface`/`tile` with `ink`), out-of-range faded (`tile` with `muted`), `mid` tile `brick` with `on_brick`, found tile `olive` with `on_brick`; pointer labels `lo`, `mid`, `hi` under their current tiles.
- Model helper `fn frames_for(target: i64) -> Vec<Frame>` (or equivalent) so tests cover both 13 and 12.
- Snippets: standard `lo/hi/mid` iterative binary search.

### Quick Sort (`algos/quick_sort`)
- Input `[7, 2, 9, 4, 6, 1, 8, 3]`, ascending, Lomuto partition with the last element as pivot, recursive on left/right.
- Frames produced by a pure simulation (`frames() -> Vec<Frame>`): initial frame; per comparison (`values[j]` vs pivot, post-swap-if-taken); per pivot placement (pivot swapped into the store index, that index marked sorted); final done frame. Single-element ranges are marked sorted without extra frames.
- Frame fields: `values [i64; 8]`, `lo u64`, `hi u64`, `pivot_idx u64`, `scan i64` (−1 for initial and placed frames), `store u64`, `swapped bool`, `placed bool`, `sorted_mask u64` (bit i set when index i is final), `done bool`.
- Captions: initial `"Pick the last value in the range as the pivot."`; comparison `"Compare 9 with pivot 3: it is larger — keep it on the right."` / swap variant `"… smaller — swap it into the left partition."`; placed `"Pivot 3 placed at index 0."`; done `"Sorted! Every value is in its final position."`.
- View: bars like Bubble Sort; sorted-mask bars `olive`; pivot bar `ochre`; active scan/store bar `brick` (swap frame `brick_deep`); bars outside the current range dimmed (`muted`/`tile`); value labels below.
- Tests: final values sorted, `done` true, `sorted_mask == 0xFF`, first frame equals input, `frames().len() == step_count() > 20`.

### BFS (`algos/bfs`)
- Grid 11 cols × 7 rows (77 cells), fixed rows:

```
S.....#..#.
...#.##.#..
......##.#.
####.....#.
#.#.##.#.##
###..##....
.#.###..##T
```

- 4-neighbour expansion (up, down, left, right). Start `(0,0)`, target `(6,10)` (index 76). Expected shortest distance **16** (17 path cells). All non-wall cells = 45; stop once target is found.
- Cell states (`u8`): unvisited, wall, frontier, visited, current, path. Frame fields: `cells [u8; 77]`, `current u64`, `found bool`, `done bool`, `path_len u64`.
- Frames: initial (start marked current/frontier), one per dequeued cell until target is found, then a final path frame marking the shortest path cells and a done frame (`done = true`) — exact count is whatever `frames().len()` returns.
- Captions: `"Start BFS at (0, 0)."`; `"Visit (r, c) — add N new cells to the queue."`; `"Found T at (6, 10) in 16 steps."`; `"Shortest path highlighted (17 cells)."`.
- View: grid of square cells (gap ~4 pt) using `wall` for walls, `tile`/`surface` for unvisited, `brick_soft` for visited, `ochre` for frontier, `brick` for current, `brick_deep` (with `on_brick` labels if any) for path cells; optional legend row.
- Tests: `found` and `done` at last frame, shortest distance 16, 17 path cells, frontier/visited counts > 0 in some frame, all rows 11 chars, start/target characters present.

### Dijkstra (`algos/dijkstra`)
- Weighted grid 8 cols × 6 rows (48 cells), fixed rows (`S` start, `T` target, `#` wall, digits `1`–`8` traversal cost):

```
S2#5##32
31#768##
3121#85#
#21171#3
#8524461
7##7488T
```

- Start `(0,0)`, target `(5,7)` (index 47). Expected shortest cost **25**; 27 cells settled before target. Double-loop O(V²) selection: each frame settles the unvisited reachable cell with minimum tentative distance and relaxes its 4 neighbours.
- Cell states (`u8`): unvisited, wall, frontier (tentative distance set), settled, current, path. Frame fields: `cells [u8; 48]`, `current u64`, `cost u64` (distance of settled cell), `relaxed u64` (neighbours improved), `found bool`, `done bool`, `target_cost u64` (tentative/final).
- Frames: initial; one per settled cell until target is settled (27 frames); final done/path frames highlighting the 25-cost shortest path. Exact count from `frames().len()`.
- Captions: `"Start at S with cost 0; always settle the cheapest frontier cell."`; `"Settle (r, c) at cost 12 — improve N neighbours."`; `"Target reached with cost 25."`; `"Shortest path highlighted."`.
- View: grid of cells showing each cell's own weight digit (`S`/`T` for endpoints; walls blank); colors: wall → `wall`, unvisited → `tile`/`surface`, frontier → `ochre`, settled → `brick_soft`, current → `brick`, path → `brick_deep`; ink `on_brick` on brick/brick_deep cells; optional legend row.
- Tests: final `target_cost == 25`, `done`, 27 settled cells before target, path exists and its cell weights sum to 25, `frames().len() > 20`.

## Code snippets

Each `snippets.blood` defines three raw-string constants (`r#"..."#`) and `pub fn code(lang) -> str` dispatching on `Lang`. Lines ≤ 72 characters so they fit the panel without wrapping. Each snippet implements the same variant as the animation (Lomuto quicksort, iterative binary search, BFS queue, Dijkstra with min-selection over unvisited nodes). Tests assert all three are non-empty and pairwise distinct.

## Testing

- `algos/*/model.blood`: inline tests per algorithm (see above invariants and expected numbers above).
- `algos/registry.blood`: `all().len() == 5`; every spec has non-empty title/summary; `(step_count)() > 0`; `(caption)(0)` non-empty; for every `Lang`, `(code)(lang)` non-empty and the three differ; `lang_at(lang_ix)` round-trips with `lang_label`; titles are pairwise distinct.
- `main.blood`: defaults (Light, Blood, 1.0×, Bubble, step 0); open/close; Select valid/invalid; Settings; Tick advances and wraps at `step_count`; Tick ignored while settings; SetTheme; SetLang; SetSpeed; `tick_ms(0.25) == 2400`, `tick_ms(1.0) == 600`, `tick_ms(4.0) == 150`.
- `shell/palette.blood`: light and dark differ on bg/ink/brick; all roles opaque.
- Verification commands: `blood check`, `blood test`, `blood lint`, `blood build vid_pro.main -o ./vid_pro`.
- Visual check: launch app; verify drawer (light/dark), Settings switch, each algorithm page at several steps, speed change. Since synthetic clicks are unavailable in this environment, capture views via scratch builds with different initial `State` values (e.g., `settings = true`, `algo = 3`, `theme = .Dark`) and/or ask the user to click through.

## Risks / builder notes

- **Timer and speed:** `Shell.every` with the same name replaces the declared interval each turn; `reconcile_shell_timers` (verified in `ui.app` source) keeps the timer when the interval is unchanged and otherwise sets `interval_ns` and `next_due_ns = now + interval`. So changing speed takes effect on the next tick, with no fixed-cadence accumulator needed.
- **Drawer body full-height:** Settings bottom-pinning needs the drawer body column to fill the panel (`h: .Fill` + filler spacer). If the kit drawer body does not stretch, wrap content in a fill column and verify visually.
- Runtime theme change must update the native titlebar through `WindowSpec` reconciliation; verify by scratch build starting in Dark and via toggle.
- Equal split row: two `.Fill` children in a row should share width; if not, use fixed widths derived from the window size. Keep code lines short so monospace text never needs horizontal scrolling.
- `frames()` allocates a small Vec per call; inputs are tiny (≤ 8 elements, ≤ 77 cells) and redraws happen at most ~7/s. Acceptable; no caching.
- Removing dino: delete `canvas` use, sprite constants, `paint_scene`, `fill_rect`, `draw_sprite`, `cactus_x`, `dino_lift`, dino tests, `Msg.Tick`-as-dino, `greet()`/Hello World text and tests. The old `ui.app.run`-based shell is replaced by the Runner/shell implementation above.

## Out of scope / future

- Active code-line highlighting synced with steps, syntax colouring, pause/step controls, more algorithms (insertion sort, merge sort, DFS, N-Queens, A*), persisted settings. The registry makes each a local addition.
