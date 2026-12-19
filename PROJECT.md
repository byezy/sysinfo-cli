# sysinfo-cli

[All projects](../../WORKSPACE.md)

Project record for this tree, reviewed 20 December 2026. Git facts are from this machine at review time, taken before this file was added.

| | |
|---|---|
| Path | `~/dev/tools/sysinfo-cli` |
| Kind | Tool or library |
| Stack | Rust |
| Repo | byezy/sysinfo-cli |
| State | clean, in sync, 2026-11-23 |

## What it is

Rust CLI wrapper around the sysinfo crate.

A lightweight and efficient Command Line Interface (CLI) wrapper around the [sysinfo](https://crates.io/crates/sysinfo) Rust crate. It provides a quick way to view system resources, hardware information, and running processes directly from your terminal.

Source of the description: `README.md`.

## Repository and code state

This folder is its own git repository.

- Branch: `main`
- Upstream: `origin/main`
- Remote: https://github.com/byezy/sysinfo-cli.git
- Ahead / behind: 0 ahead, 0 behind
- Commits: 8
- Latest commit: 2026-11-23 `a5f8930` Point workspace paths at ~/dev.
- Working tree: clean

## Review

Second pass on 20 December 2026. How this was judged, and how to refresh it, is in [_workspace/review/README.md](../../_workspace/review/README.md).

Depth for this pass: a file census, the test filenames, the README, and the git snapshot. Tests were not executed. There is no coverage percentage.

**Tests.** First-party source census: 6 source files, 0 test-like files. The count skips `node_modules`, build output, `.svelte-kit`, `third_party`, and rustdoc dumps. Shell, Markdown, and YAML are not in the source count. Runners seen: Cargo.toml.

**Code quality.** No test file matched the census against 6 source files. Six Rust source files under `src/` and no `tests/` or `*_test.rs`. Behavior is untested in-tree.

**Risks.** Git snapshot shows nothing more urgent than the test notes above.
