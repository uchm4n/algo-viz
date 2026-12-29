# Algorithm Explorer Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the dino demo with a light-first desktop algorithm explorer: a drawer listing five algorithms plus Settings, each algorithm showing Blood/Python/JS code beside a geometric animation with caption and speed slider.

**Architecture:** Single Blood package. An `AlgoSpec` registry of function pointers drives the menu, page, code tabs and timer; each algorithm lives in its own `algos/<name>/` namespace with separate `model.blood` (pure frames + captions), `view.blood` (visualization only) and `snippets.blood` (code text). Shared shell UI lives in `shell/` and uses a brick-red `Palette` for both themes.

**Tech Stack:** Blood 0.0.26, `ui`, `ui.app`, `ui.tokens` (already in `package.blood`), `ui.kit.drawer/tabs/slider/segments/button`, `ui.app.Runner.next` + `Shell.every`.

**Spec:** `docs/superpowers/specs/2026-12-30-algorithm-explorer-design.md`

## Global Constraints

- Package `vid_pro`, existing deps only; do not change `package.blood` or `package.lock`.
- Git: work on `main` in this checkout; **never create git worktrees unless the user explicitly asks**. Commit after each task; every task must leave `blood check`, `blood test`, and `blood build vid_pro.main -o ./vid_pro` green.
- No canvas, no dino remnants (`canvas`, `paint_scene`, sprites, `cactus_x`, `dino_lift`, `greet()` all removed by Task 2).
- `Msg` is `@derive(Copy)` (payloads include `f32`, so no `Eq`), `State` is `@derive(Copy)`.
- Defaults: theme `.Light`, lang `.Blood`, speed `1.0`, algo index `0` (Bubble Sort), step `0`.
- Window: 1120×720, min 900×600, title `"Algorithm Lab"`.
- No imports: call across namespaces with full paths (`vid_pro.algos.bubble.step_count`, `vid_pro.shell.palette(theme)`).
- Registry calls use `(spec.step_count)()`, `(spec.caption)(step)`, `(spec.view)(step, mut v, theme)`, `(spec.code)(lang)`.
- Snippet lines ≤ 72 characters; all snippets are display-only.
- Exact palette hex values, grids, inputs and expected numbers are in the spec and repeated in the owning task below.

## Review Focus

- **Drawer at 5 items + Settings:** Settings must stay pinned to the bottom of the 260 pt drawer and every item must be clickable at 900×600 min size. Checked visually in Task 2 (single item) and Task 7 (five items).
- **Theme switch on a live window:** changing theme must recolor content and the native titlebar without reopening. Checked by scratch run starting Dark/light in Task 2 and toggle test in Task 7.
- **Speed extremes:** `tick_ms` must clamp to 150..2400 ms and `apply(Tick)` must wrap at any module's `step_count`. Tested in Task 2 and re-run as each algorithm changes the registry.
- **Longest code lines / blank lines:** JS and Python snippets must fit the code panel without wrapping and keep blank-line spacing. Checked visually per module and in Task 7.
- **Min-size layout:** caption and speed slider must stay visible when the window is at 900×600; two `.Fill` children should split evenly. Checked visually in Task 7.

---

### Task 1: Palette, shared visuals, registry and Bubble Sort module

**Files:**
- Create: `shell/palette.blood` (`namespace vid_pro.shell`)
- Create: `shell/visuals.blood` (`namespace vid_pro.shell`)
- Create: `algos/registry.blood` (`namespace vid_pro.algos`)
- Create: `algos/bubble/model.blood`, `algos/bubble/view.blood`, `algos/bubble/snippets.blood` (`namespace vid_pro.algos.bubble`)
- Leave `main.blood` untouched (old dino app still builds).

**Interfaces:**
- Consumes: `ui`, `ui.tokens`, `vid_pro.Msg` (currently the old enum — any `Msg` type works because module views send nothing).
- Produces:
  - `vid_pro.shell.Palette { bg, surface, ink, muted, line, brick, brick_deep, brick_soft, ochre, olive, wall, tile, on_brick: ui.Color }` and `pub fn vid_pro.shell.palette(theme: ui.tokens.Theme) -> Palette`.
  - `pub fn vid_pro.shell.bar<Msg>(mut v: ui.View<Msg>, key: str, label: str, tag: str, frac: f32, fill: ui.Color, ink: ui.Color, max_h: f32, w: f32)`
  - `pub fn vid_pro.shell.tile<Msg>(mut v: ui.View<Msg>, key: str, label: str, fill: ui.Color, ink: ui.Color, size: f32)`
  - `pub fn vid_pro.shell.swatch<Msg>(mut v: ui.View<Msg>, key: str, label: str, color: ui.Color, ink: ui.Color)`
  - `vid_pro.algos.Lang { Blood, Python, JavaScript }`, `vid_pro.algos.AlgoSpec { title, summary, step_count, caption, view, code }`, `vid_pro.algos.all() -> [AlgoSpec; 1]`, `lang_at(i) -> Lang`, `lang_label(l) -> str`.
  - `vid_pro.algos.bubble`: `step_count() -> u64`, `frame(step) -> Frame`, `frames() -> Vec<Frame>`, `caption(step) -> str`, `view(step, mut v: ui.View<vid_pro.Msg>, theme: ui.tokens.Theme)`, `code(lang: vid_pro.algos.Lang) -> str`.

