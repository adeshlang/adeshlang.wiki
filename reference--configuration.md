# Configuration

Configuration of AdeshLang is split between the runtime configuration struct, CLI flags, environment variables, `@compile` source directives, and the TUI editor's own settings file. The exhaustive CLI flag reference lives in `docs/cli-guide.md`; this page covers the verified knobs and where each is read.

## RuntimeConfig surface

`RuntimeConfig` in `src/toolchain/config/mod.rs` is the single runtime configuration struct. `RuntimeConfig::default()` is the baseline; presets `development()`, `production()`, and `safe()` adjust it for those profiles.

Major field groups:

| Group | Fields (defaults in parentheses) |
|---|---|
| Execution backend | `backend`: `interpreter` (default), `jit`, `native-jit`, `mixed`, `safe`, `bytecode`, `adaptive-jit`, `tiered-jit`, `aot`, `wasm`, and `gpu` (debug builds only) |
| Optimization | `opt_level`: `O0`-`O3` (default `O1`); `recursion_opt`: `full` (default), `tco`, `memo`, `jit-inline`, `none` |
| Memory | `stack_size` (128 MiB initial), `heap_size` (0 = unlimited), `adaptive_memory` (true), `max_stack_size` (1 GiB), `embedded` (false; stack + arena only, heap and ARC disabled) |
| Ownership checks | `check_ownership` (true), `check_moves` (true) |
| Testing | `run_tests` (false), `backend_check`, `fail_fast`, `include_tags`, `test_name`, `test_output_format` (`Text` or `Json`), `test_nocapture` |
| FFI | `ffi_debug`, `ffi_imports`, `lib_paths` (`-L`), `link_libs` (`-l`) |
| WASM | `wasm_modules` (extra modules exposed as imports) |
| GPU | `gpu_target` (`auto` default, `cuda`, `rocm`, `vulkan`, `metal`), `gpu_grid` `(1,1,1)`, `gpu_block` `(256,1,1)`, `gpu_shared_mem` (0) |
| IR dumps | `DumpOptions`: `dump_ast/hir/mir/lir/vir/mlir/bytecode/all`, `write_*_file`, `dump_cfg`, `write_cfg_file`, `mlir_enable_gpu` |
| IO | `IoConfig`: `buffered_stdout`, `interactive_input`, `no_color` |
| Output verbosity | `profile`, `verbose`, `quiet`, `disable_warnings`, `debug`, `show_memory` |
| Process watchdog | `run_timeout` (`Option<Duration>`, set by `--timeout` / `ADESH_RUN_TIMEOUT_MS`) |

## CLI flag to config mapping

`src/toolchain/cli/args.rs` parses flags into `RuntimeConfig`: `--backend`/alias flags like `--jit`, `--interpreter`, `--mixed`, `--safe`, `--bytecode`, `--adaptive`, `--tiered`; `--opt`/`-O0..-O3`; `--opt`-style memory flags `--stack-size`, `--heap-size`; `--gc arc|hybrid|full|manual` for GC policy; `--timeout`/`--timeout-ms` for the watchdog; `-L` and `-l` for FFI search paths and libraries; `--ffi-debug`, `--embedded`, and the `--dump-*` family. FFI configuration in `src/cli/config.rs` applies `lib_paths`, `link_libs`, and `ffi_debug` from the runtime config to the global FFI registry, auto-loads `libs` from the project's `adesh.adl`, registers `adl_modules` search paths, and selects the memory policy for embedded mode.

`docs/cli-guide.md` is the exhaustive flag reference, including the opt-level table (`-O0` fastest compile to `-O3` fastest runtime, default `-O1`), backend flags, `--gc` modes, and debug/dump flags. See [Adesh CLI](apps--adesh-cli) for how flags map to commands.

## Environment variables

Only variables that are actually read in the source tree are listed. The canonical prefix is `ADESH_`; `ADESHLANG_*` spellings of the core variables are retained as legacy aliases.

