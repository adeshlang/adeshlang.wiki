# Mobile

`mobile/` runs AdeshLang on phones. It has two parts: `mobile/bridge/`, a Rust workspace crate that wraps the interpreter behind a C ABI, and `mobile/flutter/`, a Flutter app that calls that ABI through `dart:ffi`. Android is the target the build scripts automate; the same Dart code also runs on iOS, Linux, macOS, Windows, and web, with the caveats listed under limitations below.

## The bridge crate

`mobile/bridge/Cargo.toml` builds `adesh-mobile-bridge` (library name `adesh_mobile_bridge`) with crate types `cdylib`, `staticlib`, and `rlib`. It depends on the root `adeshlang` crate by path, plus serde and serde_json for the JSON results, libc for the output pipes, and once_cell for the capture lock. The cdylib form is what gets packed into the Android APK; the staticlib form is how the same code links into iOS or macOS app binaries.

The binding surface is hand-written C ABI, not JNI, uniffi, or flutter_rust_bridge. `mobile/bridge/src/api.rs` exposes:

| Function | Purpose |
| -------- | ------- |
| `adesh_session_create()` | returns a boxed `AdeshSession` as a pointer |
| `adesh_session_destroy(session)` | frees the session |
| `adesh_run(session, code, filename)` | executes the program, returns a JSON `ExecutionResult` C string |
| `adesh_check(session, code, filename)` | runs static verification, returns a JSON diagnostics array |
| `adesh_cancel(session)` | sets the session's cancellation flag, returns 1 |
| `adesh_format(code)` | formats source with the official formatter, returns a C string |
| `adesh_free_string(ptr)` | frees any string the bridge returned |
| `adesh_get_version()` | returns `AdeshLang v0.3.0 (Mobile Bridge)` |

### Session design

`mobile/bridge/src/session.rs` holds `AdeshSession`, which carries a `RuntimeConfig` and an `Arc<AtomicBool>` cancellation token. Every `adesh_run` goes through a three-stage pre-flight before any code executes:

1. semantic indexing via `adeshlang::semantics::index_source_in`
2. type checking via `check_module_in`
3. ownership and borrow validation via `adeshlang::cli::parsing::check_ownership_and_parse_in`

Any diagnostic aborts the run with `Static verification failed` and the diagnostics attached. Execution then happens on a dedicated thread named `adesh-mobile-interp` with a 32 MB stack, using the same `Interpreter` and `ModuleLoader` the CLI uses, and afterwards drains timers with `run_event_loop_until_idle()` so async code settles before the result returns.

The backend is pinned, not chosen. `AdeshSession::new()` forces `ExecutionBackend::Interpreter`, and both `run()` and `get_backend_name()` contain asserts that re-verify it, with comments marking the requirement as critical. Cancellation is cooperative: the flag is checked before the run starts and again after the thread joins, and a cancelled run reports status `cancelled`.

### Output capture

`mobile/bridge/src/output.rs` provides `OutputCaptureGuard`. On unix it duplicates file descriptors 1 and 2, points them at a pipe with `dup2`, and drains that pipe on a background reader thread with a 4096-byte buffer, which is what prevents deadlock once output exceeds the 64 KB pipe buffer. `finish()` flushes the runtime's buffered writers, restores the real descriptors, closes the write end so the reader sees EOF, and joins the thread; `Drop` restores descriptors even on panic. All of this is `#[cfg(unix)]`. On non-unix builds, `start()` and `finish()` degrade to no-ops that return empty strings, so a Flutter desktop run on Windows shows no program output.

`mobile/bridge/src/diagnostics.rs` defines the `Diagnostic` type (severity, line, column, length, optional code) and `parse_diagnostic_from_error`, which recovers positions from human-readable error strings by looking for `line N` and `column N` patterns, and classifies messages as `TypeError`, `OwnershipError`, `SyntaxError`, or `RuntimeError`.

## The Flutter app

`mobile/flutter/lib/main.dart` starts a MaterialApp titled Adesh Editor with a dark theme at `SplashScreen`, which leads to `HomeScreen`. The screens in `mobile/flutter/lib/screens/`:

- `home_screen.dart` manages the file list: recents, create, open, and delete, plus navigation to the examples, learn, and settings screens.
- `editor_screen.dart` is the main editing surface, with run, check, and format actions, a console panel, and a diagnostic bar.
- `examples_screen.dart` and `learn_screen.dart` present the bundled tutorial programs.
- `settings_screen.dart` holds app preferences.
- `splash_screen.dart` is the launch animation.

