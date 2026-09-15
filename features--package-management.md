# Package management

AdeshLang ships a package manager named ADL (also short for Adesh Dependency Language): a standalone `adl` CLI that scaffolds projects, manages dependencies declared in an `adesh.adl` manifest, resolves them into a deterministic `adesh.lock.adl` lockfile, and installs resolved packages into `adl_modules/`. The layer is additive and project-local: it parses manifests, keeps state under the project's `.adl/` directory, and does not replace any interpreter, backend, or build pipeline behavior. There is no remote registry yet; the "official" registry is a directory convention under the project, and source backends (path, git, workspace, archive, local, registry, mirror) are resolved from the local tree.

Implementation lives in `src/ecosystem/` behind a thin entry point at `src/bin/adl.rs`. The consolidated documentation is `docs/ECOSYSTEM_AND_ADL.md`.

## The adl CLI

`src/bin/adl.rs` is the whole binary: it calls `ecosystem::cli::run_from_env()` and prints any error. `AdlCommand` in `src/ecosystem/cli.rs` declares the command set; the ones with concrete dispatch arms:

| Command | Behavior |
| ------- | -------- |
| `adl new app|lib|workspace|plugin|package <name>` | Scaffolds a project from a `ProjectTemplate` and writes `adesh.adl` |
| `adl init` | Scaffolds the current directory |
| `adl add <name> <version>` / `adl remove <name>` | Edits the `dependencies` section of `adesh.adl` |
| `adl install`, `resolve`, `restore`, `update`, `upgrade` | Resolves, writes `adesh.lock.adl`, and populates `adl_modules/` (`--dry-run` prints the plan) |
| `adl build`, `run`, `test`, `check` | Re-resolves, persists the sanitized manifest and lockfile, and prints the build plan |
| `adl login <token>` / `adl logout` | Stores/removes the token at `.adl/credentials` |
| `adl publish` / `adl unpublish <version>` | Publishes to or removes from the project-local `official` registry |
| `adl clean` | Removes `.adl/artifacts`, `.adl/bin`, and `target` |
| `adl cache`, `doctor`, `locate-bin` | Cache paths, project diagnostics, binary discovery |
| `adl graph`, `tree`, `why <name>`, `list`, `info` | Inspect the resolved dependency graph |
| `adl workspace` | Workspace inspection |

The enum also declares `fmt`, `lint`, `doc`, `vendor`, `script`, `search`, `verify`, `package`, `generate`, `config`, `env`, `target`, `backend`, `benchmark`, `profile`, and `version`; they route through a shared metadata-command handler, and `docs/ECOSYSTEM_AND_ADL.md` lists full implementations for every subcommand as pending work, so treat those as placeholders rather than shipped features. The MCP server exposes the same operations as `adl_*` tools (see [MCP integration](features--mcp-integration)).

## The adesh.adl manifest

The manifest grammar is original (the design notes state it reuses no TOML, JSON, YAML, Cargo, or package.json syntax): named sections containing `key = value` fields, nested sections, arrays, and objects. `src/ecosystem/manifest.rs` parses it into a `Manifest` whose root `ManifestSection` holds `ManifestItem` variants: `Field`, nested `Section`, `Import`, `Binding` (`let`/`const`), and `Conditional` blocks. `ManifestValue` covers strings, numbers, bools, identifiers, version requirements (`^1.0.0`), semantic versions, paths, URLs, durations, arrays, objects, and null. `Manifest::load`/`parse`/`save` round-trip it, and `sanitize_confidential` splits secrets out (below).

The verified example manifest, `examples/adl/adesh.adl`:

```adl
project {
  name = "adl-sample-app"
  version = 0.1.0
  kind = app
  description = "Sample ADL ecosystem application"
  authors = ["AdeshLang Team"]
}

package {
  name = "adl-sample-app"
  edition = 2026
  license = "MIT"
}

compiler {
  backend = interpreter
  opt-level = O1
}

workspace {
  members = ["."]
}

dependencies {
  core = ^1.0.0
  util = { version = "~2.1.0", path = "./packages/util" }
}

scripts {
  build = { command = "adl build", description = "Build the sample app" }
  test = { command = "adl test", description = "Run the sample test suite" }
}
```

A real application manifest, `todo_app/adesh.adl`, uses the same grammar with object dependencies and string scripts:

```adl
project {
  name = "todo_app"
  version = "1.0.0"
  template = "app"
}
compiler {
  backend = "interpreter"
  opt-level = "debug"
}
dependencies {
  HTTP = {version: "^4.0.0"}
  Crypto = {version: "^1.0.0"}
  Regex = {version: "^1.0.0"}
}
scripts {
  start = "cargo run --bin adeshlang --manifest-path ../Cargo.toml -- run src/main.adesh"
  test = "cargo run --bin adeshlang --manifest-path ../Cargo.toml -- run tests/test_server.adesh"
}
```

`demo_project/adesh.adl` is an older bracket-style draft (`[project]` tables) predating the section grammar above; `examples/adl/` is the current format. Accessors on `Manifest` pull out the project name, version, workspace members, and `project_libs` (the field the FFI layer auto-links, see [FFI](features--ffi)).

## Projects and layout

`ProjectLayout` in `src/ecosystem/project.rs` owns the layout and templates. `ProjectTemplate` is `App`, `Library`, `Workspace`, `Plugin`, or `Package`. A scaffolded project gets:

```text
project/
  adesh.adl
  adesh.lock.adl
  adl_modules/          (populated by adl install)
  .adl/
    packages/  cache/  registry/  git/  downloads/  artifacts/  bin/
  src/main.adesh        (app, plugin, package templates)
  src/lib.adesh         (library template)
  packages/             (workspace template)
```

Template sources differ: `App`/`Package`/`Plugin` get a default app entry point, `Library` writes `src/lib.adesh` (the `export fn` pattern from `examples/adl/lib.adesh`), and `Workspace` creates a `packages/` directory. Workspace discovery (`workspace_member_paths`) walks each member path that contains its own `adesh.adl`.

## Version constraints

`src/ecosystem/version.rs` implements semver parsing and matching:

- `SemVer` is `major.minor.patch` plus dot-separated pre-release and build metadata (`1.2.3-rc.1+build.2` parses and prints back).
- `VersionReq` covers `*` (Any), `=x.y.z` (Exact), `^x.y.z` (Caret), `~x.y.z` (Tilde), `>`, `>=`, `<`, `<=`, and comma ranges (`>=1.0.0, <2.0.0`).
- Caret means compatible-with: same major for `^1.0.0`, same minor for `^0.2.0`, same patch for `^0.0.3`. Tilde pins major and minor. A bare version parses as Exact.

## Resolution

`src/ecosystem/resolver.rs` turns the manifest into a lockfile and a graph. `DependencySpec` carries name, requirement, `DependencySource`, and optional/features/target/profile fields. `DependencySource` enumerates the backends: `Registry { registry }`, `Git { url, rev }`, `Path`, `Workspace { member }`, `Archive`, `Local`, and `Mirror { registry }`.

`resolve_manifest` first discovers workspace members, adding each as a root-level dependency, then walks a queue of (parent, spec, relative root, path history), so nested member manifests resolve transitively. Available versions come from the source: registry sources list `<version>` directories under `.adl/registry/<registry>/<name>/`, path/local/archive sources read the dependency's own manifest, git sources resolve through `.adl/git` clones, and workspace members use their manifests directly. Versions sort, requirements match, conflicts are detected and resolved (two requirements on one package must both be satisfiable), and cycles are rejected using the path history. The result is a `ResolvedManifest` (lockfile plus `DependencyGraph`); the graph supplies `tree_lines` for `adl tree`, `to_graph_lines` for `adl graph`, and `find_by_name` for `adl why`.

## The lockfile

`adesh.lock.adl` (the path comes from `ProjectLayout::lockfile_path`) records the resolution. `LockFile` holds lock format version `"1"`, an RFC 3339 `generated-at` timestamp, the compiler and ADL versions, the root package id, the dependency list, metadata, a confidential map, and a signature. Each `LockDependency` records `package-id` (`name@version`), name, resolved version, original requirement, `checksum`, `sha256`, `source { kind, location }`, features, registries, transitive ids, and optional target and profile.

From `examples/adl/adesh.lock.adl`:

```adl
lock {
  version = "1"
  generated-at = "2026-07-01T00:00:00Z"
  compiler-version = "0.3.0"
  adl-version = "0.3.0"
  package-id = "adl-sample-app"
  dependencies = [
    {
      package-id = "core@1.0.0"
      name = "core"
      version = "1.0.0"
      requirement = "^1.0.0"
      checksum = "0000000000000000"
      sha256 = "0000000000000000"
      source = { kind = "registry", location = "official" }
    }
  ]
}
```

