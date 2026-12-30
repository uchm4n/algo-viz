# Challenges & Highlighted Code Editor Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a sectioned challenges experience to the algorithm visualizer: a custom syntax-highlighted code editor (built on `msalexms/editor` + the existing `syntax` lexer) where a learner edits starter code in Blood, Python, or JavaScript, presses Run, and sees tests pass/fail with captured compiler/runtime output from the system-installed runtimes.

**Architecture:** Challenge content lives in `challenges/` as a two-entry registry of `ChallengeSpec` (title, prompt, per-language starter + harness). `shell/code_runner.blood` writes a temp file and runs it via `std.sys.Process`. `shell/editor_ops.blood` owns per-challenge×language `editor.Editor` state and input semantics; `shell/editor_panel.blood` renders it with `syntax` spans, selection, caret, and an `on_input` handler. `main.blood` gains a `Page` enum, a non-`Copy` `State` owning editors/results, and an inline update closure inside `provide { ui.WindowHost, std.sys.SystemProcess, std.sys.SystemFs }`. The drawer becomes sectioned: Learn / Challenges / Settings.

**Tech Stack:** Blood 0.0.28, `ui`, `ui.app`, `ui.tokens`, `syntax`, `editor` (Git `msalexms/blood-editor` v0.1.3), `std.sys.Process` / `std.sys.Fs`, system `blood` / `python3` / `node`.

**Spec:** `docs/superpowers/specs/2026-12-31-challenges-code-editor-design.md`

## Global Constraints

- Package `algo_viz`, Blood 0.0.28; deps are `ui`, `ui.app`, `ui.tokens`, `syntax`, and new `editor` (`Dep { name: "editor", source: .Git { url: "https://github.com/msalexms/blood-editor", tag: "v0.1.3" } }`). Do not add other dependencies.
- Git: work on `main` in this checkout; never create git worktrees unless explicitly asked. Commit after each task. Every task leaves `blood check`, `blood test`, and `blood build algo_viz.main -o ./algo_viz` green.
- No imports: call across namespaces with full paths (`algo_viz.shell.palette`, `algo_viz.challenges.all`, `syntax.start`). Namespace `algo_viz.shell` is used by all `shell/*.blood` files; challenge modules are `algo_viz.challenges` and `algo_viz.challenges.<name>`.
- `State` is not `Copy`; it owns `Vec<Option<editor.Editor>>`, `output: str`, etc. `Msg` is not `Copy` (contains `str` via `EditorInput.Text`). Both must remain `Storable` for `ui.app.Runner`.
- Mutating an editor slot: `let old = std.mem.replace(mut s.editors[slot], .None); match move old { .Some(ed) => { ...; s.editors[slot] = .Some(move ed) }, .None => () }`. Reading in draw: `if s.editors[slot] is .Some(ed) { ... }`.
- `main` provides `ui.WindowHost`, `std.sys.SystemProcess`, `std.sys.SystemFs`. Calls needing those services happen only inside the inline update closure in `main`.
- Editor constants: mono 12 pt, row height 18 pt, row gap 3 pt (line step 21 pt), char width `v.measure_text("M", mono)`. No canvas.
- Drawer: open on launch; item selections never close it; only the hamburger toggles it; Settings stays pinned at the bottom; item labels stay left-aligned.
- Timeout for every child process: `3_000_000_000u64` ns. Temp files live in `/tmp` and are removed best-effort.
- Existing Learn pages, read-only syntax-highlighted code panel, animations, play/pause, loop, theme, and settings behavior must not change (except `Page` routing replacing the `settings` boolean).

## Review Focus

- **Editor mouse/click mapping at 900×600 with the drawer open:** long lines clip at the panel edge; clicks beyond a line's end clamp to that line's end; clicking the empty last line after a trailing newline places the caret there. Tested in Task 3 (`line_col_to_offset`, `editor_lines`) and visually in Task 4.
- **Text boundaries and deletion:** backspace/delete at offset 0 or end of text must not panic; inserting text containing `\n` works; multi-line paste/insert keeps selection valid. Tested in Task 3.
- **Challenge/language switching with edits:** switching language keeps the other language's edits; switching challenge keeps per-challenge editors; outcome/output reset on selection and language switch; Run reads only the current challenge×language editor. Tested in Task 3 and Task 5.
- **Runner failure modes:** missing runtime (`IoError`), timeout (`timed_out`), non-zero compile/runtime error, empty output, and passing/failing harnesses all produce the right `Outcome` with non-empty output and no crash. Tested in Task 2 and Task 5.
- **Focus routing:** clicking the editor focuses it and delivers `Text`/`Key`/`Down`/`Move`/`Up`/`Blur`; clicking tabs/Run/drawer removes focus so typing does not leak into the editor. Tested in Task 4 (`editor_input_host` delegation) and visually; Task 4's `on_input` returns `.Pass` for wheel so scrolling still works.

---

### Task 1: Challenge registry, starters, and harnesses

**Files:**
- Create: `challenges/registry.blood` (`namespace algo_viz.challenges`)
- Create: `challenges/bubble_sort.blood` (`namespace algo_viz.challenges.bubble_sort`)
- Create: `challenges/binary_search.blood` (`namespace algo_viz.challenges.binary_search`)

**Interfaces:**
- Consumes: `algo_viz.algos.Lang` (`.Blood`, `.Python`, `.JavaScript`).
- Produces:
  - `algo_viz.challenges.ChallengeSpec { title: str, prompt: str, starter: fn(algo_viz.algos.Lang) -> str, harness: fn(algo_viz.algos.Lang) -> str }`
  - `algo_viz.challenges.all() -> [ChallengeSpec; 2]`
  - `algo_viz.challenges.bubble_sort.starter(lang) -> str`, `.harness(lang) -> str`
  - `algo_viz.challenges.binary_search.starter(lang) -> str`, `.harness(lang) -> str`

- [ ] **Step 1: Write the failing registry test**

Create `challenges/registry.blood` with only the namespace and this test:

