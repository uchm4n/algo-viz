# Algorithm Challenges & Highlighted Code Editor — Design

Date: 2026-12-31
Package: `algo_viz` (Blood 0.0.28, macOS desktop)

## Intent

Add a **Challenges** section beside the existing algorithm library. A learner opens a challenge, edits starter code in Blood, Python, or JavaScript inside a real syntax-highlighted editor, presses **Run**, and sees each test pass or fail with the captured compiler/runtime output.

Execution uses the languages already installed on the machine: the app writes the learner's code plus a per-challenge test harness to a temporary file and runs it with `blood run --dev`, `python3`, or `node`.

The drawer becomes sectioned: **Learn** (the five algorithm visualizations), **Challenges** (the new section), and **Settings** pinned at the bottom.

## Goals

- Sectioned drawer: **Learn** (five algorithms), **Challenges** (initially Bubble Sort and Binary Search), **Settings** at the bottom. The drawer still opens on launch, stays open on every item selection, and closes only via the hamburger.
- Challenge page: title, prompt, language tabs (Blood / Python / JavaScript), editable highlighted code panel, Run button, outcome status, and scrollable output panel.
- Custom code editor built on `msalexms/editor` v0.1.3, rendered with the existing `syntax` lexer and warm palette:
  - typing printable text, Enter with auto-indent, Tab/Shift-Tab, Backspace/Delete (word variants with Option)
  - cursor movement by character, word, line, and document; Shift-selection; Home/End
  - selection with mouse click, drag, and Shift-click
  - undo/redo, select all, copy/cut/paste via the system clipboard
  - comment toggle (`Cmd/Ctrl+/`), indent/outdent
  - syntax colours, selection background, thin caret, vertical scrolling
- Per-challenge, per-language editor state kept in memory while the app runs; switching between Learn, Settings, and challenges preserves edits; relaunch resets to starters.
- Run: writes a temp file, executes it with a 3 s timeout, captures stdout/stderr, classifies outcome (`NotRun`, `Passed`, `Failed`, `Error`), deletes the temp file.
- All new pure logic covered by `blood test`; UI verified visually at 1120×720 and 900×600 in light and dark themes.

## Non-goals

- No persistence between launches; no saved files, accounts, network, or result history.
- No step-by-step animation or trace of the learner's own code; the Learn visualizations stay unchanged.
- No execution sandbox: learner code runs with the user's permissions (local, self-authored code). Timeout only kills hung processes.
- No bundled language runtimes: `blood`, `python3`, and `node` must be on `PATH`.
- No multi-cursor, box selection, IME/grapheme-perfect editing, find/replace UI, horizontal scrolling, line numbers, auto-closing brackets, go-to-line, or duplicate/move-line shortcuts (the editor core supports the last two; they are not bound in v1).
- No new challenge languages or user-authored challenge packs.
- No changes to the existing algorithm pages, visualizations, animations, or read-only highlighted code panel.

## Constraints

- Blood 0.0.28; existing deps `ui`, `ui.app`, `ui.tokens`, `syntax`; add `editor` = `Dep { name: "editor", source: .Git { url: "https://github.com/msalexms/blood-editor", tag: "v0.1.3" } }`. The `editor` package is pure Blood, MIT, zero deps; its 39 tests pass under 0.0.28.
- `State` is no longer `Copy`: it owns `Vec<Option<editor.Editor>>` (editors are `Storable`), `output: str`, etc. `Msg` is no longer `Copy` because editor text input carries a `str`. Verified in a scratch package: `ui.app.Runner` compiles and builds with a non-Copy `State` holding `editor.Editor`, and with a non-Copy `Msg` carrying `str`.
- Mutating an editor in a `Vec<Option<editor.Editor>>` uses the take/mutate/put-back pattern:

  ```blood
  let old = std.mem.replace(mut s.editors[slot], .None)
  match move old {
      .Some(ed) => { /* mutate ed */ ; s.editors[slot] = .Some(move ed) }
      .None => ()
  }
  ```

  Reading in `draw` uses `if s.editors[slot] is .Some(ed) { ... }`.