Two integrity details are worth knowing before relying on them:

- The `sha256` field is not a SHA-256 digest. Both `checksum` and `sha256` are filled by `synthetic_checksum` in `src/ecosystem/resolver.rs`, a 16-hex-digit polynomial rolling hash (multiplier 131) over a string such as the package id or source location. The lockfile signature is likewise `compute_signature`, an FNV-style hash (prime 16777619) over the lock's version fields and dependency identities, stored in 16 hex digits and checked by the `verifies_lockfile_signatures` test. Real content digests and optional signing/encryption are listed as pending work in the guide, so treat these fields as tamper-evidence placeholders for now (see [Security](security)).
- `sanitize_confidential` on the manifest strips designated secret values out of `adesh.adl` and stores them in the lockfile's `confidential` map, so committed manifests stay clean while `adl build`/`run`/`test`/`check` still resolve with the secrets present. The `confidential_values_move_out_of_manifest_into_lockfile` test pins this.

```mermaid
flowchart TD
    manifest["adesh.adl"] --> load["Manifest::parse<br/>src/ecosystem/manifest.rs"]
    load --> sanitize["sanitize_confidential:<br/>secrets leave the manifest"]
    sanitize --> resolver["DependencyResolver::resolve_manifest"]
    resolver --> ws["Workspace members<br/>(nested adesh.adl manifests)"]
    resolver --> sources["Source backends:<br/>registry / git / path / local /<br/>archive / mirror / workspace"]
    sources --> versions["Available versions<br/>(.adl/registry/<reg>/<name>/<version>)"]
    versions --> select["Match against VersionReq<br/>(caret / tilde / ranges)"]
    select --> graph["DependencyGraph nodes + edges<br/>cycle and conflict detection"]
    sanitize -->|"confidential map"| lock
    graph --> lock["adesh.lock.adl<br/>+ FNV-style signature"]
    lock --> modules["populate adl_modules/<dep>/"]
    graph --> inspect["adl graph / tree / why / list / info"]
    graph --> plan["adl build / run / test / check"]
```

## adl_modules and compiler integration

`adl install` (and friends) end with `ProjectLayout::populate_adl_modules`, which copies each resolved dependency into `adl_modules/<name>/`: path/local/workspace sources copy their directories, git sources copy from the `.adl/git/<hash>` clone, and registry sources copy from `.adl/registry/.../<version>`. Existing copies are replaced wholesale.

The compiler consumes `adl_modules` through `apply_ffi_cli_config` in `src/cli/config.rs`: at startup the `adesh` CLI walks up from the working directory until it finds an `adl_modules/` directory, then registers each dependency's root, `bin`, `lib`, `target/release`, `target/debug`, `build`, and `src` subdirectories as FFI search paths, and auto-loads any `project_libs` declared in the project's own `adesh.adl` and in each dependency's manifest. So installed packages surface to `extern` declarations and `-l` linking without manual flag plumbing (see [FFI](features--ffi) and [Adesh CLI](apps--adesh-cli)).

## The registry story

There is no network registry. `adl login <token>` writes the token to `.adl/credentials`; `adl publish` requires it and then copies the project's `adesh.adl` into `.adl/registry/official/<name>/<version>/` alongside a placeholder `package.tar.gz` (the file literally contains `ADL_PACKAGE_DATA`), and `adl unpublish <version>` removes that directory. In other words, the `official` registry named in lockfile sources is a project-local convention, and registry resolution lists versions by directory. The progress document lists the production gaps explicitly: registry/mirror/git/archive backends with real fetch and cache behavior, publish/unpublish validation, workspace coordination, build profile merging, and optional lockfile encryption and signing are pending. Until then, path and workspace sources are the reliable way to share code between projects.

## Tasks and scripts

`src/ecosystem/tasks.rs` defines `TaskDefinition` (name, command, args, environment, `dependencies`, `parallel`, `condition`, `inputs`, `outputs`, `platform`) and a `TaskRunner`. `run` executes dependencies first, skips when `is_up_to_date` reports every output exists and the newest input mtime is not newer than the oldest output mtime (the `task_runner_up_to_date_works` test), and skips tasks whose platform filter does not match the current OS. The manifest's `scripts` section feeds this runner; `todo_app/adesh.adl` above shows the string form and `examples/adl/adesh.adl` the object form with a description.

