# Reference

Reference material for AdeshLang: the configuration surface, the on-disk and in-memory data formats, and the dependency inventory. Each page lists verified facts with the source files that define them.

- [Configuration](reference--configuration): the `RuntimeConfig` surface in `src/toolchain/config/mod.rs`, CLI flag mapping, environment variables, `@compile` directives, editor settings, and the `DEFAULT_CONFIG` TOML template.
- [Data models](reference--data-models): the `adesh.adl` manifest and `adesh.lock` lockfile formats, installer, toolchain, update, and AI model manifests, plus a compact summary of the compiler's in-memory IR structures.
- [Dependencies](reference--dependencies): the dependency inventory by runtime: Rust workspace and per-crate dependencies, Python, Node, and Dart packages, and license hygiene.

For behavior-oriented pages, see [Adesh CLI](apps--adesh-cli), [Execution backends](features--execution-backends), and [By the numbers](by-the-numbers).