- [ ] **Step 1: Write `shell/palette.blood` with values from the spec**

  `palette(.Light)` = bg `0xF7F3EE`, surface `0xFFFFFF`, ink `0x2B2320`, muted `0x7A6A60`, line `0xE3D8CC`, brick `0xB23A2B`, brick_deep `0x7A241C`, brick_soft `0xEAC9C1`, ochre `0xC98A3C`, olive `0x5B7A4F`, wall `0xD9CEC2`, tile `0xF1EAE2`, on_brick `0xFFFFFF`.
  `palette(.Dark)` = bg `0x1C1816`, surface `0x26211E`, ink `0xF2EAE2`, muted `0xA8978B`, line `0x3B322D`, brick `0xE0654F`, brick_deep `0xB23A2B`, brick_soft `0x4A2A24`, ochre `0xE0A45A`, olive `0x8FAE7E`, wall `0x3D3531`, tile `0x2E2724`, on_brick `0x1A1412`. Use `ui.Color.from_rgb(hex, 1.0)`.
  Inline test: light/dark differ in `bg`, `ink`, `brick`; `brick != brick_deep` in both themes.

- [ ] **Step 2: Write `shell/visuals.blood` primitives**

  - `bar`: outer column `w: .Fixed(w)`, `h: .Fixed(max_h + 46.0)`, `justify: .End`, `align: .Center`, `gap: 4.0`; a rounded rect of height `max(4.0, clamp01(frac) * max_h)` filled with `fill`; a value `label` text below (12 pt, color `ink`); a tag line below that (10 pt, color `ink`) using `" "` when `tag == ""` so every column has identical height and bars share a baseline. Keys: outer `key`, inner `"bar"`, `"val"`, `"tag"`.
  - `tile`: fixed `size × size` rounded (radius 6) box filled with `fill`, centered label in `ink` (13 pt semibold; skip text when `label == ""`).
  - `swatch`: hugging row of a 10×10 rounded color chip (`color`) + label text (`ink`, 11 pt), `gap: 6.0`.
  - Styles are created inside each helper with `v.style(...)` before the node that uses them. All helpers are generic over `Msg` and send no messages.

- [ ] **Step 3: Write failing Bubble Sort model tests, then implement `algos/bubble/model.blood`**

  Data and semantics:
  - `INPUT: [i64; 8] = [7, 3, 9, 1, 5, 8, 2, 6]`; ascending bubble sort; 7 passes of adjacent comparisons.
  - `Frame { values: [i64; 8], a: i64, b: i64, left: i64, right: i64, swapped: bool, sorted_from: u64, done: bool }`, `@derive(Copy)`.
  - `frames()`: 30 frames. Step 0 = initial (`a = -1`, `b = -1`, `sorted_from = 8`, `done = false`). Steps 1..28 = one frame per comparison in pass order (pass 0: j = 0..6, pass 1: j = 0..5, … pass 6: j = 0), values after the swap-if-needed; `left`/`right` are the compared values before the swap; `sorted_from = 7 - pass` (`7` after pass 0 … `1` after pass 6); `done = false`. Step 29 = done frame (`done = true`, `sorted_from = 0`, `a = -1`, `b = -1`, values sorted).
  - `step_count() = 30`, `frame(step)` clamps into range, `caption(step)`:
    step 0 `"Start: compare each adjacent pair and swap when the left is larger."`;
    done `"Sorted! Every pair is in order."`;
    else `"Compare 7 and 3 → swap."` or `"Compare 3 and 7 → keep order."` from `left`/`right`.
  - Tests (write first, run `blood test` to see them fail on the missing module, then implement):
    - `step_count() == 30u64` and `frames().len() == 30u64`
    - `frame(0)` values equal `INPUT`, `a == -1`, `!done`
    - `frame(1)`: `a == 0`, `b == 1`, `left == 7`, `right == 3`, `swapped`, `values[0] == 3`, `values[1] == 7`
    - `frame(28)`: `!done`, comparison frame (a/b valid, `sorted_from == 1`)
    - `frame(29)`: `done`, `a == -1`, `sorted_from == 0`, values `[1, 2, 3, 5, 6, 7, 8, 9]`
    - `caption(0).len() > 0`, `caption(29)` contains `"Sorted"`.

