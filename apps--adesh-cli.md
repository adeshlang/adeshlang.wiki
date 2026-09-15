# Adesh CLI

The `adesh` binary is the single entry point for compiling, running, testing, and inspecting AdeshLang programs. It turns command-line arguments into a `RuntimeConfig`, runs mandatory compile-time safety checks, selects one of the execution backends, and reports the result. This page documents the command surface and where each piece lives in the code.

## Purpose

`adesh` (built from `src/main.rs` against the `adeshlang` library in `src/lib.rs`) is the primary binary of the workspace. It runs `.adesh` files through any execution backend, compiles them to bytecode, native executables, shared libraries, and WebAssembly, formats and type-checks source, walks the compiler pipeline through IR dumps, and manages the installed toolchain. `adl`, `als`, and the editors are separate programs that this CLI also launches or coordinates with.

## Source layout and dispatch

CLI code is split across two directories:

- `src/cli/mod.rs` declares the CLI submodules and re-exports the toolchain CLI, so `main.rs` sees one flat namespace.
- `src/cli/` holds the run-time pieces: `backends.rs` (backend runners), `build.rs` and `build_args.rs` (the `build` command), `commands.rs` (usage, `init`, the AI launcher), `config.rs` (FFI and embedded-mode wiring), `directives.rs` (`@compile`), `editor_launcher.rs`, `ir_utils.rs` (IR dumps), `memory_stats.rs`, `parsing.rs` (parse plus ownership and memory-safety checks), `validation.rs` (embedded heap detection), plus `aot_utils.rs`, `native_engine.rs`, `ui.rs`, and `path_utils.rs`.
- `src/toolchain/cli/` holds the tooling commands: `args.rs` (the `ParsedArgs` parser and help/version text), `doctor.rs`, `env.rs`, `crypto.rs`, `pkg.rs`, `repair.rs`, `toolchain.rs`, and `install.rs`.

`src/main.rs` is a thin dispatcher. `main` calls `ParsedArgs::parse` (`src/toolchain/cli/args.rs`), handles `--help` / `--version` and color settings, arms the process watchdog, spawns a worker thread, and hands the parsed arguments to `real_main` (`src/main.rs:121`). `real_main` matches on `parsed.command` and calls the implementing module for each command. Argument parsing is two-pass: the first loop collects flags and positional arguments, and a second loop resolves options that take a separate value (`--opt`, `--backend`, `--stack-size`, `--heap-size`, `--timeout`, `--test-name`, `--format`, `--include-tags`).

## Main-thread watchdog and stack size

`main` (`src/main.rs:66`) takes two steps that keep the process robust:

- A watchdog is armed via `boot_cli_watchdog` (`src/runtime/thread/mod.rs`) with the timeout from `--timeout` / `--timeout-ms` or the `ADESH_RUN_TIMEOUT_MS` environment variable. The watchdog thread, named `adesh-watchdog`, kills a hung process with exit code 124. After the main work finishes, `disarm_watchdog` cancels it so a finished program can exit immediately.
- The real work runs on a spawned thread named `adesh-main` with `config.stack_size` bytes of stack. The default in `RuntimeConfig` (`src/toolchain/config/mod.rs`) is 128 MB, with adaptive growth up to 1 GB. If that thread panics, `main` prints an error and exits with code 101 instead of aborting the process mid-report.

Backend runners that spawn their own execution threads (the interpreter and JIT paths in `src/cli/backends.rs`) apply the same configured stack size.

## Backend selection

The `ExecutionBackend` enum in `src/toolchain/config/mod.rs` defines eleven backends. Selection order is: the backend flag on the command line, then `--backend=<name>`, then a `@compile` directive in the source header. The directive is detected and stripped by `src/cli/directives.rs`; a bare `@compile` defaults to the bytecode backend. `--use-lir` forces the LIR lowering path instead of VIR for the JIT family.