```blood
namespace algo_viz.challenges

test "challenge registry exposes two challenges" {
    let cs = algo_viz.challenges.all()
    assert cs.len() == 2u64
    assert cs[0].title == "Bubble Sort"
    assert cs[1].title == "Binary Search"
    for i in 0..cs.len() {
        assert cs[i].prompt.len() > 0u64
        let b = (cs[i].starter)(.Blood)
        let p = (cs[i].starter)(.Python)
        let j = (cs[i].starter)(.JavaScript)
        assert b.len() > 0u64 && p.len() > 0u64 && j.len() > 0u64
        assert b != p && b != j && p != j
        let hb = (cs[i].harness)(.Blood)
        let hp = (cs[i].harness)(.Python)
        let hj = (cs[i].harness)(.JavaScript)
        assert hb.len() > 0u64 && hp.len() > 0u64 && hj.len() > 0u64
        assert hb != hp && hb != hj && hp != hj
        assert hb.contains("FAIL") && hp.contains("FAIL") && hj.contains("FAIL")
    }
}
```

- [ ] **Step 2: Run `blood test` to verify failure**

Run: `blood test`
Expected: refuses/fails naming `challenge registry exposes two challenges` with unknown `all` / missing starter modules.

- [ ] **Step 3: Implement the two challenge modules per the spec's "Initial challenges" section**

Create `challenges/bubble_sort.blood`:
- `pub fn starter(lang) -> str` returns the three starters from the spec (Blood `pub fn bubble_sort(mut a: [i64])` with placeholder comment; Python `def bubble_sort(a)` with `return a`; JavaScript `function bubbleSort(a)` with `return a;`).
- `pub fn harness(lang) -> str` returns, for each language, code appended after the learner's code that runs the four test cases from the spec (`[7,3,9,1,5,8,2,6]`, `[3,1,2]`, `[1,2,3]`, `[2,2,1]`), prints one line per case `ok N` or `FAIL N` to stdout/stderr, and exits 0 only if all pass, else 1. Blood harness: helper `fn check(mut passed: u64, n: u64, got: [i64], want: [i64]) -> u64 needs { std.sys.Stdio }`, a `pub fn main() -> u8` with `provide { std.sys.Host }`, comparing arrays elementwise; Python harness uses `print(...)` + `sys.exit`; JavaScript uses `console.log(...)` + `process.exit`.

Create `challenges/binary_search.blood` the same way for the spec's four cases on `[1, 3, 5, 7, 9, 11, 13, 15]` with targets `13` (→6), `1` (→0), `9` (→4), `16` (→-1); Blood/Python/JS harness prints `ok N` / `FAIL N` and exits 0/1.

Create `challenges/registry.blood` with `ChallengeSpec`, and:

```blood
pub fn all() -> [ChallengeSpec; 2] {
    [
        ChallengeSpec {
            title: "Bubble Sort"
            prompt: "Write bubble_sort so it sorts the array in ascending order. Choose a language tab and press Run to check the tests."
            starter: algo_viz.challenges.bubble_sort.starter
            harness: algo_viz.challenges.bubble_sort.harness
        }
        ChallengeSpec {
            title: "Binary Search"
            prompt: "Write binary_search(a, target) that returns the index of target in the sorted array a, or -1 when it is not present. Choose a language tab and press Run to check the tests."
            starter: algo_viz.challenges.binary_search.starter
            harness: algo_viz.challenges.binary_search.harness
        }
    ]
}
```

Each challenge module keeps its own small tests: all three starters/harnesses non-empty and pairwise different; starter contains the expected function name (`bubble_sort`/`bubbleSort`, `binary_search`/`binarySearch`); each harness contains `"ok"` and `"FAIL"`.

- [ ] **Step 4: Run `blood test` to verify green**

Run: `blood test`
Expected: all tests pass, including `challenge registry exposes two challenges`.

- [ ] **Step 5: Commit**

```bash
git add challenges
git commit -m "feat: add challenge registry, starters and test harnesses"
```

---

### Task 2: Code runner (temp file + system runtimes)

**Files:**
- Create: `shell/code_runner.blood` (`namespace algo_viz.shell`)
- Modify: `main.blood` (`provide` list in `main`)

**Interfaces:**
- Consumes: `algo_viz.algos.Lang`.
- Produces:
  - `@derive(Copy, Eq) pub enum algo_viz.shell.Outcome { NotRun, Passed, Failed, Error }`
  - `pub struct algo_viz.shell.RunResult { pub outcome: Outcome, pub output: str }`
  - `pub fn algo_viz.shell.program_for(l: algo_viz.algos.Lang) -> str`
  - `pub fn algo_viz.shell.extension_for(l: algo_viz.algos.Lang) -> str`
  - `pub fn algo_viz.shell.args_for(l: algo_viz.algos.Lang, path: str) -> Vec<str>`
  - `pub fn algo_viz.shell.temp_path(l: algo_viz.algos.Lang, stamp: u64) -> str`
  - `pub fn algo_viz.shell.source_with_harness(code: str, harness: str) -> str`
  - `pub fn algo_viz.shell.combine_output(stdout: str, stderr: str) -> str`
  - `pub fn algo_viz.shell.timeout_output(stdout: str, stderr: str) -> str` — `"Timed out after 3 seconds"`, plus `"\n"` and `combine_output` when captured output is non-empty
  - `pub fn algo_viz.shell.run_code(l: algo_viz.algos.Lang, code: str, harness: str) -> RunResult needs { std.sys.Process, std.sys.Fs }`

- [ ] **Step 1: Write failing tests in `shell/code_runner.blood`**

Create the file with namespace `algo_viz.shell` and tests:

```blood
test "runner helpers build commands and paths" {
    assert program_for(.Blood) == "blood"
    assert program_for(.Python) == "python3"
    assert program_for(.JavaScript) == "node"
    assert extension_for(.Blood) == "blood"
    assert extension_for(.Python) == "py"
    assert extension_for(.JavaScript) == "js"
    assert temp_path(.Python, 42u64) == "/tmp/algo_viz_challenge_42.py"
    assert temp_path(.Blood, 7u64) == "/tmp/algo_viz_challenge_7.blood"
    let a = args_for(.Blood, "/tmp/x.blood")
    assert a.len() == 3u64 && a[0] == "run" && a[1] == "--dev" && a[2] == "/tmp/x.blood"
    let p = args_for(.Python, "/tmp/x.py")
    assert p.len() == 1u64 && p[0] == "/tmp/x.py"
    let j = args_for(.JavaScript, "/tmp/x.js")
    assert j.len() == 1u64 && j[0] == "/tmp/x.js"
    assert source_with_harness("a", "b") == "a\nb"
    assert combine_output("out", "") == "out"
    assert combine_output("", "err") == "err"
    assert combine_output("out", "err") == "out\nerr"
    assert combine_output("", "") == ""
    assert timeout_output("", "") == "Timed out after 3 seconds"
    assert timeout_output("out", "err") == "Timed out after 3 seconds\nout\nerr"
}

const PY_OK_CODE: str = r#"def f(x):
    return x + 1
"#
const PY_OK_HARNESS: str = r#"import sys
if f(1) == 2:
    print('ok 1')
    sys.exit(0)
print('FAIL 1')
sys.exit(1)
"#

test "python runner reports pass, fail, and errors" {
    provide { std.sys.SystemProcess, std.sys.SystemFs } {
        let passed = run_code(.Python, PY_OK_CODE, PY_OK_HARNESS)
        assert passed.outcome is .Passed
        assert passed.output.contains("ok 1")
        let bad = run_code(.Python, "def f(x):\n    return x\n", PY_OK_HARNESS)
        assert bad.outcome is .Failed
        assert bad.output.contains("FAIL 1")
        let broken = run_code(.Python, "def f(:\n", PY_OK_HARNESS)
        assert broken.outcome is .Failed
        assert broken.output.len() > 0u64
        let silent = run_code(.Python, "x = 1\n", "")
        assert silent.outcome is .Passed && silent.output == "No output."
    }
}
```