- [ ] **Step 4: Write `algos/bubble/snippets.blood`**

  Three raw strings (`const BLOOD: str = r#"..."#` etc.), each a complete ascending bubble sort in that language, ≤ 72-char lines; `pub fn code(lang) -> str` matches `Lang.Blood / .Python / .JavaScript`. Inline test: all three non-empty and pairwise different.

- [ ] **Step 5: Write `algos/bubble/view.blood`**

  Inputs `step`, `mut v`, `theme`; `let p = vid_pro.shell.palette(theme)`; `let f = vid_pro.algos.bubble.frame(step)`. Row of 8 `vid_pro.shell.bar` calls (`key: "b-${i}"`, label `${f.values[i]}`, tag `""`, `frac = value / 9.0`, `max_h = 180.0`, `w = 34.0`): color `olive` if `f.done || i >= f.sorted_from`, `brick_deep` if `i == a || i == b` and `f.swapped`, `brick` if active pair otherwise, else `p.tile`; pass `p.ink` as label ink. Wrap in a centered column (key `"bars"`), no page chrome, no messages.

- [ ] **Step 6: Write `algos/registry.blood`**

  `Lang`, `AlgoSpec` exactly as in the spec; `lang_at(0/1/2)` / `lang_label`; `all()` returns a 1-element array with the Bubble Sort entry (`title: "Bubble Sort"`, summary `"Repeatedly swap adjacent values that are out of order until the list is sorted."`, function pointers to `vid_pro.algos.bubble.{step_count, caption, view, code}`).
  Inline tests: `all().len() == 1u64`; spec 0 has that title; `(step_count)() == 30`; `(caption)(0)` non-empty; for each `Lang` `(code)(lang).len() > 0` and the three strings differ; `lang_at(2) == Lang.JavaScript` and `lang_label(.JavaScript) == "JavaScript"`.

- [ ] **Step 7: Verify**

  Run: `blood check` → `ok: check`; `blood test` → all tests pass (old dino tests + new bubble/palette/registry tests); `blood build vid_pro.main -o ./vid_pro` → old app still builds.

- [ ] **Step 8: Commit**

  `git add shell algos && git commit -m "feat: add palette, registry and bubble sort module"`

---

### Task 2: Shell replacement — drawer, pages, theme, speed; delete dino

**Files:**
- Rewrite: `main.blood`
- Create: `shell/menu.blood`, `shell/code_panel.blood`, `shell/algo_page.blood`, `shell/settings.blood` (all `namespace vid_pro.shell`)

**Interfaces:**
- Consumes: Task 1 palette/visuals/registry; `vid_pro.algos.{all, lang_at, lang_label, Lang}`; `vid_pro.algos.bubble` via registry only.
- Produces:
  - `vid_pro.Msg { Open, Close, Select(u64), Settings, SetTheme(ui.tokens.Theme), SetLang(vid_pro.algos.Lang), SetSpeed(f32), Tick }` (`@derive(Copy)`)
  - `vid_pro.State { open, settings, algo, lang, theme, speed, step }` (`@derive(Copy)`, defaults per Global Constraints)
  - `pub fn vid_pro.apply(mut s: State, move msg: Msg)`, `pub fn vid_pro.tick_ms(speed: f32) -> i64`
  - `pub fn vid_pro.shell.menu(s: vid_pro.State, mut v: ui.View<vid_pro.Msg>)`
  - `pub fn vid_pro.shell.settings_page(s: vid_pro.State, mut v: ui.View<vid_pro.Msg>)`
  - `pub fn vid_pro.shell.code_panel(s: vid_pro.State, mut v: ui.View<vid_pro.Msg>)`
  - `pub fn vid_pro.shell.algo_page(s: vid_pro.State, mut v: ui.View<vid_pro.Msg>)`

- [ ] **Step 1: Replace `main.blood` state/tests first (red), then implement `apply` and `tick_ms`**

  Delete `greet()`, dino constants/sprites/functions/tests and the old `Msg`/`State`. Add the new `Msg`, `State`, `apply` per spec, and:
  ```blood
  pub fn tick_ms(speed: f32) -> i64 {
      let sp: f32 = if speed < 0.25 { 0.25 } else if speed > 4.0 { 4.0 } else { speed }
      (600.0 / sp).to_i64()
  }
  ```
  `apply(Tick)` reads `vid_pro.algos.all()[s.algo]`: if `!s.settings`, `s.step += 1`; if `s.step >= (spec.step_count)()` → `s.step = 0`. `apply(Select(i))`: valid only when `i < all().len()`, sets `algo`, `settings = false`, `step = 0`; always `open = false`.
  Inline tests: defaults (`theme is .Light`, `lang is .Blood`, `algo == 0`, `speed == 1.0`, `!open`, `!settings`, `step == 0`); Open/Close; Select(0) closes and resets; Select(99) leaves `algo == 0` and closes; Settings sets `settings` and clears `open`; 30 Ticks from step 0 wrap to 0; Tick while settings leaves step unchanged; SetTheme(.Dark), SetLang(.Python), SetSpeed(2.0); `tick_ms(0.25) == 2400`, `tick_ms(1.0) == 600`, `tick_ms(4.0) == 150`, `tick_ms(0.1) == 2400`, `tick_ms(9.0) == 150`.