- Services: `main` provides `ui.WindowHost`, `std.sys.SystemProcess`, and `std.sys.SystemFs` (verified `blood check` with all three). Clipboard uses `ui.engine.host_clipboard_read(host)` / `ui.engine.host_clipboard_write(host, text)`; `s.host` is set from `Runner.window_handle(.Main)` after the first turn.
- Functions that call services (`std.sys.Process`, `std.sys.Fs`, `ui.WindowHost`) are invoked from an inline update closure defined inside `main`'s `provide` block, because callback types cannot write `needs`.
- No imports; full namespace paths; no canvas; all UI layout-based.
- Editor geometry constants: mono 12 pt (`ui.Font.sized(12.0, ui.FACE_MONO)`), row height 18 pt, row gap 3 pt (line step 21 pt), character width `v.measure_text("M", mono)`. Clicks map `line = floor(y / 21)`, `col = round(x / char_w)`.
- Work on `main`; commit after each task; every task leaves `blood check`, `blood test`, and `blood build algo_viz.main -o ./algo_viz` green.

## Approaches considered

1. **Editor**
   - Built-in `pkg/ui` editor (`v.editor` + `SharedDocument`): native typing/IME/selection/undo, but one text style so no syntax colours while editing. Rejected because we want the editor itself highlighted.
   - **Custom editor on `msalexms/editor` + existing `syntax` spans (chosen).** `editor` supplies the headless editing model (buffer, cursor/selection, movement, auto-indent, indent/outdent, comment toggle, duplicate/delete/move lines, grouped undo/redo, find primitives, bracket matching). We supply rendering and input on `ui`.
   - Aorta (`aarushvan/aorta`): full VS Code-class editor app, 107 modules, vendored `ui` fork, pinned to Blood 0.0.23. Not a reusable widget; rejected.
   - Survey of bloodpkg.org (2,220 packages) found no drop-in highlighted editor widget for `pkg/ui`; `msalexms/blood-editor` is the best core. `blood-edit`/`hema`/`bleedhix` are standalone terminal editors; `fibrine.richtext` and `vein.richtext` are not `ui` widgets.
2. **Execution**
   - In-house interpreter: rejected (large parser/interpreter even for a subset; not needed once system runtimes are acceptable).
   - Blood compiler only: rejected (challenges support Blood, Python, JavaScript).
   - **Temp file + system runtime (chosen):** `blood run --dev file.blood`, `python3 file.py`, `node file.js`; 3 s timeout via `Command.timeout_ns`; captured output.
   - Synchronous execution in the update closure for v1; Blood compile/run is ~0.6-0.7 s per fresh script, Python/JS much faster; UI pauses briefly.
3. **Challenge tests**
   - Generic typed test table: needs per-language serialization of inputs/outputs; more machinery.
   - **Per-language harness code appended to the learner's code (chosen):** each challenge module provides `starter(lang)` and `harness(lang)`. Harness prints one `ok N` or `FAIL N: expected ..., got ...` line per case and exits 0 only if all pass. App outcome = exit status 0 → `Passed`, nonzero → `Failed`; I/O/timeout/runner errors → `Error`. Flexible for any algorithm and language.
4. **Menu**
   - **Sectioned list in the existing drawer (chosen):** heading rows "Learn" and "Challenges" inside the same drawer body; Settings stays pinned bottom.
   - Separate top-level navigation: larger restructure; rejected.

## Architecture

| File | Responsibility |
|---|---|
| `challenges/registry.blood` | `ChallengeSpec`, `all() -> [ChallengeSpec; 2]` (namespace `algo_viz.challenges`) |
| `challenges/bubble_sort.blood` | Bubble Sort `starter(lang)` / `harness(lang)` |
| `challenges/binary_search.blood` | Binary Search `starter(lang)` / `harness(lang)` |
| `shell/code_runner.blood` | `Outcome`, `RunResult`, pure helpers, `run_code`, `run_current` |
| `shell/editor_ops.blood` | `EditorInput`, editor slot/state helpers, `editor_input`, `editor_input_host`, `line_col_to_offset` |
| `shell/editor_panel.blood` | Highlighted editor widget (tabs + scroll + input handler + rendering) |
| `shell/challenge_page.blood` | Challenge layout: title, prompt, editor panel, Run + result panel |
| `shell/menu.blood` | Sectioned drawer (Learn / Challenges / Settings) and active states |
| `main.blood` | `Page`, `State`, `Msg`, `apply`, `main` provides/update closure |
| `package.blood` / `package.lock` | Add `editor` git dep v0.1.3 |
| `README.md` | Mention challenges, editor, and system runtimes |