| Backend | Flag(s) | Notes |
| --- | --- | --- |
| Interpreter (default) | `--interpreter`, `--interp` | Most compatible; runs in `src/execution/runtime` |
| JIT | `--jit` | LIR executor |
| Native JIT | `--jit-native`, `--native-jit`, `--njit` | Cranelift code generation at runtime |
| Adaptive JIT | `--adaptive`, `--adaptive-jit`, `--ajit` | Speculative optimization |
| Tiered JIT | `--tiered`, `--tiered-jit`, `--tjit` | T0 to T1 to T2 tiers |
| Mixed | `--mixed`, `--hybrid` | JIT first, interpreter fallback |
| Safe | `--safe` | No JIT, full safety checks |
| Bytecode VM | `--bytecode`, `--vm`, `--bc` | Compiles to `.adeshbc`, runs in `src/execution/vm` |
| AOT | `--aot`, `--aot-native` | Cranelift ahead-of-time, then executes the binary |
| Wasm | `--wasm` | Compiles to WebAssembly; runs via `wasmtime` when present, otherwise falls back to the interpreter |
| GPU | `--gpu` | MLIR GPU pipeline, debug builds only; falls back to the interpreter when the toolchain is missing |

Optimization levels are set with `-O0` through `-O3`, `--opt <level>`, or `--opt=<level>` (`OptLevel` enum). `--memory` prints interpreter or JIT memory statistics after execution via `src/cli/memory_stats.rs`.

The backends themselves are documented in [Execution backends](features--execution-backends) and [Execution engine](systems--execution-engine); this page covers only the flags that select them.

## Commands

`real_main` dispatches on the first positional argument:

| Command | What it does | Implementation |
| --- | --- | --- |
| `run <file>` | Execute a program on the selected backend; `-e` / `--eval` runs inline code | `src/main.rs`, `src/cli/backends.rs` |
| `repl` | Interactive read-eval-print loop | `src/execution/runtime` (`Interpreter::repl`) |
| `editor [file\|dir]` | Launch the `adesh-editor` TUI as a child process | `src/cli/editor_launcher.rs` |
| `build <file>` | Compile to a native executable with output inference, caching, and cross-compilation targets; `build run` builds then runs | `src/cli/build.rs`, `src/cli/build_args.rs` |
| `compile <in> <out>` | Compile to bytecode (v2) | `src/execution/bytecode` |
| `compile-aot <in> <out>` | Legacy power-user AOT compile with all linker and format options | `src/main.rs`, `src/backends/cranelift_aot` |
| `compile-wasm`, `compile-wasm-js` | Compile to WebAssembly (optionally with a JS loader) | `src/backends/wasm` |
| `compile-native`, `compile-native-rust` | Native compilation through the generic backend | `src/backends/backend` |
| `disassemble <file>` | Disassemble a bytecode archive; `--write [file]` saves the text | `src/execution/bytecode` |
| `docs <in> <out_dir>` | Generate documentation from source | `src/utils/docgen` |
| `format` / `fmt <file>` | Format source to stdout, or in place with `--write`; `--check` exits 1 when unformatted; `--indent`, `--tabs` tune style | `src/utils/formatter` |
| `check <file>` | Syntax, semantics, type, and memory-safety validation without execution; `.adl` manifests and lockfiles route through the ecosystem parsers | `src/main.rs`, `src/ecosystem` |
| `init <dir>` | Scaffold a new project using the ADL layout | `src/cli/commands.rs`, `src/ecosystem/project` |
| `doctor` | Inspect toolchain and system health | `src/toolchain/cli/doctor.rs` |
| `env` | Show environment paths and toolchain details; `--json` and `--shell` change the output format | `src/toolchain/cli/env.rs` |
| `crypto` | Hashing and certificate utilities (`sha256`, `random`, `inspect-cert`) | `src/toolchain/cli/crypto.rs` |
| `ai <subcommand>` | AI assistant: `status`, `update`, `train`, `evaluate`, `generate`, and inference; falls back to a native in-process engine when Python is missing | `src/cli/commands.rs`, `src/cli/native_engine.rs` |
| `toolchain <subcommand>` | `list`, `path`, `check`, `current`, `update`, `install`, `expose`; install is version-pinned to LLVM 23.1.1 plus MLIR | `src/toolchain/cli/toolchain.rs`, `src/toolchain/cli/install.rs` |
| `update` / `rollback` | Self-update the installed binaries | `src/update` |
| `repair` | Repair broken toolchain and environment state | `src/toolchain/cli/repair.rs` |
| `pkg <subcommand>` | Package operations (`init`, `install`, `update`, `remove`, `list`) | `src/toolchain/cli/pkg.rs` |
| `target list` / `target info <triple>` | List or describe cross-compilation targets | `src/main.rs` |
| `gpu-check` | Probe GPU devices and MLIR toolchain compatibility; `-v` and `--json` adjust output | `src/main.rs`, `src/backends/mlir/gpu` |
| `clean` | Remove object and archive build artifacts in the current directory | `src/main.rs` |