- [ ] **Step 2: Write `shell/menu.blood`**

  `ui.kit.drawer(mut v, "menu", s.open, "Menu", s.theme, ui.kit.DrawerSpec { edge: .Left, size: 260.0 }, Msg.Close) { mut v => ... }`; inside a `v.col("nav", ui.Box { w: .Fill, h: .Fill, gap: 6.0 })`:
  - `let specs = vid_pro.algos.all()`; for `i in 0..specs.len()`: `ui.kit.button(mut v, "item-${i}", specs[i].title, ui.kit.ButtonStyle { kind: if i == s.algo && !s.settings { .Primary } else { .Ghost }, size: .Md, fill: true }, s.theme, Msg.Select(i))`.
  - `v.spacer("grow", .Fill, .Fill)`, `ui.kit.divider_h(mut v, "sep", s.theme)`, Settings button `key "settings"`, label `"Settings"`, kind `.Primary` when `s.settings` else `.Ghost`, fill true, message `Msg.Settings`.
  Verify visually that `grow` pushes Settings to the bottom of the panel; if the drawer panel does not stretch the body, wrap with a fill column or increase the spacer (builder's call) and re-check.

- [ ] **Step 3: Write `shell/settings.blood`**

  Column with heading `"Settings"` (22 pt semibold, `p.ink`), label `"Theme"` (`p.muted`), and `ui.kit.segments(mut v, "theme", ["Light", "Dark"], if s.theme is .Dark { 1u64 } else { 0u64 }, 240.0, s.theme, { i => Msg.SetTheme(if i == 0u64 { .Light } else { .Dark }) })` where `p = vid_pro.shell.palette(s.theme)`. Wrap in a fill column with `gap: 16.0`, `align: .Start`.

- [ ] **Step 4: Write `shell/code_panel.blood`**

  `let spec = vid_pro.algos.all()[s.algo]`; `let code = (spec.code)(s.lang)`; `let p = vid_pro.shell.palette(s.theme)`.
  - `ui.kit.tabs(mut v, "lang", ["Blood", "Python", "JavaScript"], lang index 0/1/2, .Pill, s.theme, { i => Msg.SetLang(vid_pro.algos.lang_at(i)) })`.
  - Below, a fill container styled `bg: .Some(p.surface)`, `border: 1px p.line`, `radius: 8.0`; inside `v.scroll("code-scroll", ui.Box { w: .Fill, h: .Fill })`, one `v.text("ln-${i}", line, line_st)` per line of `std.text.lines(code)` (use `" "` for empty lines), `line_st` = `ui.Font.sized(13.0, ui.FACE_MONO)`, color `p.ink`, `gap: 3.0`, inner padding 16.
  - Root is a fill column `gap: 10.0` so the code area takes the remaining height.

- [ ] **Step 5: Write `shell/algo_page.blood`**

  `let spec = vid_pro.algos.all()[s.algo]`; `let p = vid_pro.shell.palette(s.theme)`.
  - Title `v.text("title", spec.title, 22 pt semibold p.ink)`, summary `v.text("summary", spec.summary, 13 pt p.muted)`; a hairline or 12 pt gap.
  - Split row `v.row("split", ui.Box { w: .Fill, h: .Fill, gap: 20.0 })`: left child `v.col("code", ui.Box { w: .Fill, h: .Fill })` calling `vid_pro.shell.code_panel(s, mut v)`; right child `v.col("viz", ui.Box { w: .Fill, h: .Fill, gap: 12.0, pad: ui.Insets.all(18.0), style: surface panel (bg p.surface, border p.line, radius 8) })` containing:
    - a fill centered area `v.col("visual", ui.Box { w: .Fill, h: .Fill, align: .Center, justify: .Center })` that calls `(spec.view)(s.step, mut v, s.theme)`;
    - caption `v.text("caption", (spec.caption)(s.step), 13 pt p.ink)` wrapped in a text style (single line; keep captions short);
    - `v.spacer("grow", .Fill, .Fill)` (pushes speed row down);
    - speed row `v.row("speed-row", ui.Box { w: .Fill, h: .Hug, gap: 12.0, align: .Center })` with `v.text("speed-label", "Speed", 12 pt p.muted)`, `ui.kit.slider(mut v, "speed", "", s.speed, ui.kit.SliderSpec { min: 0.25, max: 4.0, step: 0.25, width: 220.0 }, s.theme, Msg.SetSpeed)`, and `v.text("speed-value", readout, 12 pt p.ink)` (e.g. `1.0×`; exact float formatting is the builder's call).

- [ ] **Step 6: Rewrite `main.blood` window shell, draw and main**

  - `@derive(Copy, Eq) enum Win { Main }`; `shell(s, mut sh)` uses `sh.window_with(.Main, "Algorithm Lab", ui.app.WindowSpec { kind: .Standard { initial_size: ui.Size { w: 1120.0, h: 720.0 }, min: .Some(ui.Size { w: 900.0, h: 600.0 }) }, theme: s.theme })` and `sh.every("anim", std.time.millis(tick_ms(s.speed)), Msg.Tick)`. Verified in `ui.app` source: re-declaring `every` with the same name replaces the interval and reschedules `next_due_ns = now + interval` only when the interval actually changes, so speed edits apply on the next tick.
  - `draw(_w, s, mut v)`: root `v.stack("root", ui.Box { style: bg p.bg, w: .Fill, h: .Fill })` with:
    - page column `v.col("page", ui.Box { w: .Fill, h: .Fill, pad: ui.Insets { left: 32.0, top: 78.0, right: 32.0, bottom: 24.0 } })` showing `settings_page` when `s.settings` else `algo_page`;
    - top-left `ui.kit.icon_button(mut v, "menu", "Open menu", "line.3.horizontal", .Md, .Ghost, s.theme, Msg.Open)` in a hugging row padded `left: 16.0, top: 40.0` (keeps it below the traffic lights);
    - `vid_pro.shell.menu(s, mut v)` last (overlay).
  - `on(mut s, move msg, mut _cmds)` calls `apply`; `main` keeps the `Runner.open`/`r.next` loop and returns 2 when `.Main` is not open.
  - No references to dino, `greet`, Hello World remainder.

- [ ] **Step 7: Check, test, lint, build and visually verify**

  Run: `blood check`; `blood test` (old dino tests now gone; state tests + bubble tests pass); `blood lint` (0 findings); `blood build vid_pro.main -o ./vid_pro`.
  Launch `./vid_pro`: confirm default is light, title "Algorithm Lab", drawer icon present, page shows Bubble Sort code (Blood tab active) on the left and animated bars + caption + speed slider on the right. Because synthetic clicks are unavailable in this environment, capture extra states with scratch builds to `$TMPDIR`-style paths (e.g. temporarily construct `State { open: true }`, `State { settings: true, theme: .Dark }`, `State { algo: 0, speed: 4.0 }`, build to a scratch output, revert source, run, `screencapture -l <windowid>`), inspect: drawer with Settings at the bottom, Settings page in dark, dark titlebar and colors, code lines not clipped. Kill scratch processes and delete scratch binaries. Leave `./vid_pro` built from the final source.

- [ ] **Step 8: Commit**

  `git add -A main.blood shell && git commit -m "feat: replace dino shell with algorithm explorer (bubble sort)"`

---

### Task 3: Binary Search module

**Files:**
- Create: `algos/binary_search/model.blood`, `view.blood`, `snippets.blood`
- Modify: `algos/registry.blood` (`all() -> [AlgoSpec; 2]`, add entry at index 1; update registry tests)

**Interfaces:**
- Consumes: `vid_pro.shell.{palette, tile}`, `vid_pro.algos.{Lang, AlgoSpec}`, `vid_pro.Msg`.
- Produces: `vid_pro.algos.binary_search.{frames_for, frames, frame, step_count, caption, view, code}`; registry order `[Bubble Sort, Binary Search]`.

- [ ] **Step 1: Model (`model.blood`) with tests first**

  `ARRAY: [i64; 8] = [1, 3, 5, 7, 9, 11, 13, 15]`, `TARGET: i64 = 13`; `@derive(Copy, Eq) enum Outcome { Search, GoLeft, GoRight, Found, Absent }`; `Frame { lo: i64, hi: i64, mid: i64, found: bool, done: bool, outcome: Outcome }`; `frames_for(target: i64) -> Vec<Frame>`; `frames() = frames_for(TARGET)`; `step_count() = frames().len()`; `frame(step)` clamps; `caption(step)` from spec formats (`"Search for 13 in the sorted array."`, `"mid = 3 → 7 < 13: search the right half."`, `"Found 13 at index 6."`, `"12 is not in the array."`).
  Frames: initial (`lo 0, hi 7, mid -1, outcome .Search`); then one probe frame per loop iteration with `mid = (lo + hi) / 2`; found → `.Found done`; if range becomes empty → final frame (`mid -1`, `.Absent`, done). Tests: `frames().len() == 4`; mids `[3, 5, 6]` for probes; last frame found at mid 6; `frames_for(12)` ends `done && !found && outcome is .Absent`; `caption(0)` non-empty; absent caption contains `"not"`.

- [ ] **Step 2: Snippets (`snippets.blood`)**

  Iterative `lo/hi/mid` binary search returning index or -1, in Blood/Python/JS, ≤ 72-char lines; test non-empty and pairwise distinct.

- [ ] **Step 3: View (`view.blood`)**

  `p = palette(theme)`, `f = frame(step)`: a centered column with a row of 8 `tile` cells (`size 46.0`, keys `"t-${i}"`), colors: found && `i == mid` → `olive`/`on_brick`; `i == mid` (valid mid) → `brick`/`on_brick`; inside `[lo, hi]` and not done-with-Absent → `surface`/`ink`; outside → `tile`/`muted`; after `.Absent`, all tiles `tile`/`muted`. Below, a pointer row of 8 hugging columns the same width as a tile (46) showing `"lo"`/`"mid"`/`"hi"` tags under the matching index (combine `"lo mid"` if equal; empty otherwise), 11 pt `p.muted`.

- [ ] **Step 4: Register and test**

  Add registry entry `title: "Binary Search"`, summary `"Halve a sorted range by comparing the middle value with the target."`, funcs from `vid_pro.algos.binary_search`. Update registry tests: `all().len() == 2`, titles `["Bubble Sort", "Binary Search"]`; loop all specs checking non-empty title/summary, `step_count() > 0`, non-empty caption(0), three distinct non-empty code strings.

- [ ] **Step 5: Verify**

  `blood check`, `blood test`, `blood build vid_pro.main -o ./vid_pro`; scratch-run Binary Search (`State { algo: 1 }`) and confirm tiles, pointers, caption and code tabs render in light.

- [ ] **Step 6: Commit**

  `git add algos && git commit -m "feat: add binary search module"`

---

### Task 4: Quick Sort module

**Files:**
- Create: `algos/quick_sort/model.blood`, `view.blood`, `snippets.blood`
- Modify: `algos/registry.blood` (`[AlgoSpec; 3]`, entry at index 2; update tests)

**Interfaces:**
- Produces: `vid_pro.algos.quick_sort.{frames, frame, step_count, caption, view, code}`; registry order `[Bubble Sort, Binary Search, Quick Sort]`.

- [ ] **Step 1: Model (`model.blood`) with tests first**

  Input `[7, 2, 9, 4, 6, 1, 8, 3]`; Lomuto partition (last element pivot), ascending, iterative range stack or recursion. `Frame { values: [i64; 8], lo: u64, hi: u64, pivot_idx: u64, scan: i64, store: u64, swapped: bool, placed: bool, sorted_mask: u64, done: bool }` (`@derive(Copy)`).
  Frames: initial (`lo 0, hi 7, pivot_idx 7, scan -1, store 0, sorted_mask 0`); per comparison (`scan = j`, `swapped` true if `values[j] < pivot`, values post-swap, `placed = false`); after each partition the pivot swap frame (`scan = -1`, `placed = true`, `sorted_mask` bit at store set, values after pivot swap); singleton ranges set their sorted bit with no frame; final frame `done = true`, `sorted_mask = 0xFF`.
  Captions: initial `"Pick the last value in the range as the pivot."`; comparison `"Compare 9 with pivot 3: larger — keep it on the right."` / `"smaller — swap it into the left partition."`; placed `"Pivot 3 placed at index 0."`; done `"Sorted! Every value is in its final position."`.
  Tests: `frames().len() == step_count() > 20u64`; first frame values equal input; last frame `done`, values `[1, 2, 3, 4, 6, 7, 8, 9]`, `sorted_mask == 0xFF`; at least one frame with `placed` and one with `scan >= 0`; `caption(0)` non-empty; placed caption contains `"placed"`.

- [ ] **Step 2: Snippets (`snippets.blood`)**

  Lomuto quicksort with last-element pivot in Blood/Python/JS, ≤ 72-char lines; distinct/non-empty test.

- [ ] **Step 3: View (`view.blood`)**

  Row of 8 `vid_pro.shell.bar` (`max_h 180.0`, `w 34.0`, `frac = value / 9.0`, key `"b-${i}"`): bit set in `sorted_mask` → `olive`; `i == pivot_idx && !done && lo <= i <= hi` → `ochre` (tag `"pivot"`); `scan >= 0 && i == scan` → `brick_deep` if `swapped` else `brick`; `i` in `[lo, hi]` → `p.tile`; outside active range → `p.muted` mixed into `p.tile` or simply `p.muted` (builder's choice, must be visibly dimmer than active bars). Tags: `"pivot"` under pivot bar, `"i"` under scan bar when `scan >= 0` (combine if same; else `""`). Labels `p.ink`.

- [ ] **Step 4: Register and test**

  Registry entry `title: "Quick Sort"`, summary `"Partition around a pivot, placing it in its final position, then sort both sides."`; update tests to 3 entries / titles order.

- [ ] **Step 5: Verify**

  `blood check`, `blood test`, `blood build`; scratch-run `State { algo: 2 }` and confirm bars, pivot marker, caption, code tabs render.

- [ ] **Step 6: Commit**

  `git add algos && git commit -m "feat: add quick sort module"`

---

### Task 5: BFS module

**Files:**
- Create: `algos/bfs/model.blood`, `view.blood`, `snippets.blood`
- Modify: `algos/registry.blood` (`[AlgoSpec; 4]`, entry at index 3; update tests)

**Interfaces:**
- Produces: `vid_pro.algos.bfs.{frames, frame, step_count, caption, view, code}`, constants `COLS = 11`, `ROWS = 7`, `N = 77`, `START = 0`, `TARGET = 76`, state codes `UNVISITED/WALL/FRONTIER/VISITED/CURRENT/PATH` (`u8`, values 0..5); registry order `[Bubble Sort, Binary Search, Quick Sort, BFS]`.

- [ ] **Step 1: Model (`model.blood`) with tests first**

  Grid rows (fixed, all 11 chars):
  ```
  S.....#..#.
  ...#.##.#..
  ......##.#.
  ####.....#.
  #.#.##.#.##
  ###..##....
  .#.###..##T
  ```
  `Frame { cells: [u8; 77], current: u64, added: u64, distance: u64, found: bool, done: bool, path_len: u64 }` (`@derive(Copy)`).
  Simulation: queue `Vec<u64>` + head index, `parent: [i64; 77]` initialized −1, states 0..5. Initial frame: start `CURRENT`, start `visited`, queue = [start]. Each step pops the next cell; sets it `CURRENT`, marks its already-visited neighbors; for each unvisited non-wall 4-neighbour in order up/down/left/right: mark `FRONTIER`, set parent, enqueue, count `added`; previously visited cells stay `VISITED` except the current one. When the target is discovered, emit a found frame (`found = true`, `distance` = its BFS distance, `current = target`, `added` count); then emit done frame (`done = true`, `path_len` = distance + 1, all path cells `PATH`), reconstructing the path through `parent`.
  Captions: initial `"Start BFS at (0, 0)."`; processing `"Visit (r, c) — add N new cells to the queue."`; found `"Found T at (6, 10) in 16 steps."`; done `"Shortest path highlighted (17 cells)."`.
  Tests: every row length 11 and `N == 77`; final frame `found && done && distance == 16 && path_len == 17`; count of `PATH` cells in final frame == 17; some intermediate frame has both `FRONTIER > 0` and `VISITED > 0`; last caption contains `"17"`; `step_count() == frames().len() > 20`.

- [ ] **Step 2: Snippets (`snippets.blood`)**

  BFS queue over a grid/graph in Blood/Python/JS, ≤ 72-char lines; distinct/non-empty test.

- [ ] **Step 3: View (`view.blood`)**

  `p = palette(theme)`, `f = frame(step)`. Grid: for each row `r in 0..7`, `v.row("r-${r}", ui.Box { w: .Hug, h: .Hug, gap: 4.0 })`; for each col `c in 0..11` call `tile` (`size 34.0`, key `"c-${r}-${c}"`, label `""`) with fill: `WALL → p.wall`, `VISITED → p.brick_soft` (`ink`), `FRONTIER → p.ochre` (`on_brick`), `CURRENT → p.brick` (`on_brick`), `PATH → p.brick_deep` (`on_brick`), else `p.tile` (`p.muted`); after the grid a centered legend row of `swatch`es: `"current"` (brick), `"frontier"` (ochre), `"visited"` (brick_soft), `"path"` (brick_deep), text `p.muted`.

- [ ] **Step 4: Register and test**

  Entry `title: "BFS"`, summary `"Explore a maze level by level with a queue; the first path found is the shortest."`; update tests to 4 entries / titles.

- [ ] **Step 5: Verify**

  `blood check`, `blood test`, `blood build`; scratch-run `State { algo: 3 }`, capture mid-run and final frames, check grid colors and legend.

- [ ] **Step 6: Commit**

  `git add algos && git commit -m "feat: add bfs module"`

---

### Task 6: Dijkstra module

**Files:**
- Create: `algos/dijkstra/model.blood`, `view.blood`, `snippets.blood`
- Modify: `algos/registry.blood` (`[AlgoSpec; 5]`, entry at index 4; update tests)

**Interfaces:**
- Produces: `vid_pro.algos.dijkstra.{frames, frame, step_count, caption, view, code}`, constants `COLS = 8`, `ROWS = 6`, `N = 48`, `START = 0`, `TARGET = 47`, `WEIGHTS: [u8; 48]`; registry order `[Bubble Sort, Binary Search, Quick Sort, BFS, Dijkstra]`.

- [ ] **Step 1: Model (`model.blood`) with tests first**

  Grid rows (fixed, all 8 chars; `S` start, `T` target, `#` wall, digit = traversal cost):
  ```
  S2#5##32
  31#768##
  3121#85#
  #21171#3
  #8524461
  7##7488T
  ```
  `Frame { cells: [u8; 48], current: u64, cost: u64, relaxed: u64, found: bool, done: bool, target_cost: u64 }` (`@derive(Copy)`).
  Simulation: `dist: [i64; 48]` (large sentinel e.g. 1_000_000), `done: [bool; 48]`, `parent: [i64; 48]`; `dist[START] = 0`; O(V²) selection each round: pick unvisited non-wall cell with smallest finite dist (lowest index on ties); if none break; settle it (`cost = dist[u]`, `current = u`, state `CURRENT`; previously settled cells `SETTLED`); relax its 4 neighbours: for non-wall unsettled neighbours with `dist[u] + weight(v) < dist[v]`, update `dist[v]`, `parent[v] = u`, mark `FRONTIER` (if it was unvisited), count `relaxed`. Stop after emitting the frame that settles the target (`found = true`, `target_cost = dist[target]`), then emit a done frame (`done = true`, path cells `PATH` via `parent`, `target_cost = 25`).
  Captions: initial `"Start at S with cost 0; always settle the cheapest frontier cell."`; settle `"Settle (r, c) at cost 12 — improve N neighbours."`; found `"Target reached with cost 25."`; done `"Shortest path highlighted."`.
  Tests: final `done && found && target_cost == 25`; in the found frame, cells marked `SETTLED` or `CURRENT` total 27 (target counted as `CURRENT`); sum of digit weights on `PATH` cells in the final frame equals 25; `frames().len() > 20`; `caption(0)` non-empty; found caption contains `"25"`.

- [ ] **Step 2: Snippets (`snippets.blood`)**

  Dijkstra with min-selection over unvisited nodes in Blood/Python/JS, ≤ 72-char lines; distinct/non-empty test.

- [ ] **Step 3: View (`view.blood`)**

  Grid like BFS: 6 rows × 8 `tile` cells (`size 42.0`, key `"c-${r}-${c}"`), label = `"S"` at START, `"T"` at TARGET, the weight digit for open cells, `""` for walls. Fill/ink: `WALL → p.wall`/`p.muted`, unvisited → `p.tile`/`p.ink`, `FRONTIER → p.ochre`/`p.on_brick`, `SETTLED → p.brick_soft`/`p.ink`, `CURRENT → p.brick`/`p.on_brick`, `PATH → p.brick_deep`/`p.on_brick`. Legend row: `"current"`, `"frontier"`, `"settled"`, `"path"` swatches.

- [ ] **Step 4: Register and test**

  Entry `title: "Dijkstra"`, summary `"Repeatedly settle the cheapest frontier cell to find the lowest-cost path through a weighted maze."`; update registry tests to final shape: `all().len() == 5`, titles `["Bubble Sort", "Binary Search", "Quick Sort", "BFS", "Dijkstra"]`, unique titles, every spec non-empty summary/caption, `step_count() > 0`, three distinct non-empty snippets per spec.

- [ ] **Step 5: Verify**

  `blood check`, `blood test`, `blood build`; scratch-run `State { algo: 4 }`, capture mid-run and final path, check weights, colors, legend.

- [ ] **Step 6: Commit**

  `git add algos && git commit -m "feat: add dijkstra module"`

---

### Task 7: Final verification, lint and visual pass

**Files:**
- Modify only if checks fail: any file above.
- Delete: scratch binaries/screenshots in the temp dir (outside repo).

- [ ] **Step 1: Full command gate**

  Run `blood check` → `ok: check`; `blood test` → all tests pass (5 algorithm modules + registry + state + palette); `blood lint` → `ok: 0 lint findings`; `blood build vid_pro.main -o ./vid_pro` → `ok`.

- [ ] **Step 2: Visual pass all screens**

  For each algorithm index `0..4`, scratch-build a state starting on that algorithm (light theme) and capture the window via `screencapture -x -l <windowid>`; view captures to confirm: bars/tiles/grids render, caption updates, code lines fit, legend visible, speed row visible. Scratch-build `State { settings: true, theme: .Dark }` and `State { open: true, theme: .Dark }`, plus `State { theme: .Light, open: true }`, verifying Settings at drawer bottom, light default, dark titlebar/colors, and five algorithm buttons. Resize the live window to its 900×600 minimum and confirm the caption and speed row stay visible and the code/visualization split stays even. Revert all scratch edits and rebuild `./vid_pro` from final source.

- [ ] **Step 3: Confirm removal of dino and hello-world code**

  `grep -rnE 'dino|Dino|greet|Hello, World|cactus|CANVAS|paint_scene' main.blood shell algos` returns only intentional matches (e.g., algorithm descriptions), none in code; `blood test` includes no dino tests; `./vid_pro` launched (or left for the user) shows the algorithm explorer.

- [ ] **Step 4: Commit any final fixes**

  `git add -A && git commit -m "chore: final algorithm explorer verification fixes"` (skip if the tree is already clean).