## State, page, and messages

```blood
@derive(Copy, Eq)
pub enum Page { Learn, Settings, Challenge(u64) }

pub enum Msg {
    Open
    Close
    Select(u64)                     // learn algorithm
    Challenge(u64)                  // open challenge
    Settings
    SetTheme(ui.tokens.Theme)
    SetLang(algo_viz.algos.Lang)
    SetSpeed(f32)
    TogglePlay
    ToggleLoop
    Tick
    Run
    EditorInput(algo_viz.shell.EditorInput)
}

pub struct State {
    open: bool = true
    page: Page = .Learn
    algo: u64 = 0
    lang: algo_viz.algos.Lang = .Blood
    theme: ui.tokens.Theme = .Light
    speed: f32 = 1.0
    step: u64 = 0
    playing: bool = true
    looping: bool = false
    editors: Vec<Option<editor.Editor>> = []
    dragging: bool = false
    outcome: algo_viz.shell.Outcome = .NotRun
    output: str = ""
    host: u64 = 0
}
```

`apply(mut s: State, move msg: Msg)` semantics:
- `Open` / `Close`: drawer boolean only.
- `Select(i)`: if `i < algos::all().len()`: `page = .Learn`, `algo = i`, `step = 0`, `playing = true`. Invalid index changes nothing.
- `Challenge(i)`: if `i < challenges::all().len()`: `page = .Challenge(i)`, `ensure_challenge(mut s, i)` (initialize missing editors for the three languages from starters), `outcome = .NotRun`, `output = ""`, `dragging = false`. Invalid index changes nothing.
- `Settings`: `page = .Settings`, `dragging = false`.
- `SetLang(l)`: `lang = l`; if on a challenge page, reset `outcome = .NotRun`, `output = ""`, `dragging = false`, and ensure that language's editor slot exists. On Learn, only the read-only code switches.
- `SetTheme`, `SetSpeed`, `TogglePlay`, `ToggleLoop`: unchanged.
- `Tick`: advances animation only when `s.page is .Learn && s.playing`; unchanged stop/loop rules.
- `EditorInput(input)`: delegates to `algo_viz.shell.editor_input(mut s, move input)` (no-op outside challenge pages/missing slots).
- `Run`: ignored by `apply`; handled in the `main` update closure (calls `run_current`).

`main` changes:
- `provide { ui.WindowHost, std.sys.SystemProcess, std.sys.SystemFs }`.
- After the first `r.next`, set `s.host = r.window_handle(.Main)`.
- Use an inline update closure inside the `provide` block:
  - `Msg.Run` → `algo_viz.shell.run_current(mut s)`
  - `Msg.EditorInput(input)` → `algo_viz.shell.editor_input_host(mut s, move input)`
  - everything else → `algo_viz.apply(mut s, move msg)`
- Because closures cannot be stored in a `let` variable unless they are plain function pointers, write the inline closure directly at both `r.next` call sites; do not keep a bare `fn on`.
- `shell` and `draw` stay plain functions; `draw` dispatches on `s.page` (`Settings` → `settings_page`, `Challenge(i)` → `challenge_page`, else `algo_page`).

## Editor

### Core interfaces (`shell/editor_ops.blood`, namespace `algo_viz.shell`)

```blood
pub enum EditorInput {
    Text(str)
    Key(ui.KeyIn, ui.Mods)
    Down { line: u64, col: u64, shift: bool }
    Drag { line: u64, col: u64 }
    Up
    Blur
    DeleteSelection
}

pub fn lang_index(l: algo_viz.algos.Lang) -> u64         // Blood 0, Python 1, JavaScript 2
pub fn slot_index(challenge: u64, l: algo_viz.algos.Lang) -> u64   // challenge * 3 + lang_index(l)
pub fn ensure_challenge(mut s: algo_viz.State, challenge: u64)
pub fn line_col_to_offset(text: str, line: u64, col: u64) -> u64   // 0-based line/char column, clamped
pub fn comment_prefix(l: algo_viz.algos.Lang) -> str     // "//" Blood/JS, "#" Python
pub fn editor_lines(text: str) -> Vec<str>               // preserves a final empty line after "\n"
pub fn current_editor_text(s: algo_viz.State) -> str     // "" when none
pub fn selected_text(s: algo_viz.State) -> str           // "" when none
pub fn editor_input(mut s: algo_viz.State, input: algo_viz.shell.EditorInput)
pub fn editor_input_host(mut s: algo_viz.State, input: algo_viz.shell.EditorInput) needs { ui.WindowHost }
```