| Variable | Read by | Effect |
|---|---|---|
| `ADESH_HOME` / `ADESHLANG_HOME` | `src/toolchain/resolver.rs`, `src/toolchain/cli/env.rs`, `src/cli/native_engine.rs`, `src/backends/aot/cranelift_impl/linking.rs` | Installation home: toolchain root, stdlib, packages, cache, and AI model directories resolve under it |
| `ADESH_TOOLCHAIN` / `ADESHLANG_TOOLCHAIN` | `src/toolchain/resolver.rs`, `src/backends/aot/cranelift_impl/linking.rs` | Explicit LLVM toolchain root (used for `clang`, `lld`, `llc`) |
| `ADESH_LLVM` | `src/toolchain/resolver.rs:197`, `src/toolchain/cli/env.rs` | Pointer to an existing LLVM tree used during resolution |
| `ADESH_MLIR_OPT`, `ADESH_MLIR_TRANSLATE`, `ADESH_LLC`, `ADESH_CLANG` | `src/backends/mlir/pipeline.rs`, `src/backends/mlir/gpu.rs` | Override paths for the MLIR/LLVM tools the GPU pipeline invokes |
| `ADESH_TOOLCHAIN_MANIFEST` | `src/toolchain/manifest.rs` | Toolchain manifest override; may hold a URL or a local path |
| `ADESH_RUN_TIMEOUT_MS` | `src/runtime/thread/mod.rs` | Process watchdog timeout for `run`; kills a run that exceeds it |
| `ADESHLANG_DISABLE_WARNINGS`, `ADESHLANG_NO_WARNINGS` | `src/toolchain/config/mod.rs`, `src/parsing/unused_warnings.rs` | Presence (any value) disables compiler and runtime warnings |
| `ADESH_REPO` | `src/update/checker.rs`, `src/toolchain/manifest.rs` | Overrides the GitHub `owner/repo` that release and manifest URLs resolve to (default `adeshlang/adeshlang`) |
| `ADESH_UPDATE_URL` | `src/update/checker.rs` | Custom self-update feed URL |
| `ADESH_UPDATE_BRANCH` | `src/update/checker.rs` | Update branch to check (default `main`) |
| `ADESH_LLVM_SOURCE_URL` | `src/toolchain/source_build.rs` | Repository URL for source-built LLVM/MLIR |
| `ADESH_STD` / `ADESHLANG_STD` | `src/toolchain/cli/env.rs` | Standard library directory override |
| `ADESH_PACKAGES` / `ADESHLANG_PACKAGES` | `src/toolchain/cli/env.rs` | Packages directory override |
| `ADESH_CACHE` / `ADESHLANG_CACHE` | `src/toolchain/cli/env.rs` | Cache directory override |
| `ADESH_EDITOR_BINARY` | `src/cli/editor_launcher.rs` | Path to the `adesh-editor` executable |
| `ADESH_BINARY`, `ADL_BINARY`, `ALS_BINARY`, `ADESH_EDITOR_BINARY` | `editor/src/discovery.rs` | Executable lookup overrides for binary discovery |
| `ADESH_HOME` (venv) | `src/cli/commands.rs` | Locates the bundled Python virtualenv for the AI assistant (`<home>/ai/.venv`) |

The `adesh help` text in `src/toolchain/cli/args.rs` also advertises `ADESH_FAST_COMPILE`, `ADESH_ENABLE_LTO`, `ADESH_ENABLE_DCE`, and `ADESH_VERBOSE`; no source code reads those four, so treat them as advertised-but-not-yet-implemented.

## @compile directives

`src/cli/directives.rs` scans the first non-comment line of a source file for `@compile`. The first whitespace token names the backend; an empty directive defaults to `bytecode`. `src/main.rs` maps the token to a backend: `jit`, `bytecode`, `mixed`, `aot`, `wasm`, and `gpu` (debug builds only); unrecognized names fall back to the configured backend. The directive is stripped before parsing (`strip_compile_directive`). `docs/cli-guide.md` documents the precedence: CLI flags > `@compile` directive > config file > defaults.

## Editor configuration

`editor/src/config.rs` defines `EditorConfig`, loaded from `<config-dir>/adesh/editor.toml` (`dirs::config_dir()`; falls back to `~/.config/adesh/editor.toml`). Settable fields: `theme` (default "Adesh Dark"), `tab_width` (4), `use_spaces` (true), `line_numbers` ("absolute", `relative`, or `none`), `default_backend` ("Interpreter"), `language_server_path`, `auto_save`, `word_wrap`, `show_line_highlight`, `auto_close_brackets`, `show_trailing_whitespace`, `rainbow_brackets`, `indent_guides`. Eleven built-in themes ship in `Theme::all_themes()` (Adesh Dark, Adesh Light, Adesh Matrix, Tokyo Night, Catppuccin Mocha, Nord, Dracula, Gruvbox, Monokai, One Dark, Rose Pine). Keybindings are fixed and shown in the in-editor cheatsheet (`F1`, rendered by `editor/src/ui.rs`).

## DEFAULT_CONFIG TOML template

`src/toolchain/config/mod.rs` ships a `DEFAULT_CONFIG` constant, a TOML template with `[execution]` (`backend`, `opt_level`), `[io]` (`buffered_stdout`, `interactive_input`, `no_color`), `[debug]` (`profile`, `verbose`, `debug`), and `[dump]` (`dump_ast`, `dump_hir`, `dump_lir`, `dump_bytecode`) keys. `docs/cli-guide.md` documents a project-root `.adeshconfig.toml` config file with the same key shapes; the template is the in-tree reference for its content.

See [Adesh CLI](apps--adesh-cli) for command-level flag behavior and [Execution backends](features--execution-backends) for what each backend selects.