The bridge glue lives in `mobile/flutter/lib/bridge/`:

- `adesh_bridge.dart` defines `AdeshNativeBridge`, a `dart:ffi` singleton. It resolves the library per platform: `libadesh_mobile_bridge.so` on Android and Linux, `DynamicLibrary.process()` on iOS and macOS (static link required), and `adesh_mobile_bridge.dll` on Windows. Each call marshals UTF-8 strings in with `toNativeUtf8`, decodes the JSON result with `json.decode`, and frees the returned pointer in a `finally` block. If any symbol lookup fails, `isAvailable` stays false and results carry an explanatory error instead of crashing.
- `adesh_bridge_types.dart` holds the Dart mirrors of `ExecutionStatus`, `Diagnostic`, and `ExecutionResult`, each with a `fromJson` decoder.
- `adesh_runner.dart` defines `AdeshRunner`, which pushes every run, check, and format onto a background isolate with `compute` so long programs do not block the UI. When stdin text is supplied it prepends `input.mock([...])` to the program before running. `editor_screen.dart` owns one `AdeshRunner` and calls `runCode`, `checkCode`, and `formatCode` from its toolbar actions.

There is no Monaco on phones. `mobile/flutter/lib/syntax/adesh_syntax.dart` and `adesh_code_controller.dart` implement a custom highlighter and editor controller, and `mobile/flutter/lib/widgets/` holds the console panel, the ANSI text renderer, an autocomplete popup, a keyboard accessory bar, line numbers, and a diagnostics bar. Files are real files on the device: `mobile/flutter/lib/services/file_service.dart` writes `.adesh` files into the app documents directory through `path_provider` and tracks recents in `SharedPreferences` (`share_plus` and `file_picker` handle import and export), while `example_service.dart` loads the ten bundled programs from `mobile/flutter/assets/examples/` (`01_hello_world.adesh` through `10_advanced.adesh`). `mobile/flutter/pubspec.yaml` declares the `adesh_mobile` app and its plugin dependencies, and the repo carries android, ios, linux, macos, web, and windows platform directories.

## Build flow

`mobile/build_bridge.sh`, `mobile/build_bridge.ps1`, and `mobile/build_bridge.bat` do the same job in three shells:

1. locate the Android NDK, from `ANDROID_NDK_HOME` or common install paths such as `$HOME/Android/Sdk/ndk`, `$env:LOCALAPPDATA\Android\Sdk\ndk`, or `C:\Android\Sdk\ndk\27.0.11902837`
2. run `cargo ndk -t arm64-v8a -t x86_64 -o mobile/flutter/android/app/src/main/jniLibs --manifest-path mobile/bridge/Cargo.toml build --release`

The resulting `.so` files land in `mobile/flutter/android/app/src/main/jniLibs/arm64-v8a/` and `.../x86_64/`, where the Gradle build packs them into the APK. A normal `flutter run` or `flutter build apk` then produces the app. `docs/mobile.md` is a one-line PowerShell note recording the same `cargo ndk` command for a single `arm64-v8a` target.

iOS is not automated. There is no Xcode build script, and since the Dart side falls back to `DynamicLibrary.process()` on iOS and macOS, the staticlib has to be linked into the app binary before any symbol lookup succeeds.

```mermaid
flowchart TD
    subgraph Flutter["Flutter app (mobile/flutter/lib)"]
        UI["Screens: splash, home, editor, examples, learn, settings"]
        Runner["AdeshRunner (background isolate)"]
        FFI["AdeshNativeBridge (dart:ffi)"]
        Console["Console panel with ANSI rendering"]
    end
    subgraph Bridge["mobile/bridge (Rust cdylib and staticlib)"]
        ABI["C ABI: session create and destroy, run, check, cancel, format, free string"]
        Sess["AdeshSession (backend pinned to Interpreter)"]
        Verif["Pre-flight: semantics, types, ownership"]
        Cap["OutputCaptureGuard (POSIX pipe redirect)"]
    end
    Core["adeshlang: Interpreter and ModuleLoader"]

    UI --> Runner --> FFI
    FFI -- "libadesh_mobile_bridge.so or process()" --> ABI
    ABI --> Sess
    Sess --> Verif
    Verif --> Cap
    Cap --> Core
    Core -- "captured stdout and stderr" --> Cap
    Cap -- "JSON ExecutionResult" --> ABI
    ABI -- "JSON string" --> FFI
    FFI --> Runner
    Runner -- "ExecutionResult" --> UI
    UI --> Console
```