- `ensure_challenge` grows `s.editors` with `.None` until `slot_index(challenge, .JavaScript)` exists, then fills any missing slot with `editor.Editor.new((spec.starter)(lang), editor.Config.default())`; never overwrites an existing editor. Requires a valid challenge index.
- `editor_lines("")` → `[""]`; `editor_lines("a\n")` → `["a", ""]`; matches `std.text.lines` otherwise.
- `line_col_to_offset` clamps line past end to `text.len()`, clamps column to that line's character count, rounds to UTF-8 boundaries.

### Input semantics (`editor_input`)

Only acts when `s.page is .Challenge(i)` and the slot for `(i, s.lang)` exists. Reads/writes the slot with the take/put-back pattern.
- `Text(t)`: `Editor.insert(t)`.
- `Key(key, mods)`: `editor_key` dispatch:

| Key | Plain | Shift | Option/Alt | Cmd/Ctrl |
|---|---|---|---|---|
| Left / Right | move char | extend char | move word / extend | line start/end |
| Up / Down | move line | extend line | move line | doc start/end |
| Home / End | line start/end | extend | — | doc start/end |
| Backspace / Delete | delete char | delete char | delete word left/right | — |
| Enter | `Editor.newline()` | same | same | — |
| Tab | `Editor.indent()` (`outdent` with Shift) | | | |
| Space | insert `" "` | | | |
| `Char { ch }` | — | — | — | `a` select all, `z` undo (`Shift+z` redo), `/` toggle comment with `comment_prefix(lang)`; `c`/`x`/`v` handled by `editor_input_host` |

Named keys not listed are ignored. Printable text normally arrives as `Text`; unmodified `Char` keys are ignored to avoid double insertion.
- `Down { line, col, shift }`: offset = `line_col_to_offset(text, line, col)`; if Shift → `Editor.select(Editor.anchor(), offset)`, else `Editor.set_cursor(offset)`; sets `s.dragging = true`.
- `Drag { line, col }`: if `s.dragging` → `Editor.select(Editor.anchor(), offset)`.
- `Up` / `Blur`: `s.dragging = false`.
- `DeleteSelection`: if selection non-empty → `Editor.backspace()` (deletes selection).
- `editor_input_host`: intercepts Cmd/Ctrl+C/X/V on `Char { ch }` (`c`=99, `x`=120, `v`=118): copy/cut write `selected_text` to `ui.engine.host_clipboard_write(s.host, text)` when non-empty (cut then `DeleteSelection`); paste reads `ui.engine.host_clipboard_read(s.host)` and inserts the text; all other inputs delegate to `editor_input`.

Tests for editor ops use `State {}`, `apply(Msg.Challenge(0))`, then `editor_input` and `current_editor_text`/`selected_text`/`line_col_to_offset` (no host services needed).

### Rendering and input (`shell/editor_panel.blood`)

`pub fn editor_panel(s: algo_viz.State, mut v: ui.View<algo_viz.Msg>)` draws:
- Language tabs (same labels/active index as `code_panel`; `Msg.SetLang`).
- Themed surface box (background `p.surface`, 1 pt `p.line` border, 8 pt radius) containing `v.scroll("editor-scroll", pad 16)` and a lines column (`gap: 3.0`, width Fill, height Hug).
- The lines column carries `v.on_input` and is the editor's focusable input node (nodes with `on_input` gain focus when clicked). Only clicks on the rendered lines column hit this node; clicks in the 16 pt padding or in empty space below the last rendered line do not focus the editor or move the caret (v1 limitation).
  - capture `char_w = v.measure_text("M", mono)`, `line_count`, `dragging = s.dragging` at draw time
  - `Text { text }` → `.Send(algo_viz.Msg.EditorInput(.Text(text)))`
  - `Key { key, .. }` → `.Send(algo_viz.Msg.EditorInput(.Key(key, e.mods)))`
  - `Down { button, .. }` when `button is .Left` → compute line/col from `e.x/e.y` with constants above (clamped to last line), `.Send(.Down { line, col, shift: e.mods.shift })`; other buttons `.Pass`
  - `Move` while dragging → `.Send(.Drag { line, col })`
  - `Up { .. }` → `.Send(.Up)`; `Blur` → `.Send(.Blur)`
  - everything else (wheel, modifiers, focus, IME composing) → `.Pass` so scrolling still works