(`\.Python` / `.Python` type-infers from `run_code`'s parameter; if the compiler wants a type annotation, set `let lang: algo_viz.algos.Lang = .Python`.)

- [ ] **Step 2: Run `blood test` to verify failure**

Run: `blood test`
Expected: fails naming `runner helpers build commands and paths` (missing `program_for` etc.).

- [ ] **Step 3: Implement `shell/code_runner.blood`**

- `program_for`: `"blood"` / `"python3"` / `"node"`.
- `extension_for`: `"blood"` / `"py"` / `"js"`.
- `args_for`: Blood `["run", "--dev", path]`; Python/JS `[path]`.
- `temp_path`: `"/tmp/algo_viz_challenge_${stamp}.${extension_for(l)}"`.
- `source_with_harness`: `"${code}\n${harness}"`.
- `combine_output`: stdout if stderr empty; stderr if stdout empty; `"${stdout}\n${stderr}"` when both non-empty.
- `timeout_output`: `"Timed out after 3 seconds"` when both streams are empty; otherwise `"Timed out after 3 seconds\n${combine_output(stdout, stderr)}"`.
- `run_code`:
  1. `let path = temp_path(lang, std.perf.now_ns())`.
  2. `try { std.sys.write_text(path, source_with_harness(code, harness))? }` catch → return `RunResult { outcome: .Error, output: "Could not write temp file: ${e}" }`.
  3. Build `let cmd = std.sys.command(program_for(lang))`; for each arg in `args_for(lang, path)` push into `cmd.args`; set `cmd.cwd = "/tmp"` and `cmd.timeout_ns = 3_000_000_000u64`.
  4. `try { std.sys.Process.run_status(cmd)? }` catch → return `RunResult { outcome: .Error, output: "Could not run ${program_for(lang)}: ${e}" }`.
  5. If `output.timed_out` → return `RunResult { outcome: .Error, output: timeout_output(output.stdout, output.stderr) }` (after best-effort remove).
  6. Otherwise `let text = combine_output(output.stdout, output.stderr)`; if `text == ""` set `text = "No output."`; outcome `.Passed` when status is `.Code { code: 0 }`, `.Failed` for any other status.
  7. Best-effort `let _ = try { std.sys.Fs.remove(path)? } catch { _ => () }` before every return after the file was written; return result. Error paths never get `"No output."` substituted.

- [ ] **Step 4: Modify `main.blood`'s `provide` list**

Change `provide { ui.WindowHost }` to `provide { ui.WindowHost, std.sys.SystemProcess, std.sys.SystemFs }`. Do not change the `on` function yet.

- [ ] **Step 5: Run verification**

Run: `blood check && blood test && blood build algo_viz.main -o ./algo_viz`
Expected: all pass; the Python runner test executes `python3` and passes.

- [ ] **Step 6: Commit**

```bash
git add shell/code_runner.blood main.blood
git commit -m "feat: run challenge code via system runtimes in temp files"
```

---

### Task 3: Challenge state, editor operations, sectioned menu, challenge page shell

**Files:**
- Modify: `package.blood`, `package.lock` (add `editor` dep via CLI)
- Modify: `main.blood`
- Create: `shell/editor_ops.blood`
- Modify: `shell/menu.blood`
- Create: `shell/challenge_page.blood`

**Interfaces:**
- Consumes: `editor.Editor` (methods used: `new`, `text`, `cursor`, `anchor`, `selection`, `selected_text`, `select`, `set_cursor`, `select_all`, `insert`, `backspace`, `delete_forward`, `delete_word_left`, `delete_word_right`, `newline`, `indent`, `outdent`, `toggle_comment`, `undo`, `redo`, `move_left/right/word_left/word_right/up/down/line_start/line_end/doc_start/doc_end(extend)`, `editor.Config.default()`), `algo_viz.challenges.all()`, `algo_viz.shell.Outcome`/`RunResult` from Task 2.
- Produces:
  - `algo_viz.Page { Learn, Settings, Challenge(u64) }` (`@derive(Copy, Eq)`)
  - Updated `Msg` (adds `Challenge(u64)`, `Run`, `EditorInput(algo_viz.shell.EditorInput)`; no `@derive(Copy)`)
  - Non-`Copy` `State` from the spec (fields `page`, `editors`, `dragging`, `outcome`, `output`, `host`; `settings` removed)
  - `algo_viz.shell.EditorInput { Text(str), Key(ui.KeyIn, ui.Mods), Down { line: u64, col: u64, shift: bool }, Drag { line: u64, col: u64 }, Up, Blur, DeleteSelection }`
  - `algo_viz.shell.lang_index(l) -> u64`, `slot_index(challenge, l) -> u64`, `ensure_challenge(mut s, challenge)`, `line_col_to_offset(text, line, col) -> u64`, `comment_prefix(l) -> str`, `editor_lines(text) -> Vec<str>`, `current_editor_text(s) -> str`, `selected_text(s) -> str`, `editor_input(mut s, editor_input)`, `editor_input_host(mut s, editor_input) needs { ui.WindowHost }`
  - `algo_viz.shell.challenge_page(s, mut v)` (temporary read-only starter preview)
  - Sectioned `algo_viz.shell.menu(s, mut v)`

- [ ] **Step 1: Add the editor dependency**

Run: `blood pkg add github:msalexms/blood-editor@v0.1.3 --name editor`
Expected: `pkg: added editor`, `package.blood` contains the Git dep, `package.lock` updates; `blood check` still green.

- [ ] **Step 2: Write failing editor-ops tests**

Create `shell/editor_ops.blood` with only the namespace and tests (implementation comes in Step 4):

```blood
test "editor helpers map lines and slots" {
    assert lang_index(.Blood) == 0u64 && lang_index(.Python) == 1u64 && lang_index(.JavaScript) == 2u64
    assert slot_index(2u64, .Python) == 7u64
    assert line_col_to_offset("", 0u64, 0u64) == 0u64
    assert line_col_to_offset("a\nbc", 0u64, 0u64) == 0u64
    assert line_col_to_offset("a\nbc", 0u64, 1u64) == 1u64
    assert line_col_to_offset("a\nbc", 1u64, 0u64) == 2u64
    assert line_col_to_offset("a\nbc", 1u64, 2u64) == 4u64
    assert line_col_to_offset("a\nbc", 1u64, 99u64) == 4u64
    assert line_col_to_offset("a\nbc", 9u64, 0u64) == 4u64
    assert line_col_to_offset("é\nx", 0u64, 1u64) == 2u64
    assert comment_prefix(.Blood) == "//" && comment_prefix(.Python) == "#" && comment_prefix(.JavaScript) == "//"
    let e0 = editor_lines("")
    assert e0.len() == 1u64 && e0[0] == ""
    let e1 = editor_lines("a\n")
    assert e1.len() == 2u64 && e1[0] == "a" && e1[1] == ""
    let e2 = editor_lines("a\nb")
    assert e2.len() == 2u64 && e2[1] == "b"
}

test "challenge editors initialize from starters and preserve edits" {
    let s = algo_viz.State {}
    algo_viz.apply(mut s, algo_viz.Msg.Challenge(0u64))
    assert s.page is .Challenge(0u64)
    assert s.editors.len() >= 3u64
    assert current_editor_text(s) == (algo_viz.challenges.all()[0u64].starter)(.Blood)
    editor_input(mut s, .Text("x"))
    assert current_editor_text(s).starts_with("x")
    algo_viz.apply(mut s, algo_viz.Msg.SetLang(.Python))
    assert current_editor_text(s) == (algo_viz.challenges.all()[0u64].starter)(.Python)
    algo_viz.apply(mut s, algo_viz.Msg.SetLang(.Blood))
    assert current_editor_text(s).starts_with("x")
    algo_viz.apply(mut s, algo_viz.Msg.Challenge(99u64))
    assert s.page is .Challenge(0u64)
    algo_viz.apply(mut s, algo_viz.Msg.Challenge(1u64))
    assert s.page is .Challenge(1u64)
    assert s.editors.len() >= 6u64
    assert current_editor_text(s) == (algo_viz.challenges.all()[1u64].starter)(.Blood)
}

test "editor input types, deletes, selects and undoes" {
    let s = algo_viz.State {}
    editor_input(mut s, .Text("ignored"))
    assert current_editor_text(s) == "" && s.editors.len() == 0u64
    algo_viz.apply(mut s, algo_viz.Msg.Challenge(0u64))
    editor_input(mut s, .Key(.Char { ch: 'a' }, ui.Mods { cmd: true }))
    assert selected_text(s) == (algo_viz.challenges.all()[0u64].starter)(.Blood)
    editor_input(mut s, .Text("abc"))
    assert current_editor_text(s) == "abc"
    editor_input(mut s, .Key(.Backspace, ui.Mods {}))
    assert current_editor_text(s) == "ab"
    editor_input(mut s, .Key(.Left, ui.Mods {}))
    editor_input(mut s, .Key(.Delete, ui.Mods {}))
    assert current_editor_text(s) == "a"
    editor_input(mut s, .Key(.Char { ch: 'z' }, ui.Mods { cmd: true }))
    assert current_editor_text(s) == "ab"
    editor_input(mut s, .Key(.Char { ch: 'z' }, ui.Mods { cmd: true, shift: true }))
    assert current_editor_text(s) == "a"
    editor_input(mut s, .Key(.Char { ch: 'a' }, ui.Mods { cmd: true }))
    editor_input(mut s, .Text("hello"))
    editor_input(mut s, .Key(.Char { ch: 'z' }, ui.Mods { cmd: true }))
    assert current_editor_text(s) == "a"
    editor_input(mut s, .Key(.Char { ch: 'z' }, ui.Mods { cmd: true, shift: true }))
    assert current_editor_text(s) == "hello"
}

test "empty text and multiline insertion stay safe" {
    let s = algo_viz.State {}
    algo_viz.apply(mut s, algo_viz.Msg.Challenge(0u64))
    editor_input(mut s, .Key(.Char { ch: 'a' }, ui.Mods { cmd: true }))
    editor_input(mut s, .DeleteSelection)
    assert current_editor_text(s) == ""
    editor_input(mut s, .Key(.Backspace, ui.Mods {}))
    editor_input(mut s, .Key(.Delete, ui.Mods {}))
    editor_input(mut s, .Key(.Left, ui.Mods {}))
    editor_input(mut s, .Key(.Right, ui.Mods {}))
    assert current_editor_text(s) == ""
    editor_input(mut s, .Text("a\nb"))
    assert current_editor_text(s) == "a\nb"
}

test "editor keys do blocks, comments, indent and selection" {
    let s = algo_viz.State {}
    algo_viz.apply(mut s, algo_viz.Msg.Challenge(0u64))
    editor_input(mut s, .Key(.Char { ch: 'a' }, ui.Mods { cmd: true }))
    editor_input(mut s, .Text("x\ny"))
    editor_input(mut s, .Key(.Char { ch: 'a' }, ui.Mods { cmd: true }))
    editor_input(mut s, .Key(.Char { ch: '/' }, ui.Mods { cmd: true }))
    assert current_editor_text(s) == "// x\n// y"
    editor_input(mut s, .Key(.Char { ch: '/' }, ui.Mods { cmd: true }))
    assert current_editor_text(s) == "x\ny"
    editor_input(mut s, .Key(.Char { ch: 'a' }, ui.Mods { cmd: true }))
    editor_input(mut s, .Key(.Tab, ui.Mods {}))
    assert current_editor_text(s) == "    x\n    y"
    editor_input(mut s, .Key(.Tab, ui.Mods { shift: true }))
    assert current_editor_text(s) == "x\ny"
    editor_input(mut s, .Key(.Char { ch: 'a' }, ui.Mods { cmd: true }))
    editor_input(mut s, .Text("if x {"))
    editor_input(mut s, .Key(.Enter, ui.Mods {}))
    assert current_editor_text(s) == "if x {\n    "
    algo_viz.apply(mut s, algo_viz.Msg.SetLang(.Python))
    editor_input(mut s, .Key(.Char { ch: 'a' }, ui.Mods { cmd: true }))
    editor_input(mut s, .Text("a\nb"))
    editor_input(mut s, .Key(.Char { ch: 'a' }, ui.Mods { cmd: true }))
    editor_input(mut s, .Key(.Char { ch: '/' }, ui.Mods { cmd: true }))
    assert current_editor_text(s) == "# a\n# b"
    editor_input(mut s, .Key(.Char { ch: 'z' }, ui.Mods { cmd: true }))
    assert current_editor_text(s) == "a\nb"
}

test "mouse selection and delete selection" {
    let s = algo_viz.State {}
    algo_viz.apply(mut s, algo_viz.Msg.Challenge(0u64))
    editor_input(mut s, .Key(.Char { ch: 'a' }, ui.Mods { cmd: true }))
    editor_input(mut s, .Text("abc\ndef"))
    editor_input(mut s, .Down { line: 1u64, col: 2u64, shift: false })
    assert selected_text(s) == ""
    editor_input(mut s, .Drag { line: 0u64, col: 1u64 })
    assert selected_text(s) == "bc\nde"
    editor_input(mut s, .Up)
    editor_input(mut s, .Drag { line: 0u64, col: 0u64 })
    assert selected_text(s) == "bc\nde"
    editor_input(mut s, .DeleteSelection)
    assert current_editor_text(s) == "af"
}

test "clipboard host wrapper delegates normal input" {
    provide { ui.WindowHost } {
        let s = algo_viz.State {}
        algo_viz.apply(mut s, algo_viz.Msg.Challenge(0u64))
        editor_input(mut s, .Key(.Char { ch: 'a' }, ui.Mods { cmd: true }))
        editor_input_host(mut s, .Text("xy"))
        assert current_editor_text(s) == "xy"
        editor_input_host(mut s, .Key(.Char { ch: 'c' }, ui.Mods { cmd: true }))
        editor_input_host(mut s, .Key(.Char { ch: 'v' }, ui.Mods { cmd: true }))
        assert current_editor_text(s) == "xy"
    }
}
```

- [ ] **Step 3: Update state/menu tests and run `blood test` to verify failure**

In `main.blood`, update existing tests from `s.settings` to `s.page is .Settings` and from `!s.settings` to `! (s.page is .Settings)`; change `Tick` expectations so a non-Learn page ignores ticks; add:

```blood
test "challenge page transitions and drawer stays open" {
    let s = algo_viz.State {}
    algo_viz.apply(mut s, algo_viz.Msg.Challenge(0u64))
    assert s.page is .Challenge(0u64) && s.open && s.outcome is .NotRun && s.output == ""
    s.outcome = .Passed
    s.output = "ok 1"
    algo_viz.apply(mut s, algo_viz.Msg.SetLang(.Python))
    assert s.lang is .Python && s.page is .Challenge(0u64)
    assert s.outcome is .NotRun && s.output == ""
    algo_viz.apply(mut s, algo_viz.Msg.Select(2u64))
    assert s.page is .Learn && s.algo == 2u64 && s.open
    algo_viz.apply(mut s, algo_viz.Msg.Settings)
    assert s.page is .Settings && s.open
    algo_viz.apply(mut s, algo_viz.Msg.Challenge(1u64))
    assert s.page is .Challenge(1u64) && s.outcome is .NotRun
    algo_viz.apply(mut s, algo_viz.Msg.Challenge(99u64))
    assert s.page is .Challenge(1u64)
    algo_viz.apply(mut s, algo_viz.Msg.Close)
    assert !s.open
}
```

Run: `blood test`
Expected: fails/refuses on new symbols (`Page`, `Challenge`, editor ops).

- [ ] **Step 4: Implement state, editor ops, menu, and challenge page shell**

Implement:
- `main.blood`: `Page`; non-`Copy` `State` per spec; `Msg` additions; `apply` semantics from the spec; `draw` dispatch on `page`; update all existing tests for the `settings` → `page` change and challenge transitions.
- `shell/editor_ops.blood`: all functions in the Interfaces block per the spec's "Editor" section (key table, text insertion, selection, take/put-back slot mutation). `editor_input_host` handles Cmd/Ctrl C/X/V via `ui.engine.host_clipboard_read/write(s.host, ...)` and delegates all else to `editor_input`.
- `shell/menu.blood`: add section headings ("Learn", "Challenges"; 11 pt semibold, `t.muted`, left pad 12), learn items active only on `Page.Learn`, challenge items from `algo_viz.challenges.all()` with key `challenge-${i}` and `Msg.Challenge(i)` active when `page is Challenge(i)`, Settings active on `Page.Settings`; keep spacer/divider/Settings pinned bottom and drawer behavior unchanged.
- `shell/challenge_page.blood`: initial skeleton — title (22 pt semibold), prompt (13 pt `p.muted`), and a read-only preview of `(spec.starter)(s.lang)` in a bordered surface (12 pt mono lines); language tabs (`ui.kit.tabs` with `Msg.SetLang`) so starters can be viewed per language. Task 4 replaces the preview with `editor_panel`.

- [ ] **Step 5: Run verification**

Run: `blood check && blood test && blood build algo_viz.main -o ./algo_viz`
Expected: all pass. If a mutating `match` pattern fails, use the take/put-back pattern in the spec's Constraints.

- [ ] **Step 6: Visual check**

Build a scratch copy (outside the repo) with `page: Page = .Challenge(0)` in `State` defaults, run it, screenshot at 1120×720: drawer shows Learn/Challenges/Settings sections with correct active state; page shows title, prompt, tabs, starter preview. Do not commit the scratch change.

- [ ] **Step 7: Commit**

```bash
git add package.blood package.lock main.blood shell/editor_ops.blood shell/menu.blood shell/challenge_page.blood
git commit -m "feat: sectioned menu, challenge pages and editor state model"
```

---

### Task 4: Highlighted editor widget and clipboard wiring

**Files:**
- Create: `shell/editor_panel.blood`
- Modify: `shell/challenge_page.blood` (replace read-only preview with `editor_panel`)
- Modify: `main.blood` (inline update closure, set `s.host`)

**Interfaces:**
- Consumes: `algo_viz.shell.editor_ops` helpers, `algo_viz.shell.lang_hint`/`tone_color`, `algo_viz.shell.palette`, `ui.View.on_input`, `ui.View.scroll`, `ui.View.stack`, `ui.View.text_box`, `ui.View.measure_text`, `algo_viz.Msg.EditorInput`, `algo_viz.Msg.SetLang`.
- Produces: `pub fn algo_viz.shell.editor_panel(s: algo_viz.State, mut v: ui.View<algo_viz.Msg>)`; `main` update closure routing `Msg.EditorInput` → `algo_viz.shell.editor_input_host` and other messages → `algo_viz.apply`.

- [ ] **Step 1: Implement `shell/editor_panel.blood`**

Structure per spec "Rendering and input":
```blood
pub fn editor_panel(s: algo_viz.State, mut v: ui.View<algo_viz.Msg>) {
    let p = algo_viz.shell.palette(s.theme)
    // tabs identical to code_panel: ui.kit.tabs("lang", labels, active, .Pill, s.theme, { i => Msg.SetLang(lang_at(i)) })
    // surface box (p.surface, border p.line, radius 8) -> v.scroll("editor-scroll", pad 16)
    // lines col: gap 3, w Fill, h Hug; inside a slot check:
    //   if s.page is .Challenge(ci) and s.editors[slot] is .Some(ed) { draw lines }
}
```
Drawing details:
- Constants in the module: `const EDITOR_ROW_H: f32 = 18.0`, `const EDITOR_ROW_GAP: f32 = 3.0`, `const EDITOR_STEP: f32 = 21.0`.
- `mono = ui.Font.sized(12.0, ui.FACE_MONO)`; `char_w = v.measure_text("M", mono)`.
- `text = ed.text()`, `lines = algo_viz.shell.editor_lines(text)`, `(sel_a, sel_b) = ed.selection()`, `cursor = ed.cursor()`.
- Lines container: `v.col("editor-lines", ui.Box { w: .Fill, h: .Hug, gap: 3.0 }) { mut v => ... }`; attach `v.on_input` to it **after** the closure (or inside before children) so the node receives events:
  - `.Text { text }` → `.Send(algo_viz.Msg.EditorInput(.Text(text)))`
  - `.Key { key, .. }` → `.Send(algo_viz.Msg.EditorInput(.Key(key, e.mods)))`
  - `.Down { button, .. }` when left → compute `line = (e.y / 21.0).to_u64()` clamped to `lines.len()-1`, `col = (e.x / char_w + 0.5).to_i64().to_u64()`; `.Send(algo_viz.Msg.EditorInput(.Down { line, col, shift: e.mods.shift }))`; other buttons `.Pass`
  - `.Move` when `s.dragging` → same mapping, `.Send(algo_viz.Msg.EditorInput(.Drag { line, col }))`; else `.Pass`
  - `.Up { .. }` → `.Send(algo_viz.Msg.EditorInput(.Up))`
  - `.Blur` → `.Send(algo_viz.Msg.EditorInput(.Blur))`
  - `_ => .Pass`
- For each line `i`: compute its byte start `line_start` (sum of previous line lengths + 1 each). Run `syntax.lex_line` with a `syntax.start(algo_viz.shell.lang_hint(s.lang))` lexer created once before the loop.
  - Each line is `v.stack("ln-${i}", ui.Box { w: .Fill, h: .Fixed { pt: 18.0 } }) { ... }`:
    - text row: `v.row("text", ui.Box { w: .Fill, h: .Fill, gap: 0.0, align: .Center }) { ... }`
    - segments: for each syntax span `[a,b)` intersect with selection overlap `[sel_a-line_start, sel_b-line_start)` clipped to `0..raw.len()`; split a span into up to 3 pieces (before/inside/after) with inside pieces styled `bg: .Some(p.brick_soft)`. Use `v.text_box("sp-${j}", piece, .Fixed { pt: v.measure_text(piece, mono) }, .Hug, st)` with `color: .Some(tone_color(span.tone, p))`, `font: mono`, `text_trim: .Cap`, and optional `bg`.
    - empty line: render `" "` with `p.ink` (and selection bg if selected).
    - caret overlay row on the cursor's line only, emitted after the text row: `v.row("caret", ui.Box { w: .Fill, h: .Fill, gap: 0.0, align: .Center })` with `v.spacer("pad", .Fixed { pt: caret_x }, .Fixed { pt: 0.0 })` then `v.rect("bar", ui.Box { w: .Fixed { pt: 1.5 }, h: .Fixed { pt: 14.0 }, style: caret_st })` where `caret_x = v.measure_text(prefix_of_line_before_cursor, mono)` and `caret_st` fills `p.brick`.
- Selection spans are split at selection boundaries only; syntax spans outside selection keep their colours.
- Colour styles are created per segment via `v.style` (deduped by the view) — same pattern as `code_panel`.

- [ ] **Step 2: Wire the editor into `challenge_page.blood`**

Replace the read-only starter preview with `algo_viz.shell.editor_panel(s, mut v)`; keep the language tabs inside `editor_panel`, remove the duplicate tabs from the page skeleton. Layout keeps title + prompt above the editor (and later the Run panel).

- [ ] **Step 3: Wire host input/clipboard in `main.blood`**

- Because closures cannot be stored in a `let` variable unless they are plain function pointers, write the inline update closure directly in both `r.next` call sites (the initial call and the `while alive` loop):

```blood
let alive = r.next(mut s, shell, draw, |mut s: State, move msg: Msg, mut _cmds: ui.Cmds<Msg>| {
    match move msg {
        Msg.EditorInput(input) => algo_viz.shell.editor_input_host(mut s, move input),
        other => algo_viz.apply(mut s, move other),
    }
})
```
```blood
while alive {
    alive = r.next(mut s, shell, draw, |mut s: State, move msg: Msg, mut _cmds: ui.Cmds<Msg>| {
        match move msg {
            Msg.EditorInput(input) => algo_viz.shell.editor_input_host(mut s, move input),
            other => algo_viz.apply(mut s, move other),
        }
    })
}
```
(If a closure parameter annotation needs the full `algo_viz.State`/`algo_viz.Msg` path because `main` is in namespace `algo_viz`, use those paths.)

- After the first `r.next` returns (window opened), set `s.host = r.window_handle(.Main)`. `s` is a local in `main` (`let s = State {}`); mutate it before entering the loop.
- Remove the old bare `fn on`.

- [ ] **Step 4: Run verification**

Run: `blood check && blood test && blood build algo_viz.main -o ./algo_viz`
Expected: all pass.

- [ ] **Step 5: Visual check**

Scratch copy with `page: Page = .Challenge(0)`; screenshot light and dark at 1120×720: editor shows syntax colours, caret on line 0 col 0, empty/start lines preserve spacing, tabs switch starters. Check 900×600 with drawer open: lines clip at the panel edge (no wrapping or layout blowout), editor remains clickable. Verify manually in the running app: click into editor, type, Enter/Tab/Backspace/arrows, drag-select, Cmd+C/V/X, Cmd+Z, Cmd+/.

- [ ] **Step 6: Commit**

```bash
git add shell/editor_panel.blood shell/challenge_page.blood main.blood
git commit -m "feat: highlighted code editor with keyboard, mouse and clipboard input"
```

---

### Task 5: Run button, results panel, integration tests, docs

**Files:**
- Modify: `shell/code_runner.blood` (add `run_current`)
- Modify: `shell/challenge_page.blood` (Run button + outcome/output panel)
- Modify: `main.blood` (update closure routes `Msg.Run`; if not already inline from Task 4)
- Modify: `README.md`

**Interfaces:**
- Consumes: `current_editor_text(s)`, `algo_viz.challenges.all()`, `editor_input`, `apply(Msg.Challenge(i))`, `run_code`.
- Produces: `pub fn algo_viz.shell.run_current(mut s: algo_viz.State) needs { std.sys.Process, std.sys.Fs }`; challenge page result panel; README challenge notes.

- [ ] **Step 1: Write failing integration test for `run_current`**

Add to `shell/code_runner.blood` (test-only raw strings for reference solutions for both challenges × three languages, mirroring the Learn snippets):

```blood
const REF_BUBBLE_BLOOD: str = r#"pub fn bubble_sort(mut a: [i64]) {
    let n = a.len()
    for i in 0..n {
        for j in 0..n - 1u64 - i {
            if a[j] > a[j + 1u64] {
                let t = a[j]
                a[j] = a[j + 1u64]
                a[j + 1u64] = t
            }
        }
    }
}"#
```
```python
const REF_BUBBLE_PY: str = r#"def bubble_sort(a):
    n = len(a)
    for i in range(n):
        for j in range(0, n - 1 - i):
            if a[j] > a[j + 1]:
                a[j], a[j + 1] = a[j + 1], a[j]
    return a"#
```
```javascript
const REF_BUBBLE_JS: str = r#"function bubbleSort(a) {
  for (let i = 0; i < a.length; i++) {
    for (let j = 0; j < a.length - 1 - i; j++) {
      if (a[j] > a[j + 1]) {
        [a[j], a[j + 1]] = [a[j + 1], a[j]];
      }
    }
  }
  return a;
}"#
```
Binary Search references mirror `algos/binary_search/snippets.blood` (Blood returns `i64`; Python/JS as in the Learn snippets).

const REF_BINARY_BLOOD: str = r#"pub fn binary_search(a: [i64], t: i64) -> i64 {
    let lo: i64 = 0
    let hi: i64 = a.len().to_i64() - 1
    while lo <= hi {
        let mid = (lo + hi) / 2
        let v = a[mid.to_u64()]
        if v == t {
            return mid
        } else if v < t {
            lo = mid + 1
        } else {
            hi = mid - 1
        }
    }
    -1
}"#
const REF_BINARY_PY: str = r#"def binary_search(a, target):
    lo, hi = 0, len(a) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if a[mid] == target:
            return mid
        if a[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1"#
const REF_BINARY_JS: str = r#"function binarySearch(a, target) {
  let lo = 0;
  let hi = a.length - 1;
  while (lo <= hi) {
    const mid = Math.floor((lo + hi) / 2);
    if (a[mid] === target) return mid;
    if (a[mid] < target) lo = mid + 1;
    else hi = mid - 1;
  }
  return -1;
}"#