## Tests

`tests/adl_ecosystem.rs` covers the whole flow: nested manifest section parsing, semver and requirement matching, scaffolding a local layout, dependency graphs with root and direct dependencies, confidential-value redaction into the lockfile, the `info`/`list`/`graph`/`tree`/`why` commands, workspace and transitive resolution, task up-to-date checks, cycle detection, conflict resolution, lockfile signature verification, publish and unpublish, and `adl_modules` folder resolution (which compiles and runs an `export fn` from an installed module). `examples/adl/README.md` documents the example workflow, and `examples/package_management_demo/` walks the project-local flow including how the JIT/AOT backends resolve `@cImport` declarations against `adl_modules` paths.

## Key source files

| File | Purpose |
| ---- | ------- |
| `src/bin/adl.rs` | The `adl` binary entry point |
| `src/ecosystem/mod.rs` | Ecosystem module root and re-exports |
| `src/ecosystem/cli.rs` | `AdlCommand` set, dispatch, publish/unpublish, metadata commands, help text |
| `src/ecosystem/manifest.rs` | `adesh.adl` grammar: sections, items, values, confidential sanitization |
| `src/ecosystem/version.rs` | `SemVer` and `VersionReq` parsing and matching |
| `src/ecosystem/resolver.rs` | `DependencyResolver`, source backends, graph building, `synthetic_checksum` |
| `src/ecosystem/lockfile.rs` | `adesh.lock.adl` model, parsing, FNV-style signature |
| `src/ecosystem/project.rs` | `ProjectLayout`, templates, `.adl/` tree, `adl_modules` population, workspace discovery |
| `src/ecosystem/tasks.rs` | `TaskDefinition` and `TaskRunner` with up-to-date checks |
| `src/cli/config.rs` | `apply_ffi_cli_config`: `adl_modules` search paths and manifest `project_libs` auto-linking |
| `tests/adl_ecosystem.rs` | Integration tests for manifest, resolution, lockfile, tasks, and commands |
| `examples/adl/` | Manifest, lockfile, entry point, and library examples |
| `examples/package_management_demo/` | End-to-end demo including backend FFI resolution |
| `docs/ECOSYSTEM_AND_ADL.md` | Progress, usage guide, and pending-work inventory |

## Entry points for modification

**Adding a manifest section or field.** Extend the grammar handling in `src/ecosystem/manifest.rs` (the `Parser` and `ManifestValue` variants), then add an accessor like `project_libs` for consumers. The guide's priority list names `registry`, `publishing`, `security`, `targets`, and `features` as section families to grow next.

**Adding a source backend.** Add a `DependencySource` variant in `src/ecosystem/resolver.rs`, implement version discovery in `get_available_versions`, materialization in `populate_adl_modules` in `src/ecosystem/project.rs`, and a copy branch in the lockfile source kind. Real git fetch and archive extraction are the documented gaps.

**Making integrity real.** Replace `synthetic_checksum` in `src/ecosystem/resolver.rs` with a content digest for the `sha256` field, and move `compute_signature` in `src/ecosystem/lockfile.rs` to a keyed hash if signing is required; both are called out as pending in `docs/ECOSYSTEM_AND_ADL.md` and both have tests that will need updating (`verifies_lockfile_signatures`).

**Wiring commands to the compiler.** `adl build`/`run`/`test`/`check` currently resolve and print a plan; connecting them to the actual compile pipeline means invoking the `adesh` CLI flow with the manifest's `compiler` section mapped onto `RuntimeConfig` (see [Adesh CLI](apps--adesh-cli)).

**A shared registry.** The publish path in `src/ecosystem/cli.rs` writes to `.adl/registry/official`; redirecting it to a remote index and teaching the resolver to fetch, cache into `.adl/cache` and `.adl/downloads`, and verify checksums is the registry work described as pending.

## Related pages

- [Adesh CLI](apps--adesh-cli) - the `adesh` side that consumes `adl_modules` and the compiler config
- [FFI](features--ffi) - how installed packages become FFI search paths and link libraries
- [MCP integration](features--mcp-integration) - the `adl_*` tools that drive this CLI from AI assistants
- [Security](security) - lockfile integrity, confidential-value handling, and the supply-chain surface
- [Data models](reference--data-models) - the manifest, lockfile, and graph data structures
- [Execution backends](features--execution-backends) - how resolved projects pick interpreter, JIT, or AOT
