# Feature: Installation

Status: draft
Module: [`command-line`](./README.md)
Capabilities: `U11`
Depends on: [command-tree](./command-tree.md)

## Objective

A user installs one binary, `workbench`, with Cargo from a checkout or with Homebrew, on macOS or Linux. A release builds that binary for four targets and publishes each as an archive with its checksum, and the Homebrew formula installs the archive for the user's platform. When it is done, `cargo install --path . --locked` and `brew install` each put a working `workbench` on the path, and `workbench --version` prints the version of `Cargo.toml`.

## Interface

**With Cargo**, from a checkout of the repository:

```bash
cargo install --path . --locked
```

**Decided: `--locked`.** The usage guide writes `cargo install --path .`. This spec adds `--locked`, so the install builds with the crate versions of `Cargo.lock`, the ones CI checks with `--locked` ([ground-rules commands](../ground-rules/README.md#commands)) and `cargo deny check` approved. Without it, Cargo may pick newer crates that were never checked. The usage guide's form still installs.

**With Homebrew:**

```bash
brew install workbench
```

The formula's name and where it lives are open: see Open questions.

**Release targets**, the four that `cargo deny check` checks ([GR14](../ground-rules/README.md#rust-code-gr)):

| Platform | Target |
|---|---|
| macOS, Apple silicon | `aarch64-apple-darwin` |
| macOS, Intel | `x86_64-apple-darwin` |
| Linux, x86-64 | `x86_64-unknown-linux-gnu` |
| Linux, ARM | `aarch64-unknown-linux-gnu` |

**Files:**

| File | Holds |
|---|---|
| `.github/workflows/release.yml` | The release workflow |
| The Homebrew formula, `workbench.rb` | Downloads, checks and installs the archive |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CL40 | `cargo install --path . --locked` installs exactly one binary, `workbench` | CI |
| CL41 | On a version tag, `.github/workflows/release.yml` builds `workbench` for each of the four targets, and attaches to the release one archive per target, each with its SHA-256 checksum | CI |
| CL42 | The Homebrew formula downloads the archive for the user's platform, checks its SHA-256 checksum, and installs the one binary `workbench` | Review |
| CL43 | The formula's `test` block runs `workbench --version` | Review |

Windows is not built or supported ([X8](../ground-rules/no-network-supported-platforms.md)). The checksum is SHA-256 because a Homebrew formula states its download's checksum as `sha256`.

## Behaviour

**Cargo.** On macOS or Linux with Rust 1.100 or later, `cargo install --path . --locked` in a checkout puts `workbench` in Cargo's binary folder. `workbench --version` prints the `version` of `Cargo.toml` ([CL9](./command-tree.md)) (CL40).

**A release.** Pushing a version tag runs the release workflow. It builds the four targets and attaches four archives and their checksums to the release (CL41).

**Homebrew.** `brew install workbench` on an Apple silicon Mac downloads the `aarch64-apple-darwin` archive, checks its checksum, and installs `workbench`. `brew test workbench` runs `workbench --version` (CL42, CL43).

**A checksum that does not match.** Homebrew refuses to install, and nothing is put on the path (CL42).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A downloaded archive does not match its checksum | Homebrew's checksum error; nothing installed | Homebrew's |
| One target fails to build | The release workflow fails | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| CI job `cargo-install` | CI | `cargo install --path . --locked --root <temp>` exits `0`, `<temp>/bin` holds exactly `workbench`, and `<temp>/bin/workbench --version` prints the `Cargo.toml` version (CL40) |
| [`version_prints_the_cargo_version`](./command-tree.md) | Binary | `workbench --version` holds `env!("CARGO_PKG_VERSION")` ([CL9](./command-tree.md)) |
| Release workflow run on a test tag | CI | Four archives and four SHA-256 checksums are attached, one per target of the table (CL41) |
| `brew test workbench` | Review | Runs the formula's `test` block, `workbench --version`, and exits `0` (CL42, CL43) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Windows builds | not planned | [X8](../ground-rules/no-network-supported-platforms.md) |
| Publishing to crates.io | not planned | The sources name only `cargo install --path .` |

## Open questions

| Question | Blocks |
|---|---|
| Where the formula lives: a tap in this repository (`brew install <owner>/<tap>/workbench`) or Homebrew's own collection (`brew install workbench`), and so its exact name ([#16](https://github.com/Revanthshalon/semantic-workbench/issues/16)) | CL42, the install text of the usage guide |
| When one target fails to build, are the other archives still attached, or is none attached? | CL41, the release workflow's error case |
| Must the formula pass `brew audit --strict`? It matters if the formula goes to Homebrew's own collection | CL42's tests |
| The tag pattern that starts a release, such as `v*` | CL41 |
| The archive format and file names (`tar.gz`?), and whether the checksum is one file per archive or one file for all | CL41, CL42 |
| Whether Linux builds link glibc (`-gnu`) only, or also ship a static `musl` build | CL41 |
| Whether the formula updates itself from the release workflow, or is edited by hand for each release | CL42 |
| Whether a CI job `cargo-install` may be added: a change to CI is an Ask-first boundary ([ground-rules](../ground-rules/README.md#boundaries)) | CL40's test |