## Limitations versus desktop

- Interpreter only. `AdeshSession` pins `ExecutionBackend::Interpreter` with asserts, so there is no Native JIT, no AOT compilation, and no GPU backend on device.
- No `call` FFI. The `libffi` dependency in the root `Cargo.toml` is cfg-gated to `all(not(target_os = "android"), not(target_arch = "wasm32"))`, so programs that call native libraries do not work on Android.
- Output arrives once at the end. `adesh_run` returns a single JSON blob containing the whole stdout and stderr; there is no per-line streaming mid-run, so the console panel updates after the run completes.
- Output capture is unix-only. The pipe redirect in `mobile/bridge/src/output.rs` is `#[cfg(unix)]`, so desktop Windows runs of the Flutter app execute the program but capture nothing.
- Runtime error positions are best-effort. `parse_diagnostic_from_error` scrapes line and column out of message text, so positions can be approximate where the message lacks them.

## Key source files

| File | Purpose |
| ---- | ------- |
| `mobile/bridge/Cargo.toml` | bridge crate manifest: cdylib, staticlib, and rlib, path dependency on `adeshlang` |
| `mobile/bridge/src/api.rs` | the C ABI functions the app calls |
| `mobile/bridge/src/session.rs` | run, check, format, and cancel logic; interpreter pinning; 32 MB execution thread |
| `mobile/bridge/src/output.rs` | POSIX pipe stdout/stderr capture guard with panic-safe restore |
| `mobile/bridge/src/diagnostics.rs` | `Diagnostic` type and error-string position recovery |
| `mobile/bridge/src/lib.rs` | module declarations and re-exports |
| `mobile/build_bridge.sh` | bash NDK build for arm64-v8a and x86_64 into jniLibs |
| `mobile/build_bridge.ps1` | PowerShell equivalent |
| `mobile/build_bridge.bat` | cmd equivalent |
| `mobile/flutter/lib/bridge/adesh_bridge.dart` | `AdeshNativeBridge`: dart:ffi bindings and per-platform library resolution |
| `mobile/flutter/lib/bridge/adesh_runner.dart` | `AdeshRunner`: isolate wrapper for run, check, and format |
| `mobile/flutter/lib/bridge/adesh_bridge_types.dart` | Dart models decoding the bridge's JSON |
| `mobile/flutter/lib/main.dart` | app entry, MaterialApp and splash navigation |
| `mobile/flutter/lib/screens/editor_screen.dart` | editor UI with run, check, and format actions |
| `mobile/flutter/lib/services/file_service.dart` | device file storage and recents list |
| `mobile/flutter/lib/services/example_service.dart` | index of the bundled examples |
| `mobile/flutter/lib/syntax/adesh_syntax.dart` | custom syntax highlighting rules |
| `mobile/flutter/pubspec.yaml` | app manifest, plugin dependencies, asset declarations |
| `docs/mobile.md` | one-line PowerShell build note for the arm64-v8a bridge |

## Integration points

- The interpreter the bridge pins is the same one described in [Execution engine](systems--execution-engine); the pre-flight checks in `mobile/bridge/src/session.rs` are the same semantic, type, and ownership passes the CLI runs before execution.
- The bridge is itself an FFI boundary, and the language's `call` feature it cannot provide on Android is covered in [FFI](features--ffi).

## Entry points for modification

- Add a native capability: add the export to `mobile/bridge/src/api.rs` and mirror the function typedef and wrapper in `mobile/flutter/lib/bridge/adesh_bridge.dart`. Both sides must change together; there is no generated binding.
- Change verification, execution, or cancellation: `mobile/bridge/src/session.rs`.
- Change output handling or support non-unix capture: `mobile/bridge/src/output.rs`.
- Add examples: drop a `.adesh` file in `mobile/flutter/assets/examples/` and register it in `mobile/flutter/lib/services/example_service.dart`.
- Add ABIs or automate iOS: edit `mobile/build_bridge.ps1`, `mobile/build_bridge.sh`, and `mobile/build_bridge.bat` together, since they duplicate one script in three shells.