There is no standalone `adesh test` command. Tests run through `adesh run`.

## Test runner

`adesh run --test <file> [test_name]` collects `test` blocks (grouped names such as `math__add`) and runs them with the interpreter-based executor in `src/testing`. Relevant flags: `--test-name <name>`, `--fail-fast`, `--backend-check` (runs the suite across backends and prints a comparison matrix), `--include-tags <tag>` / `--include-tags=<tag>`, `--format json|text`, `--nocapture`, and `--quiet`. The runner itself is covered in [Testing infrastructure](systems--testing-infrastructure).

## Developer tooling

- IR dumps: `--dump-ast`, `--dump-hir` (alias `--dump-ir`), `--dump-mir`, `--dump-vir`, `--dump-lir`, `--dump-mlir`, `--dump-bytecode`, `--dump-cfg`, and `--dump-all` print a representation to stderr; the `-write` variants (`--dump-hir-write [file]`, and so on) write it to a file with an auto-generated name. The pipeline lexes, parses, lowers to HIR/LIR, builds per-function CFGs, and emits VIR via MIR and MLIR via `src/backends/mlir` (`src/cli/ir_utils.rs`). See [Intermediate representations](systems--intermediate-representations) for what these IRs are.
- Memory reporting: `--memory` prints per-type and per-variable bytes for the interpreter, or compiled-function and cache stats for JIT (`src/cli/memory_stats.rs`).
- FFI flags: `-L<dir>` (library search paths), `-l<lib>` (libraries to link), `--import <header>` (extra headers), and `--ffi-debug` are applied to the global FFI registry in `src/cli/config.rs`, which also auto-registers libs and `adl_modules` search paths from the project's `adesh.adl`. AOT FFI, C headers (`--emit-header`), include dirs, and `--target=<triple>` are handled by the `build` and `compile-aot` commands.
- Embedded mode: `--embedded` disables heap and ARC, switching the memory policy to stack plus arena, and `src/cli/validation.rs` rejects any `alloc()` call at compile time.
- Program arguments: everything after `--` is passed to the running program through `parsed.program_args`.
- Profiling and limits: `--profile` prints execution time; `--stack-size` / `--heap-size` set runtime limits; `--timeout` arms the watchdog described above.

## `doctor`, `env`, and `crypto` diagnostics

`adesh doctor` (`src/toolchain/cli/doctor.rs`) prints a health report: version, OS, binary path, installation home, resolved LLVM toolchain, standard library location, static runtime library for AOT, Python availability for AI, Windows SDK state, PATH membership, and compilation cache status, then suggests `adesh repair` or reinstall when issues are found. `adesh env` (`src/toolchain/cli/env.rs`) shows the resolved paths with plain, `--json`, or shell-export output. `adesh crypto` (`src/toolchain/cli/crypto.rs`) offers file SHA-256 hashing, secure random bytes, and X.509 certificate inspection through the standard library crypto layer.

## CLI flow

```mermaid
graph TD
  A["adesh <command> [flags]"] --> B["ParsedArgs::parse / src/toolchain/cli/args.rs"]
  B --> C["RuntimeConfig + command match in src/main.rs"]
  C -->|help / version| D["Print, exit 0"]
  C -->|any work| E["Watchdog armed; adesh-main thread with 128 MB stack"]
  E --> F["run / build: mandatory type + ownership + memory-safety checks"]
  E --> G["toolchain / doctor / env / ai / crypto / update (direct handlers)"]
  F --> H["Backend from flag, --backend=, or @compile directive"]
  H --> I["Runner in src/cli/backends.rs"]
  I --> J["Interpreter / src/execution/runtime"]
  I --> K["JIT family: JIT, NativeJIT, Adaptive, Tiered, Mixed"]
  I --> L["Bytecode VM / src/execution/vm"]
  I --> M["AOT Cranelift / src/backends/cranelift_aot"]
  I --> N["Wasm / src/backends/wasm"]
  J --> O["Output, --memory stats, exit code 0 / 101 / 124"]
  K --> O
  L --> O
  M --> O
  N --> O
```

