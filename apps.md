# Apps

This section covers the runnable programs built from the Cargo workspace: the `adesh` compiler and runtime CLI, the `adl` package manager, the `als` language server, and the `adesh-editor` TUI, plus the web editor and mobile app that run AdeshLang on other platforms. Where each one builds from is described in [Overview](overview) and [Architecture](overview--architecture).

- [Adesh CLI](apps--adesh-cli): the `adesh` binary at `src/main.rs` compiles, runs, tests, and inspects `.adesh` programs across all execution backends, manages the installed toolchain, and launches the TUI editor and the AI assistant.
- [Language server](apps--als): `als` at `als/` is the LSP server that brings diagnostics, completion, hover, and formatting to VS Code, Neovim, Helix, Emacs, and Sublime.
- [Adesh editor](apps--adesh-editor): `adesh-editor` at `editor/` is the ratatui-based terminal IDE that `adesh editor` starts.
- [Web editor](apps--web-editor): `web_editor/` is the browser editor built on React and Monaco that runs the interpreter in the browser through `crates/adesh-wasm`.
- [Mobile](apps--mobile): `mobile/` is a Flutter app plus a Rust bridge for running AdeshLang on Android and iOS.

The `adl` package manager at `src/bin/adl.rs` has no page of its own here; it is covered together with the dependency system in [Package management](features--package-management).
