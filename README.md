# Visualize Famous Algorithms

A small macOS desktop app written in Blood🩸that visualizes classic algorithms step by step.

Each algorithm shows its syntax-highlighted code in Blood, Python, or JavaScript next to a live geometric animation, with a caption for the current step, play/pause and loop controls, and a speed control (0.25×–4×). Animations run once and stop on the final step unless looping is turned on. Light theme is the default; dark theme is in Settings.

What it visualizes:

- **Bubble Sort** — bars compare and swap adjacent values until the list is sorted.
- **Binary Search** — numbered tiles narrow a sorted range around the target.
- **Quick Sort** — bars partition around a pivot and settle values into place.
- **BFS** — a wave expands through a maze grid and highlights the shortest path.
- **Dijkstra** — weighted maze cells settle cheapest-first to reveal the lowest-cost path.

The drawer menu opens on launch, pushes the page aside, switches algorithms, and opens Settings. The Learn and Challenges lists scroll inside the drawer while the title and Settings row stay pinned.

## Challenges

Challenges live in the drawer beside the algorithm library; **Challenges** starts folded while **Learn** is expanded. Expand it to pick from ten LeetCode-style problems: Two Sum, Valid Parentheses, Best Time to Buy and Sell Stock, Valid Palindrome, Maximum Subarray, Contains Duplicate, Valid Anagram, Move Zeroes, Binary Search, and Longest Substring Without Repeating Characters. Each page shows its instructions, examples, and constraints in a scrollable Problem card above the editor. Edit the starter code in **Python** (default), JavaScript, or Blood (last tab), with a blinking caret, and press **Command+Enter (⌘↵)** to execute the tests and see the results in the output panel; drag the divider between editor and output to resize them. Select output with drag or Shift-click (or **Command+A**) and press **Command+C** to copy it. Code runs with the installed `blood`, `python3`, and `node` runtimes (they must be on `PATH`) with a 3-second timeout; there is no execution sandbox. Editors stay in memory per challenge and language while the app runs and reset on relaunch.

Editor comforts: brackets and quotes auto-close, wrap selections, skip over existing closers, and Backspace removes an empty pair; matching brackets are highlighted. Word completion suggests identifiers from your code plus language keywords after two characters (`↑`/`↓` choose, `Tab`/`Enter` accept, `Esc` dismiss). Line shortcuts: `Option+↑/↓` move lines, `Shift+Option+↓` or `Command+Shift+D` duplicate, `Command+Shift+K` delete, `Command+/` toggles comments, and `Tab`/`Shift+Tab` indent or outdent.

## Demo

https://github.com/user-attachments/assets/e3b8bed1-3aed-419f-99f3-65a084b7b371

## Run

```sh
blood run algo_viz.main
```
