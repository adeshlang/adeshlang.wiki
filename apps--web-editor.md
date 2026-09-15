# Web editor

`web_editor/` is a browser IDE for AdeshLang built with React, TypeScript, Monaco, and Vite. It is zero-server: code never leaves the client, because execution happens inside the page in a Web Worker, against a WebAssembly build of the Rust interpreter (or a TypeScript fallback interpreter). The directory has its own git history (`web_editor/.git` is a separate repository, and `/web_editor` is listed in the root `.gitignore`), but its runtime comes from the `crates/adesh-wasm` workspace crate.

## What actually runs in the browser

The worker holds two runtimes and picks between them at load time.

### The WASM core

The primary path is `crates/adesh-wasm`, a cdylib that compiles the workspace interpreter (`adeshlang::execution::runtime::Interpreter`) for `wasm32-unknown-unknown`. Despite what `web_editor/README.md` says about wasm-bindgen, no wasm-bindgen glue exists: `crates/adesh-wasm/src/lib.rs` exports raw C-ABI functions with `#[unsafe(no_mangle)]`, and `web_editor/src/adesh/wasm_loader.ts` instantiates the binary with plain `WebAssembly.instantiate` and marshals strings across linear memory by hand.

The exports are:

| Export | Purpose |
| ----- | ------ |
| `adesh_wasm_init` | initialization hook the loader calls after instantiate |
| `adesh_wasm_version` | returns the crate version as a C string |
| `adesh_wasm_alloc` / `adesh_wasm_free` | allocate and free byte buffers crossing the JS/WASM boundary |
| `adesh_wasm_free_string` | frees a returned C string |
| `adesh_wasm_run` | executes a module and returns a JSON `RunResult` |
| `adesh_wasm_check` | type-checks a module and returns JSON diagnostics |
| `adesh_wasm_format` | runs the official formatter and returns the result |

Each call allocates the UTF-8 input with `adesh_wasm_alloc`, invokes the export, reads the returned C string out of linear memory, parses it as JSON, and frees both buffers. `adesh_wasm_run` builds an `Interpreter` and a `ModuleLoader`, wraps execution in `stdio::start_output_capture()` / `stdio::finish_output_capture()` from `src/execution/runtime_core/stdio.rs` so prints land in memory instead of a file descriptor, and reports the elapsed time in `durationMs`. `adesh_wasm_check` calls the compiler's `check_module_in` and returns the first error as a diagnostic with line/column spans.

### The JavaScript fallback

`web_editor/src/adesh/interpreter.ts` is a full TypeScript port of the pipeline: tokenizer, parser, and an AST interpreter with its own virtual standard library and colorized output. The worker reaches for it only when the WASM binary fails to fetch or instantiate, and labels those results `Interpreter (In-Browser Runtime Fallback)`.

There is a third module, `web_editor/src/adesh/wasm_engine.ts`, a TypeScript compiler that emits raw WebAssembly binaries (LEB128 encoders, section emitters, a small import table for print). Nothing imports it, so it is an unwired experiment rather than part of the execution path.

### The worker protocol

`web_editor/src/adesh/worker.ts` boots by pre-initializing the WASM core, so the binary is warm before the first Run click. The UI talks to it through `web_editor/src/adesh/bridge.ts`, which owns the worker and wraps each exchange in a promise:

| Message | Direction | Meaning |
| ------- | --------- | ------- |
| `RUN` / `CHECK` / `FORMAT` | UI to worker | execute, verify, or reformat the active file |
| `CANCEL` | UI to worker | stop the current run |
| `OUTPUT` | worker to UI | one terminal item (stdout, stderr, or system line) |
| `DONE` | worker to UI | final `ExecutionResult` with status, timing, diagnostics, memory stats, and `backendUsed` |
| `CHECK_RESULT` / `FORMAT_RESULT` | worker to UI | responses to the check and format requests |

On `RUN`, the worker calls `adesh_wasm_run` once, then streams the captured stdout back line by line as `OUTPUT` messages before posting `DONE`. Because the wasm call is synchronous, WASM-path output arrives after the program finishes. The JavaScript fallback instead emits an item per print call through a callback, so its output is live.