- Per line `i`:
  - syntax spans from `syntax.start(lang_hint(s.lang))` + `syntax.lex_line`, same colours as `code_panel` (`tone_color`)
  - each line is a fixed-height 18 pt `stack` containing a text row (`align: .Center`, `gap: 0`) of `v.text_box` segments with fixed measured widths
  - selection: `Editor.selection()` byte range mapped to each line; segments inside the selection get `bg: .Some(p.brick_soft)`
  - caret: on the cursor's line, an overlay row (after the text row inside the stack) with a spacer of width `measure_text(prefix_before_cursor, mono)` and a 1.5 pt wide, 14 pt tall rect filled with `p.brick`; empty lines render `" "` and still show the caret
  - blank lines use `" "` with `p.ink`; lines clip at the panel edge (no horizontal scroll)
- No blinking caret; no line numbers; vertical scroll only.

## Execution runner

`shell/code_runner.blood` (namespace `algo_viz.shell`):

```blood
@derive(Copy, Eq)
pub enum Outcome { NotRun, Passed, Failed, Error }

pub struct RunResult {
    pub outcome: Outcome
    pub output: str
}

pub fn program_for(l: algo_viz.algos.Lang) -> str        // "blood" / "python3" / "node"
pub fn args_for(l: algo_viz.algos.Lang, path: str) -> Vec<str>  // blood: ["run","--dev",path]; others: [path]
pub fn extension_for(l: algo_viz.algos.Lang) -> str      // "blood" / "py" / "js"
pub fn temp_path(l: algo_viz.algos.Lang, stamp: u64) -> str  // "/tmp/algo_viz_challenge_${stamp}.${ext}"
pub fn source_with_harness(code: str, harness: str) -> str  // "${code}\n${harness}"
pub fn combine_output(stdout: str, stderr: str) -> str   // stdout, then stderr separated by "\n" when both non-empty
pub fn timeout_output(stdout: str, stderr: str) -> str   // "Timed out after 3 seconds", plus "\n" + combined output when non-empty
pub fn run_code(l: algo_viz.algos.Lang, code: str, harness: str) -> RunResult
    needs { std.sys.Process, std.sys.Fs }
pub fn run_current(mut s: algo_viz.State)
    needs { std.sys.Process, std.sys.Fs }
```

`run_code`:
1. `path = temp_path(lang, std.perf.now_ns())`.
2. `std.sys.write_text(path, source_with_harness(code, harness))`; on failure return `.Error` with the `IoError` text. (`str` failure formatting via `"$e"` / interpolation.)
3. Build `std.sys.command(program_for(lang))`, push `args_for`, set `cwd = "/tmp"`, `timeout_ns = 3_000_000_000u64`; streams stay `Capture`.
4. `std.sys.Process.run_status(cmd)`:
   - I/O failure → return `.Error` with `output = "Could not run ${program}: ${error}"`.
   - `output.timed_out` → return `.Error` with `output = timeout_output(output.stdout, output.stderr)`.
   - status `.Code { code: 0 }` → outcome `.Passed`; any other status → outcome `.Failed`.
5. For non-error runs, `output = combine_output(output.stdout, output.stderr)`; if empty, use `"No output."`.
6. Best-effort `std.sys.Fs.remove(path)` (ignore failure); return `RunResult`.

Error outputs are never replaced by `"No output."` or by captured output alone:
- write failure → `.Error`, `output = "Could not write temp file: ${error}"`
- launch failure → `.Error`, `output = "Could not run ${program}: ${error}"`
- timeout → `.Error`, `output = timeout_output(stdout, stderr)` (`"Timed out after 3 seconds"`, or that line followed by `"\n"` and `combine_output` when output was captured)

`run_current` is called for `Msg.Run`: reads the current challenge spec, current editor text (`current_editor_text`), and `(spec.harness)(s.lang)`; calls `run_code`; stores `s.outcome` and `s.output`. Requires a challenge page and an existing editor slot; no-op otherwise.