## Key source files

| File | Purpose |
| --- | --- |
| `src/main.rs` | Entry point, command dispatch, watchdog and thread setup, compile- and run-time safety enforcement |
| `src/toolchain/cli/args.rs` | `ParsedArgs` struct, two-pass flag parser, `help_message`, `version_message` |
| `src/toolchain/config/mod.rs` | `RuntimeConfig`, `ExecutionBackend`, `OptLevel`, `RecursionOptMode`, `DumpOptions`, default and preset configs |
| `src/cli/backends.rs` | Runners for every backend, including interpreter fallbacks and the MLIR GPU pipeline |
| `src/cli/parsing.rs` | Parse, decorator compile phases, RAII transform, compile-time memory-safety and ownership checks |
| `src/cli/validation.rs` | Embedded-mode heap allocation detection |
| `src/cli/directives.rs` | `@compile` directive detection and stripping |
| `src/cli/config.rs` | FFI registry wiring and embedded memory policy |
| `src/cli/ir_utils.rs` | AST/HIR/LIR/VIR/MLIR/CFG dumps |
| `src/cli/memory_stats.rs` | Interpreter and JIT memory usage reports |
| `src/cli/build.rs`, `src/cli/build_args.rs` | `build` command, `AotBuildConfig`, `BuildArgParser`, project target resolution |
| `src/cli/commands.rs` | Usage, `init`, Python resolution and `adesh ai` launcher |
| `src/cli/editor_launcher.rs` | Locates and spawns the `adesh-editor` binary |
| `src/cli/native_engine.rs` | Native in-process fallback for `adesh ai` |
| `src/runtime/thread/mod.rs` | Process watchdog (`boot_cli_watchdog`, exit 124) |
| `src/toolchain/cli/doctor.rs`, `env.rs`, `crypto.rs`, `pkg.rs`, `repair.rs`, `toolchain.rs`, `install.rs` | The `doctor`, `env`, `crypto`, `pkg`, `repair`, `toolchain` commands and install logic |

## Integration points

- Execution: the `run` command drives `Interpreter` in `src/execution/runtime` and the backend families in `src/backends/`. Details live in [Execution backends](features--execution-backends) and [Execution engine](systems--execution-engine).
- Package management: `adesh init`, `adesh check` on `.adl` files, `adesh build` project discovery, and the separate `adl` binary (`src/bin/adl.rs`) all use `src/ecosystem/`; see [Package management](features--package-management).
- Editors and AI: `adesh editor` spawns the `editor/` TUI binary, and `adesh ai` runs the Python model in `ai/` (`src/cli/commands.rs`); see [AI assistant](features--ai-assistant).
- Toolchain: `adesh toolchain install` provisions the pinned LLVM/MLIR toolchain and `adesh update` self-updates the binaries; see [Toolchain and self-update](systems--toolchain-and-update).
- Runtime behavior flags map directly onto `RuntimeConfig` fields; the full flag-to-config reference is in [Configuration](reference--configuration).

## Entry points for modification

- New command: add a match arm in `real_main` in `src/main.rs`, add the command to the `help_message` text in `src/toolchain/cli/args.rs`, and put the implementation in a module under `src/cli/` (or `src/toolchain/cli/` for tooling commands). Positional parsing treats the first argument as the command and the second as the input file, so no parser change is needed for simple two-argument commands.
- New flag: extend `ParsedArgs::parse` in `src/toolchain/cli/args.rs`. Flags that take a separate value need handling in the second pass too. If the flag changes runtime behavior, add a field to `RuntimeConfig` in `src/toolchain/config/mod.rs` and a sensible default, then read it in the runner.
- New backend: add a variant to `ExecutionBackend` and a `from_str` case in `src/toolchain/config/mod.rs`, a match arm in `real_main` (`src/main.rs`), and a runner function in `src/cli/backends.rs`.
- New `build` flag: extend `parse_build_args` in `src/cli/build.rs` and the builder in `src/cli/build_args.rs`, mirroring the `AotBuildConfig` fields.
