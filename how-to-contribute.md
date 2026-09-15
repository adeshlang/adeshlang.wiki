# How to contribute

This section covers how to find work, move a change through review, and what "done" means for a pull request. The authoritative process document is `CONTRIBUTING.md` at the repository root; read it before opening a PR.

## Where to find work

- Open issues on the GitHub repository (bug reports, feature requests, examples, documentation).
- The roadmap in `docs/status-and-roadmap.md` lists planned work and the current project status.
- For large features, open an issue first and discuss the design before writing code.

## Pull request process

1. Fork the repository on GitHub and clone your fork.
2. Create a branch off `main` with a descriptive name (`git checkout -b my-feature`).
3. Make a focused change: small, reviewable diffs beat one giant PR.
4. Open a pull request against the `main` branch of `adeshlang/adeshlang`, describing what changed, why, and how it was tested.
5. Make sure CI is green before asking for review.

## Review expectations

- Reviewers read the diff and the PR description; keep both easy to follow.
- Prefer a few small PRs over one large one.
- Update version-sensitive material (docs, README badges) in the same PR that changes the behavior.
- Commit messages are imperative and describe the change, e.g. `Fix borrow checker edge case in closure captures`.

## Definition of done

- `cargo fmt --all -- --check` passes.
- `cargo clippy --workspace --all-targets --all-features -- -D warnings` passes.
- `cargo test --lib` and `cargo test --tests` pass.
- New or changed behavior is covered by tests.
- `docs/` is updated where the behavior is documented.
- Security vulnerabilities are reported privately via `SECURITY.md` (GitHub Security Advisories), never in public issues.

## Section contents

- [Development workflow](how-to-contribute--development-workflow): the branch, build, and push cycle.
- [Testing](how-to-contribute--testing): the test layers and how to add the right kind of test.
- [Debugging](how-to-contribute--debugging): reading diagnostic output and tracing compiler behavior.
- [Tooling](how-to-contribute--tooling): the workspace layout, build profiles, lint setup, and dev tools.
- [Patterns and conventions](how-to-contribute--patterns-and-conventions): coding style and project conventions.