Synchronous v1: Run blocks the UI for the duration (Blood ~0.6–0.7 s fresh; Python/JS faster). Output is combined stdout then stderr; harness protocol is the source of per-case detail.

## Challenge page

`shell/challenge_page.blood`:

```
v.col("challenge-page", gap 12, Fill) {
  title   (22 pt semibold, p.ink)
  prompt  (13 pt regular, p.muted; wraps)
  v.row("split", Fill, gap 20) {
    editor_panel(s, mut v)                      // Fill left
    output panel (Fill right; surface, 1pt p.line, radius 8, pad 18, gap 12) {
      ui.kit.button("run", "Run", Primary/Md, Msg.Run)
      status line:
        NotRun → "Run your code to check the tests." (p.muted)
        Passed → "All tests passed" (p.olive)
        Failed → "Tests failed" (p.brick)
        Error  → "Could not run" (p.brick)
      v.scroll("result-scroll", Fill) of output lines (12 pt mono, p.ink);
        when NotRun/empty, show a single muted placeholder line
    }
  }
}
```

Language tabs live in `editor_panel`. Run uses the current editor text for the current challenge and language.

## Menu (sectioned)

`shell/menu.blood`: inside the existing drawer body after the "Menu" title, the nav column becomes:

```
section heading "Learn"      (11 pt semibold, t.muted, left pad 12)
algorithm items 0..5         (existing drawer_item; active when page is Learn and algo == i)
section heading "Challenges" (same style; top gap before it)
challenge items 0..2         (drawer_item, key "challenge-${i}", Msg.Challenge(i);
                              active when page is Challenge(i))
spacer Fill
divider
Settings item                (active when page is Settings)
```

Existing drawer behavior stays: opens on launch, slides/pushes the page, item text left-aligned, selections keep it open, only the hamburger toggles it. `draw` shows `challenge_page` when `s.page is .Challenge(i)`, `settings_page` when `.Settings`, else `algo_page`.

## Initial challenges

### Bubble Sort (`challenges/bubble_sort.blood`)

Prompt: "Write `bubble_sort` so it sorts the array in ascending order. Choose a language tab and press Run to check the tests."

Starters:
- Blood:
  ```blood
  pub fn bubble_sort(mut a: [i64]) {
      // Write your code here
  }
  ```
- Python:
  ```python
  def bubble_sort(a):
      # Write your code here
      return a
  ```
- JavaScript:
  ```javascript
  function bubbleSort(a) {
    // Write your code here
    return a;
  }
  ```

Test cases (each harness checks all and prints `ok N` / `FAIL N: expected ..., got ...`):
1. `[7, 3, 9, 1, 5, 8, 2, 6]` → `[1, 2, 3, 5, 6, 7, 8, 9]`
2. `[3, 1, 2]` → `[1, 2, 3]`
3. `[1, 2, 3]` → `[1, 2, 3]`
4. `[2, 2, 1]` → `[1, 2, 2]`

Harness protocol: Blood appends a `pub fn main() -> u8` that `provide { std.sys.Host }` (or `std.sys.Stdio`) prints results with `eprintln` and returns 0 only if all pass; Python prints and `sys.exit(0/1)`; JavaScript prints and `process.exit(0/1)`. Names follow existing snippets: Blood `bubble_sort(mut a: [i64])` mutates in place; Python/JS return the sorted array.

### Binary Search (`challenges/binary_search.blood`)

Prompt: "Write `binary_search(a, target)` that returns the index of `target` in the sorted array `a`, or -1 when it is not present. Choose a language tab and press Run to check the tests."

Starters:
- Blood:
  ```blood
  pub fn binary_search(a: [i64], t: i64) -> i64 {
      // Write your code here
      -1
  }
  ```
- Python:
  ```python
  def binary_search(a, target):
      # Write your code here
      return -1
  ```
- JavaScript:
  ```javascript
  function binarySearch(a, target) {
    // Write your code here
    return -1;
  }
  ```

Test cases:
1. `[1, 3, 5, 7, 9, 11, 13, 15]`, target `13` → `6`
2. same array, target `1` → `0`
3. same array, target `9` → `4`
4. same array, target `16` → `-1`