```mermaid
flowchart TD
    App["App.tsx (workspace, tabs, shortcuts)"]
    Monaco["Monaco editor (Editor.tsx + syntax.ts)"]
    Bridge["AdeshRuntimeBridge (bridge.ts)"]
    Worker["worker.ts message router"]
    Loader["AdeshWasmCore (wasm_loader.ts)"]
    Wasm["adesh_wasm.wasm (crates/adesh-wasm)"]
    JS["JS fallback interpreter (interpreter.ts)"]
    Term["Terminal.tsx (ANSI and hex parsing)"]

    App -- "postMessage RUN / CHECK / FORMAT / CANCEL" --> Bridge --> Worker
    Worker -- "wasm ready" --> Loader
    Loader -- "WebAssembly.instantiate" --> Wasm
    Worker -- "wasm load or run failed" --> JS
    Worker -- "OUTPUT / DONE" --> App
    App --> Monaco
    App --> Term
```

## I/O redirection and cancellation

- WASM path: stdout and stderr are captured in memory by `src/execution/runtime_core/stdio.rs`, which swaps the runtime's print streams for buffers. No file descriptors are involved, which is why it works under `wasm32-unknown-unknown` with no libc.
- Fallback path: the TypeScript interpreter calls back into the worker per print, and the worker posts each item immediately.
- Cancellation also differs by backend. The JS interpreter checks an `isCancelled` flag inside its loop, so `CANCEL` stops it mid-run. The synchronous wasm call has no mid-run hook, so `AdeshRuntimeBridge.cancel()` posts `CANCEL` and, if the run has not finished 200 ms later, terminates and recreates the worker for a clean state. `web_editor/src/App.tsx` wires this to the Stop button and the Escape key.

## Editor and workspace

`web_editor/package.json` pins React 19, Monaco 0.52 through `@monaco-editor/react`, Vite 6, and Tailwind 4. `web_editor/src/App.tsx` orchestrates the whole UI:

- Monaco binding: `web_editor/src/components/Editor.tsx` registers the `.adesh` monarch language and the `adesh-dark` theme via `registerAdeshLanguage` in `web_editor/src/adesh/syntax.ts`, sets error markers from the current diagnostics, and adds Ctrl+Enter to run.
- Live diagnostics: edits are debounced for 300 ms, sent to the worker as `CHECK`, and the result becomes Monaco markers. On the wasm path this is a real type check; on the fallback path it is lexer and parser diagnostics only.
- Virtual workspace: files are React state persisted to `localStorage` under `adesh_files`. The Share button encodes the active file into the URL hash as `#code=...`, and opening such a link boots a `shared.adesh` file. Files can also be opened from disk, downloaded, or exported in bulk.
- Example gallery: `web_editor/src/adesh/examples.ts` bundles runnable programs (hello world, union and optional types, Two Sum, Fibonacci, matrix multiplication, pyramid patterns, structs) that replace the editor content on selection.
- Terminal: `web_editor/src/components/Terminal.tsx` parses ANSI SGR escapes into styled spans, with full tables for the 16-color and bright palettes plus truecolor, so styled output like `print(text, { color: "#EC4899", end: "" })` renders in color. The panel is resizable by dragging and can be maximized.
- Keyboard: Ctrl+Enter runs, Escape stops, Ctrl+L clears the terminal, Ctrl+B toggles the sidebar, Ctrl+` toggles the terminal.
- Analytics: `web_editor/src/analytics.ts` is cookieless. It generates a random session id, records Core Web Vitals with `PerformanceObserver`, forwards events to `gtag` only if one is already on the page, and also dispatches every event as an `adesh_analytics` DOM event.

## Deployment

`npm run build` produces a static bundle in `web_editor/dist/` that can be deployed to Vercel, GitHub Pages, Cloudflare Pages, or any static host. The WASM binary, around 8 MB in `web_editor/public/adesh_wasm.wasm`, reaches the bundle through two copies of the same logic: `web_editor/copy-wasm.js` (run by the `dev`, `build`, and `postbuild` npm scripts) and the `wasmAutoCopyPlugin` in `web_editor/vite.config.ts`, a `closeBundle` hook. Both prefer `web_editor/public/adesh_wasm.wasm` and fall back to `target/wasm32-unknown-unknown/release/adesh_wasm.wasm`, which is where building `crates/adesh-wasm` for `wasm32-unknown-unknown` leaves the cdylib.

`web_editor/vercel.json` configures the production host: `Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy` headers on every route, `application/wasm` with a one-year immutable cache for `/adesh_wasm.wasm`, `no-store` caching for `/sw.js`, and clean URLs. The dev server in `web_editor/vite.config.ts` sets the same isolation headers on port 3000 and emits workers as ES modules.

Offline use works through a PWA layer. `web_editor/public/sw.js` precaches the shell, the manifest, and the WASM binary, serves `.wasm` and static assets cache-first, and serves navigation network-first with a cache fallback. `web_editor/src/main.tsx` registers the service worker only in production builds.

## Key source files

| File | Purpose |
| ---- | ------- |
| `web_editor/src/App.tsx` | workspace state, run/stop/format actions, file tabs, shortcuts, modals |
| `web_editor/src/adesh/bridge.ts` | `AdeshRuntimeBridge`: owns the worker, promise-based run/check/format, cancel with worker reset |
| `web_editor/src/adesh/worker.ts` | worker message router: WASM-first execution with JS fallback |
| `web_editor/src/adesh/wasm_loader.ts` | `AdeshWasmCore`: fetch and instantiate the C-ABI module, manual string marshalling |
| `web_editor/src/adesh/interpreter.ts` | TypeScript tokenizer, parser, and AST interpreter used as the fallback runtime |
| `web_editor/src/adesh/syntax.ts` | Monaco monarch language and theme registration |
| `web_editor/src/adesh/examples.ts` | the bundled example gallery |
| `web_editor/src/adesh/formatter.ts` | indentation-only formatter used when the wasm formatter is unavailable |
| `web_editor/src/adesh/wasm_engine.ts` | unused TypeScript Adesh-to-WebAssembly binary compiler |
| `web_editor/src/components/Editor.tsx` | Monaco mounting, diagnostic markers, run shortcut, touch handling |
| `web_editor/src/components/Terminal.tsx` | ANSI and hex color parsing, styled output rendering |
| `web_editor/src/main.tsx` | React root, analytics init, service worker registration |
| `web_editor/src/analytics.ts` | cookieless analytics and Core Web Vitals |
| `web_editor/src/types.ts` | shared types: `OutputItem`, `ExecutionResult`, `AdeshDiagnostic`, `VirtualFile`, `ExampleCode` |
| `crates/adesh-wasm/Cargo.toml` | manifest for the wasm cdylib (edition 2024, no wasm-bindgen dependency) |
| `crates/adesh-wasm/src/lib.rs` | the wasm-side C ABI: run, check, format, memory helpers |
| `web_editor/copy-wasm.js` | copies `adesh_wasm.wasm` into `web_editor/dist/` and `web_editor/public/` |
| `web_editor/vite.config.ts` | React and Tailwind plugins, wasm auto-copy hook, dev headers |
| `web_editor/vercel.json` | production headers, wasm caching, clean URLs |
| `web_editor/public/sw.js` | service worker: precache, cache-first assets, network-first navigation |
| `web_editor/README.md` | feature and architecture overview (its wasm-bindgen claim is outdated) |

## Integration points

- The interpreter inside the wasm core is the same `Interpreter` and `ModuleLoader` the CLI runs; see [Execution engine](systems--execution-engine).
- [Adesh editor](apps--adesh-editor) is the desktop TUI counterpart: the same language services in a terminal host instead of a browser.
- How workspace crates like `crates/adesh-wasm` are built and shipped is covered in [Deployment](deployment--release-pipeline).

## Entry points for modification

- Editor features: `web_editor/src/adesh/syntax.ts` (highlighting, tokens, theme) consumed by `web_editor/src/components/Editor.tsx`.
- Execution behavior or the worker protocol: `web_editor/src/adesh/worker.ts` and its client `web_editor/src/adesh/bridge.ts`, with message types defined by the string checks in both files.
- Extending the native surface: add an export in `crates/adesh-wasm/src/lib.rs`, rebuild for `wasm32-unknown-unknown`, then add the wrapper in `web_editor/src/adesh/wasm_loader.ts`. Both sides must change together, since there is no generated binding.
- Examples gallery: `web_editor/src/adesh/examples.ts`, with the shape defined by `ExampleCode` in `web_editor/src/types.ts`.
- Deployment: `web_editor/vercel.json` for headers and caching, `web_editor/public/sw.js` for offline behavior, and `web_editor/copy-wasm.js` plus the `wasmAutoCopyPlugin` in `web_editor/vite.config.ts` for binary delivery.