fn run_solution(challenge: u64, lang: algo_viz.algos.Lang, reference: str) -> algo_viz.State
    needs { std.sys.Process, std.sys.Fs } {
    let s = algo_viz.State {}
    algo_viz.apply(mut s, algo_viz.Msg.Challenge(challenge))
    algo_viz.apply(mut s, algo_viz.Msg.SetLang(lang))
    algo_viz.shell.editor_input(mut s, .Key(.Char { ch: 'a' }, ui.Mods { cmd: true }))
    algo_viz.shell.editor_input(mut s, .Text(reference))
    run_current(mut s)
    s
}

test "reference solutions pass every challenge harness" {
    provide { std.sys.SystemProcess, std.sys.SystemFs } {
        let r1 = run_solution(0u64, .Blood, REF_BUBBLE_BLOOD)
        assert r1.outcome is .Passed && r1.output.contains("ok 1")
        let r2 = run_solution(0u64, .Python, REF_BUBBLE_PY)
        assert r2.outcome is .Passed && r2.output.contains("ok 1")
        let r3 = run_solution(0u64, .JavaScript, REF_BUBBLE_JS)
        assert r3.outcome is .Passed && r3.output.contains("ok 1")
        let r4 = run_solution(1u64, .Blood, REF_BINARY_BLOOD)
        assert r4.outcome is .Passed && r4.output.contains("ok 1")
        let r5 = run_solution(1u64, .Python, REF_BINARY_PY)
        assert r5.outcome is .Passed && r5.output.contains("ok 1")
        let r6 = run_solution(1u64, .JavaScript, REF_BINARY_JS)
        assert r6.outcome is .Passed && r6.output.contains("ok 1")
        let s = algo_viz.State {}
        algo_viz.apply(mut s, algo_viz.Msg.Challenge(0u64))
        run_current(mut s)
        assert s.outcome is .Failed && s.output.len() > 0u64
    }
}
```

- [ ] **Step 2: Run `blood test` to verify failure**

Run: `blood test`
Expected: fails/refuses because `run_current` does not exist yet.

- [ ] **Step 3: Implement `run_current` in `shell/code_runner.blood`**

```blood
pub fn run_current(mut s: algo_viz.State) needs { std.sys.Process, std.sys.Fs } {
    if s.page is .Challenge(i) {
        let cs = algo_viz.challenges.all()
        if i < cs.len() {
            let code = algo_viz.shell.current_editor_text(s)
            let harness = (cs[i].harness)(s.lang)
            let r = algo_viz.shell.run_code(s.lang, code, harness)
            s.outcome = r.outcome
            s.output = r.output
        }
    }
}
```

- [ ] **Step 4: Add Run button and result panel to `shell/challenge_page.blood`**

Per spec "Challenge page": split row with `editor_panel` left and output panel right (surface, border `p.line`, radius 8, pad 18, gap 12):
- `ui.kit.button(mut v, "run", "Run", ui.kit.ButtonStyle { kind: .Primary, size: .Md }, s.theme, algo_viz.Msg.Run)`
- status line by outcome: `.NotRun` → `"Run your code to check the tests."` (`p.muted`), `.Passed` → `"All tests passed"` (`p.olive`), `.Failed` → `"Tests failed"` (`p.brick`), `.Error` → `"Could not run"` (`p.brick`)
- `v.scroll("result-scroll", ui.Box { w: .Fill, h: .Fill })` with `p.output` lines in 12 pt mono `p.ink` (blank lines as `" "`); when `outcome is .NotRun` or output is empty, show one muted placeholder line.

- [ ] **Step 5: Route `Msg.Run` in `main`'s update closure**

Add `Msg.Run => algo_viz.shell.run_current(mut s)` before the `other` arm in **both** inline update closures in `main` (initial `r.next` call and the `while alive` loop), keeping `Msg.EditorInput(input) => algo_viz.shell.editor_input_host(mut s, move input)`.

- [ ] **Step 6: Update `README.md`**

Add a short paragraph/section: Challenges in the drawer, edit starter code in Blood/Python/JavaScript, Run executes via installed `blood`, `python3`, `node` with a 3-second timeout and shows test results/output; editors stay in memory per challenge/language and reset on relaunch; no sandbox.

- [ ] **Step 7: Run verification**

Run: `blood check && blood test && blood build algo_viz.main -o ./algo_viz`
Expected: all pass, including all six reference-solution runs and the starter-fails run. (Confirm `blood`, `python3`, `node` are on PATH; they are installed on this machine.)

- [ ] **Step 8: Visual check and final pass**

- Scratch run (or built app) on Challenge(0) in light and dark: Run with starter shows `Tests failed` and `FAIL ...` output lines; paste/type a reference solution (or use scratch State with reference inserted) and Run shows `All tests passed` and `ok ...` lines; switch language and confirm output resets; click Learn/Settings and confirm existing pages/animations/settings still work; drawer sections at 1120×720 and 900×600.
- Confirm no leftover `/tmp/algo_viz_challenge_*` files after runs.
- `git status` shows only intended files.

- [ ] **Step 9: Commit**

```bash
git add shell/code_runner.blood shell/challenge_page.blood main.blood README.md
git commit -m "feat: run challenges and show test results in the output panel"
```