Registry:
```blood
pub struct ChallengeSpec {
    pub title: str
    pub prompt: str
    pub starter: fn(algo_viz.algos.Lang) -> str
    pub harness: fn(algo_viz.algos.Lang) -> str
}
pub fn all() -> [ChallengeSpec; 2]
```

## Testing

Unit tests (inline `test` blocks, run by `blood test`):
- `challenges/registry.blood`: two specs; titles/prompts non-empty and distinct; for every language, starter and harness non-empty; harnesses differ across languages.
- `shell/code_runner.blood`: `program_for`, `extension_for`, `args_for`, `temp_path`, `source_with_harness`, `combine_output`, `timeout_output` exact values; `run_code(.Python, ...)` Passed for a passing harness, Failed for a failing harness, Failed with stderr for a syntax error, Passed with `"No output."` for a silent script (run with `provide { std.sys.SystemProcess, std.sys.SystemFs }`).
- `shell/editor_ops.blood`: `lang_index`/`slot_index`; `line_col_to_offset` (empty, across lines, clamping, end-of-line); `editor_lines` (empty, trailing newline, multi-line); `ensure_challenge` initializes three starters and preserves existing edits; typing, backspace, delete, Enter/auto-indent, Tab/Shift-Tab, arrows/Shift-selection, Home/End, undo/redo, comment toggle, select-all via `editor_input`; `Down`/`Drag`/`Up` selection; `DeleteSelection`; `selected_text`.
- `main.blood`: existing state tests updated for `Page` (`Learn`/`Settings`/`Challenge`), `Msg.Challenge` initializes editors and sets `NotRun`, `SetLang` resets run state on challenge pages, `Tick` only advances on `Learn`, drawer open/close rules unchanged. Editor input goes through `apply` and mutates the right challenge×language editor.
- Integration test in `shell/code_runner.blood` (or `main.blood`): for both challenges × all three languages, `run_code(lang, reference_solution, harness)` → `.Passed`; starter → `.Failed` (at least one case). Reference solutions are test-only constants mirroring the Learn snippets. Runs real `blood`/`python3`/`node`; keep timeout 3 s.

Visual/manual checks (scratch copy or running app):
- Drawer sections at 1120×720 and 900×600 in light/dark; Settings pinned; active states correct for Learn/Challenge/Settings.
- Challenge page layout; typing and navigation; syntax colours; selection highlight and caret; Undo/Redo; comment toggle; copy/paste; clicking/selecting with mouse; language tab switching preserves per-language edits and resets output.
- Run with starter (failed tests + output), then a correct solution (Passed + per-case `ok` lines) for Blood, Python, and JavaScript; compile error output shown; missing runtime or timeout shows `.Error`.
- Read-only Learn code panel and animations unchanged.

Verification commands: `blood check`, `blood test`, `blood build algo_viz.main -o ./algo_viz`.

## Risks and limits

- **Synchronous Run blocks the UI** for up to the 3 s timeout (Blood ~0.6–0.7 s typical). Acceptable for v1; moving to background spawn/polling is future work.
- **No sandbox:** learner code runs with user permissions. Fine for locally authored code; sharing challenge packs later would require isolation.
- **Runtimes must be installed and on PATH:** `blood`, `python3`, `node` (confirmed present on this machine). Finder-launched apps can have a minimal PATH; fallback path lookup is future work.
- **Clicking the editor surface:** only clicks on the rendered lines column focus/position the caret; clicks in the 16 pt padding or the blank area below the last line do nothing in v1.
- **Editor limitations:** ASCII-focused custom key/clipboard layer; `editor` counts Unicode scalar values (not grapheme clusters); no IME composition handling (`Composing` passes through); no auto-pairing; no horizontal scroll (long lines clip); no auto-scroll-to-caret; no blinking caret; no line numbers; no find/replace UI; no duplicate/move-line keybindings.
- **Clipboard requires focused window handle:** `s.host` is 0 until after the first runner turn; copy/paste before that is a no-op (practically impossible for a user).
- **Temp files:** uniqueness from `std.perf.now_ns()`; best-effort cleanup; leftovers possible if the app is force-killed mid-run.
- **Output volume:** captured stdout/stderr is shown in a scrollable panel; extremely large output is held in memory (no cap in v1).
- **Harness duplication:** each challenge ships harnesses per language; harness tests with reference solutions catch drift.
