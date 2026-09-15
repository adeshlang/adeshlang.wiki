# Adesh editor

The Adesh editor is the terminal IDE for AdeshLang (`editor/`, crate `adesh-editor`, binary `adesh-editor`). It is a Neovim-inspired modal text editor built with ratatui and crossterm that also runs Adesh programs: it launches any of the eleven execution backends from inside the UI (F5) and embeds an LSP client that spawns the `als` language server. Launch it with `adesh editor [file|dir]` from the CLI, or run the `adesh-editor` binary directly.

`docs/EDITOR.md` is the full usage guide (modes, menus, shortcuts, commands, themes, config). This page covers what the editor does, how it is built, and where to change it.

## Feature map

- Modal editing: Normal, Insert, Visual, and Command (`:`) modes, with placeholder-supported operators such as `dd`, `yy`, `cw`, and `r<c>`
- Multi-buffer tabs with save prompts, plus a tab bar with a clickable Run button
- File explorer (`F3` / `Ctrl+E`) with a tree, per-extension icons, context menu, and copy/paste/move/delete operations
- Command palette (`Ctrl+P`) with fuzzy-ranked commands, and a fuzzy file finder
- Find (`Ctrl+F`), find and replace (`Ctrl+H`), and workspace grep across open buffers (`Ctrl+Shift+F`)
- Output panel (`Ctrl+`` ` ``) and an integrated terminal (`Ctrl+J`) that shells out to the system shell
- Split panes (`Ctrl+W v` / `Ctrl+W s` / `Ctrl+W c`) with independent per-pane cursors
- Git integration: status with `M/A/D/R/U` badges, staged/unstaged/untracked lists, diff view, commit history, commit, push, pull, and branch switching
- Non-blocking program runner for all backends (Interpreter, JIT, Native JIT, Bytecode VM, Adaptive JIT, Tiered JIT, Mixed, Safe, AOT, WASM, GPU)
- LSP integration that spawns `als` and keeps diagnostics, completions, hover, and document symbols in shared state
- An Adesh tooling menu: `:check`, `:fmt`, AST/HIR/IR/LIR/MLIR/bytecode/token viewers, stdlib doc search, and `:bench`
- Syntax highlighting for about 15 languages (Adesh, Rust, Python, C, C++, JavaScript, TypeScript, JSON, HTML, CSS, Markdown, TOML, YAML, Shell), themes, and TOML configuration

## App architecture

`editor/src/main.rs` sets up raw mode, the alternate screen, mouse capture, and a blinking bar cursor, then enters a Tokio event loop: draw with `render_ui`, poll events for 50 ms, and dispatch through `handle_event`. A panic hook restores the terminal if something fails.

State is centralized in `App` (`editor/src/app.rs`, about 1,590 lines), a single struct holding all buffers, the active mode, workspace, config, theme, explorer, split tree, git manager, runner, LSP client, palette, search and completion state, and the content of every viewer modal. Dialogs are an enum, `Modal`, with about 30 variants from `CommandPalette` and `Search` through the IR viewers and the git dialogs. Menus (`MenuTab`) cover File, Edit, View, Run, Git, Adesh, and Info.

`editor/src/input.rs` (about 2,160 lines) is the input dispatcher. `handle_key_event` checks a fixed priority order: global panel toggles (`Ctrl+J`, `` Ctrl+` ``), the `:` command line, terminal focus, the floating completion popup, modal dialogs, menu dropdowns, `Alt+letter` menu activation, global `Ctrl+` shortcuts, and finally mode-specific handling for Normal, Insert, and Visual. Mouse events are handled separately.

`editor/src/ui.rs` (about 2,060 lines) renders with ratatui: a vertical layout of menu bar, tab bar, main editor or split area, output panel, terminal panel, command line, and a powerline status bar. It draws the menu dropdowns, completion popup, and all modals.

`editor/src/buffer.rs` models a buffer as `Vec<String>` lines plus cursor, secondary cursors, selection, scroll position, modified flag, and undo/redo stacks of full `BufferState` snapshots.

## Runner: running programs on any backend

`editor/src/runner.rs` defines the `Backend` enum with eleven variants, each mapped to the matching CLI flag (`--interpreter`, `--jit`, `--native-jit`, `--bytecode`, `--adaptive`, `--tiered`, `--mixed`, `--safe`, `--aot`, `--wasm`, `--gpu`). `Runner::run_program` locates the `adesh` binary, runs `adesh run <flag> <file>` as an asynchronous `tokio::process::Command`, and streams stdout and stderr line by line through `clean_terminal_output`, which strips ANSI escapes, handles `\r` progress output, and drops control characters. Results land in shared `ExecutionOutput` (lines, running flag, exit code, duration) and render in the output panel. `Runner::stop` sets a stop flag that kills the child process. The same file has a `Terminal` struct for the integrated panel, with built-in `clear`/`help`/`exit` commands and everything else delegated to `cmd /C` or `sh -c`.

## LSP integration

`editor/src/lsp.rs` implements a raw LSP client. `LspClient::start` finds the `als` binary (`find_executable("als")`, falling back to `adesh-language-server`), spawns it with piped stdio, and runs a Tokio reader task that frames `Content-Length` JSON-RPC messages. Responses populate shared state: diagnostics, completions, hover text, and document symbols. The client has `send_did_open`, `send_did_change`, `request_completion`, `request_hover`, and `request_document_symbols` methods. The diagnostics list modal reads `app.lsp.diagnostics`, and completion candidates carry LSP item kinds that map to editor badges (keyword, function, variable, struct, and so on) in `editor/src/completion.rs`. The server side of this pairing is [ALS language server](apps--als).

## Configuration

`editor/src/config.rs` loads `EditorConfig` from TOML at `~/.config/adesh/editor.toml` (or `%APPDATA%\adesh\editor.toml` on Windows). Options include `theme`, `tab_width` (default 4), `use_spaces`, `line_numbers` (absolute, relative, or none), `default_backend` (default Interpreter), `language_server_path`, `auto_save`, `word_wrap`, `show_line_highlight`, `auto_close_brackets`, `show_trailing_whitespace`, `rainbow_brackets`, and `indent_guides`. Six themes are built in: Adesh Dark, Adesh Light, Gruvbox, Monokai, Dracula, and One Dark, switchable from the View menu or `:theme`. Settings can change live with `:set <option>=<value>`. The workspace root is detected by `editor/src/workspace.rs`, which walks up for `Adesh.toml`, `Adesh.adl`, `Cargo.toml`, or `.git`.

## Keybindings

Verified against `docs/EDITOR.md` and `editor/src/input.rs`.

| Operation | Keybinding |
| --------- | ---------- |
| Quit | `Ctrl+Q` |
| Save current file | `Ctrl+S` / `F2` / `:w` |
| Open file | `Ctrl+O` / `:e <path>` |
| Command palette | `Ctrl+P` |
| Fuzzy file finder | `Ctrl+P` (in palette) |
| Find in file | `Ctrl+F` |
| Find and replace | `Ctrl+H` |
| Grep open buffers | `Ctrl+Shift+F` |
| Undo / redo | `Ctrl+Z` / `Ctrl+Y` |
| Go to line | `Ctrl+G` / `:N` |
| Duplicate line | `Ctrl+D` |
| Toggle line comment | `Ctrl+/` |
| Move line up / down | `Alt+Up` / `Alt+Down` |
| File explorer | `F3` (toggle), `Ctrl+E` (focus) |
| Output panel | `` Ctrl+` `` |
| Integrated terminal | `Ctrl+J` |
| Line number mode | `F4` |
| Info / help page | `F1` |
| Run program | `F5` |
| Run with backend picker | `Ctrl+F5` |
| Stop execution | `F6` |
| Split vertical / horizontal / close | `Ctrl+W v` / `Ctrl+W s` / `Ctrl+W c` |
| Normal mode motions | `h j k l`, `w b`, `0 $`, `g G`, `%`, `Tab` / `Shift+Tab` |
| Enter Insert mode | `i I a A o O` |
| Visual mode | `v` |
| Delete / cut / yank / paste | `x`, `dd`, `dw`, `yy`, `yw`, `p`, `P` |
| Join lines / replace char / toggle case | `J`, `r<c>`, `~` |
| Command line mode | `:` |
| Go to definition / find references | `gd` / `gr` (command palette shortcuts) |

## Launching

`adesh editor` dispatches from `src/main.rs` to `src/cli/editor_launcher.rs`. `find_editor_binary` looks for `adesh-editor` (`.exe` on Windows) in this order: the `ADESH_EDITOR_BINARY` environment variable, the directory of the current executable, sibling cargo `target/debug` and `target/release` folders, `target` folders under the repository root, `~/.adesh/bin`, and PATH. It then runs the binary as a child process and propagates its exit code. The editor can also run standalone: `cargo build --package adesh-editor` produces the `adesh-editor` binary, which accepts an optional file or directory argument.

## Key abstractions

| Abstraction | Role |
| ----------- | ---- |
| `App` | Single struct holding all editor state: buffers, mode, workspace, viewer content, runner, LSP client |
| `Buffer` | A file's lines, cursor, secondary cursors, selection, scroll position, undo/redo stacks |
| `Modal` | Enum of about 30 dialog states (palette, find, viewers, git UI) |
| `Mode` | Normal / Insert / Visual / Command |
| `SplitTree` / `PaneState` | Recursive split layout with per-pane cursor and scroll state |
| `Runner` / `Backend` | Async process execution per backend flag; shared `ExecutionOutput` |
| `LspClient` | `als` child process with raw LSP framing; shared diagnostics, completions, hover, symbols |
| `EditorConfig` / `Theme` | TOML config and built-in color themes |
| `GitManager` / `FileGitStatus` | Repository branch, statuses, staged/unstaged lists, history, diff |

## Key source files

| File | Purpose |
| ---- | ------- |
| `editor/src/main.rs` | Terminal setup, panics hook, Tokio event loop |
| `editor/src/app.rs` | `App` state, `Modal` and `MenuTab` enums, action methods |
| `editor/src/input.rs` | Key and mouse dispatch, mode-specific key handling, `:` command parsing |
| `editor/src/ui.rs` | Ratatui rendering: menu bar, tabs, splits, panels, modals |
| `editor/src/buffer.rs` | Buffer model: lines, cursors, selection, undo/redo |
| `editor/src/runner.rs` | Backends, non-blocking `adesh run` execution, output cleaning, integrated terminal |
| `editor/src/lsp.rs` | LSP client: spawns `als`, JSON-RPC framing, shared results |
| `editor/src/highlighter.rs` | Syntax highlighting for about 15 languages |
| `editor/src/config.rs` | `editor.toml` config and theme definitions |
| `editor/src/palette.rs` | Command palette items and shortcuts |
| `editor/src/split.rs` | Split pane tree |
| `editor/src/explorer.rs` | File explorer tree, icons, context menu |
| `editor/src/git.rs` | Git status, diff, log, commit, branch state |
| `editor/src/search.rs` | Find, replace, and grep search state |
| `editor/src/workspace.rs` | Workspace root detection |
| `editor/src/mode.rs` | The four editing modes |
| `editor/tests/test_editor.rs` | Editor test suite (about 33 KB) |
| `src/cli/editor_launcher.rs` | `adesh editor` binary discovery and launch |
| `docs/EDITOR.md` | Usage guide: modes, shortcuts, commands, config |

## Architecture

```mermaid
flowchart TD
  Launch["adesh editor<br/>src/cli/editor_launcher.rs"] -->|spawns| App["App state<br/>app.rs"]
  App --> UI["UI rendering<br/>ui.rs, ratatui"]
  App --> Input["Input dispatch<br/>input.rs"]
  Input -->|mutates| Buf["Buffers<br/>buffer.rs: lines, cursors,<br/>undo and redo"]
  Input -->|Ctrl+P, Ctrl+F, modals| Pal["Palette, search, viewers<br/>palette.rs, search.rs"]
  App --> Exp["Explorer and git<br/>explorer.rs, git.rs"]
  App --> Runner["Runner<br/>runner.rs"]
  Runner -->|"adesh run --backend"| Adesh["adesh binary"]
  Runner -->|"output lines"| Out["Output panel and terminal<br/>ui.rs"]
  App --> LSP["LSP client<br/>lsp.rs"]
  LSP -->|"LSP over stdio"| ALS["als language server"]
  ALS -->|"diagnostics, completion,<br/>hover, symbols"| State["Shared state"]
  State --> App
  Out --> UI
```

## Integration points

- [ALS language server](apps--als): `editor/src/lsp.rs` spawns the `als` binary found on PATH and feeds its diagnostics, completions, hover, and symbol results into the editor UI.
- [Adesh CLI](apps--adesh-cli): `adesh editor` launches the editor through `src/cli/editor_launcher.rs`, and the editor shells out to `adesh run` to execute programs.
- [Execution backends](features--execution-backends): the `Backend` enum in `runner.rs` mirrors the CLI's backend flags, and the output panel shows execution status, exit code, and timing.
- [Semantics](systems--semantics) and [Type system](systems--type-system): reach the editor through `als`, which does the semantic analysis the editor displays.
- Package management: the workspace detector recognizes `Adesh.adl` manifests, and the Adesh menu exposes `:check` and the IR viewers for compiled output.

## Entry points for modification

- Add a keybinding: a match arm in `editor/src/input.rs`, and the user-facing table in `docs/EDITOR.md`.
- Add an action or dialog: an `App` method in `editor/src/app.rs`, a `Modal` variant, and rendering in `editor/src/ui.rs`; palette commands go in `editor/src/palette.rs`.
- Add a backend: a variant in `Backend` with its flag in `editor/src/runner.rs`, plus the `docs/EDITOR.md` backend table.
- Change LSP behavior: request and framing code in `editor/src/lsp.rs`, backed by changes on the [ALS](apps--als) side.
- Add a config option or theme: `editor/src/config.rs`, the TOML defaults, and the `docs/EDITOR.md` options table.
- Add tests: `editor/tests/test_editor.rs` is the single editor test module.
