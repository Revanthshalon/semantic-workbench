# Module: Ground rules: R1

Status: approved
Module id: `ground-rules`
Capabilities: `X1` to `X8`, `X10`
Depends on: none
Consolidates: [capability-map.md](../../capability-map.md) §X, `Cargo.toml`, `rust-toolchain.toml`, `deny.toml`, `Makefile`, `.github/workflows/ci.yml`, [ADR 0003](../../adrs/0003-the-graph-changes-only-on-index.md), [ADR 0022](../../adrs/0022-ai-tools-reach-the-graph-through-utcp.md) (standard error), [ADR 0011](../../adrs/0011-mcp-modes-and-read-only-operations-over-ssh.md) (network)

## Objective

This module holds the rules that every `workbench` command and every module of the code keeps. It has no code of its own. Its users are the people and agents who write the other modules, and the reviewers who check them. It sets how a command uses standard output, standard error and exit codes, what `index` skips, how indexes and queries share the store, and what the tool never does, such as reach the network. It also sets the rules of the Rust code: the lints, the toolchain, where code goes, which crates may be added, and how a change is tested and committed. When it is done, every other spec can say "the ground rules apply" and repeat none of them, and CI refuses a change that breaks a rule a tool can check.

## Rule tests that run through a later feature

A rule of this module is proven by a test that runs the code of another module. The test is named here and passes once that module is done. X4 needs the file walk of [code-indexing/file-walk](../code-indexing/file-walk.md), X10 needs the parser, X1 needs the UTCP templates of [utcp-manual](../utcp-manual/README.md), and X2, X3 and X10 need the command line wired.

## Features

| Feature | Covers | Rules | Depends on |
|---|---|---|---|
| [read-only-queries](./read-only-queries.md) | The graph changes only on `index`; queries never write the store | X1 | none |
| [output-streams](./output-streams.md) | Results on standard output, everything else on standard error, and a clean `--json` | X2 | none |
| [exit-codes](./exit-codes.md) | Exit codes `0`, `1` and `2`, and the errors that lead to each | X3 | none |
| [file-selection-and-failures](./file-selection-and-failures.md) | What `index` skips, and how a file that fails to parse is recorded | X4, X10 | none |
| [one-index-at-a-time](./one-index-at-a-time.md) | One index per workspace, one write transaction, queries see the old graph meanwhile | X5 | none |
| [graph-file-ignored](./graph-file-ignored.md) | `init` keeps the graph file out of git | X6 | none |
| [no-network-supported-platforms](./no-network-supported-platforms.md) | No network or telemetry in Release 1; macOS and Linux only | X7, X8 | none |

X9 is deferred: see [Out of scope](#out-of-scope-deferred).

## Shared decisions

The GR rules below are standards every module inherits, not features. A feature repeats none of them.

### Rust code (GR)

| Id | Rule | Enforced |
|---|---|---|
| GR1 | The crate uses edition `2024` and `rust-version = "1.100.0"`. The toolchain is `channel = "stable"`, `profile = "minimal"`, with components `rustfmt`, `clippy` and `cargo` | CI |
| GR2 | There is one binary crate. The package is `semantic-workbench`, the binary is `workbench`, and its entry point is `src/main.rs`. There is no `src/lib.rs`, so tests in `tests/` can only run the binary | Review |
| GR3 | Unit tests sit beside the code they test, in a `#[cfg(test)] mod tests` in the same file | Review |
| GR4 | `clippy::unwrap_used`, `clippy::expect_used` and `clippy::panic` are `deny` outside tests. `.clippy.toml` sets `allow-unwrap-in-tests`, `allow-expect-in-tests` and `allow-panic-in-tests` to `true`, so `unwrap`, `expect` and `panic!` are allowed in `#[test]` functions and `#[cfg(test)]` modules. CI denies `expect` outside tests with `clippy::expect_used`. `unsafe_code` is `deny` everywhere, tests included | CI |
| GR5 | A test may return `()` or `Result<(), Box<dyn std::error::Error>>` | Review |
| GR6 | `clippy::todo` is `warn`, and CI turns every warning into an error. No `todo!()` is ever merged, not even as a placeholder | CI |
| GR7 | `missing_docs` and `clippy::missing_docs_in_private_items` are `warn`. Every item outside `#[cfg(test)]` has a doc comment | CI |
| GR8 | `missing_debug_implementations` is `warn`. Every public type derives or implements `Debug` | CI |
| GR9 | `clippy::redundant_clone`, `clippy::large_enum_variant` and `clippy::missing_safety_doc` are `deny`. A variant that trips `large_enum_variant` holds its data in a `Box` | CI |
| GR10 | These clippy lints are `warn`, so they fail CI: the `perf` group (`priority = 1`), `trivially_copy_pass_by_ref`, `large_types_passed_by_value`, `clone_on_ref_ptr`, `implicit_clone`, `inefficient_to_string`, `str_to_string`, `needless_collect`, `large_futures` | CI |
| GR11 | CI sets `RUSTFLAGS=-D warnings`, `CARGO_INCREMENTAL=0` and `CARGO_TERM_COLOR=always`. `make` sets the same values unless the environment already does. Clippy runs with `-- -D warnings` | CI |
| GR12 | Code is formatted by `rustfmt`: `cargo fmt --all --check` passes | CI |
| GR13 | A module depends only on the modules its row allows in [Project structure](#project-structure). `src/domain` depends on nothing | Review |
| GR14 | Every crate passes `cargo deny check` against `deny.toml`. Licences allowed: `MIT`, `Unicode-3.0`, `Apache-2.0`, with `confidence-threshold = 0.9` and `unused-allowed-license = "warn"`. The crate's own licence is not checked: `[licenses.private] ignore = true`. Advisories: `yanked = "deny"`, `unmaintained = "all"`, `unsound = "all"`. Bans: `wildcards = "deny"`, `multiple-versions = "warn"`. Sources: only `https://github.com/rust-lang/crates.io-index`; `unknown-registry` and `unknown-git` are `deny`. Targets checked: `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu`, `aarch64-apple-darwin`, `x86_64-apple-darwin`. The crate's own licence is `license = "MIT"` | CI |
| GR15 | Paths in the graph use `/`. The `graph-model` spec holds the full rule of `RelPath` | Build |
| GR23 | Paths in the configuration use `/` | Review |

### Working rules (GR)

| Id | Rule | Enforced |
|---|---|---|
| GR16 | Before every commit, the three checks under [Commands](#commands) pass. A commit that changes `Cargo.toml` or `Cargo.lock` also passes `cargo deny check` | Review |
| GR20 | Crates are added to `Cargo.toml` when first needed, with `cargo deny check` passing | Review |
| GR21 | Commit messages follow Conventional Commits (`type(scope): summary` or `type: summary`, such as `feat(domain): add DomainError and RuleId`). The type is one of `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`, `ci`, `chore`, `style`, `revert`. A change to the examples uses `docs(examples):` | Review |
| GR22 | A changed name is changed everywhere | Review |
| GR24 | A pull request is merged only when every CI job is green, on its own | CI |
| GR25 | `#![allow(dead_code)]` stays in `src/main.rs` until the command line is wired; wiring removes it. No other `allow(dead_code)` is added | Review |

GR17, GR18 and GR19 are not used.

### Tech stack

This module adds no crate. It sets the policy for every crate.

In `Cargo.toml` now:

| Crate | Reason |
|---|---|
| `thiserror` (`2.0.21`) | Error types |

Proposed, each added when first needed (GR20). Crates with a version in this table take that version:

| Crate | Used for |
|---|---|
| `blake3` (`1.8.x`) | Node ids and content hashes. Added by the first change that computes ids. Its licence needs `Apache-2.0`, which GR14 already allows |
| `serde` with `derive`, `serde_json` | The configuration model, the result of every query, `--json` and the UTCP manual |
| `serde-saphyr` (`2.2`), MIT OR Apache-2.0 | Reading `.workbench/config.yml` into the raw model: `deny_unknown_fields`, an error on a duplicate key, and the line and column of a syntax error |
| `saphyr` (`0.4`), MIT OR Apache-2.0 | Reading compose files as `MarkedYaml`, which gives the span of every node. It does not expand `<<:` merge keys, so [compose-files](../workspace-indexing/compose-files.md) expands them. `serde_yaml` and `serde_yaml_ng` are not used, and `serde_yml` is never used (RUSTSEC-2025-0068) |
| `toml` | Reading `pyproject.toml` |
| `ignore` and `globset` | Walking a project by its own `.gitignore` files ([X4](./file-selection-and-failures.md)), and `exclude` patterns |
| `tree-sitter` (`0.27`, MSRV 1.90), MIT | Parsing Python |
| `tree-sitter-python` (`=0.25.0`, exact), MIT | The Python grammar, ABI 15. Pinned exactly because node ids depend on spans. Bumping it is Ask-first and must keep every Acme id |
| `assert_cmd` and `tempfile`, as dev-dependencies | Tests that run the binary |
| `rusqlite` (`0.43`, feature `bundled`, MSRV 1.89), MIT | The SQLite store. `bundled` builds SQLite with FTS5. It is synchronous, so the store port, the other ports and every use case are plain `fn`, and there is no async runtime (`sqlx` and `tokio` are not used). Reason: a single-process command-line tool runs one transaction at a time, so async would add a runtime and the `Send` problem and give nothing. A later Memgraph adapter can run its own runtime inside a synchronous method |
| `clap` with `derive` | The command line |

A crate not in `Cargo.toml` is an Ask-first boundary. When approved, it takes the version in this table, or its latest release at the time of building when the table gives none, and it must pass `cargo deny check` (GR14).

Tools, not crates: `cargo-deny` (`cargo install cargo-deny --locked`) and `cargo-tarpaulin` (`cargo install cargo-tarpaulin --locked`).

### Commands

The checks, run before every commit and by CI:

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
```

A commit that changes `Cargo.toml` or `Cargo.lock` also runs `cargo deny check`. CI also runs `cargo deny check` and `cargo tarpaulin --config tarpaulin.ci.toml --locked`. `make ci` runs all five locally, with the same flags.

```bash
make ci          # fmt, clippy, test, deny and coverage, with the CI flags
make fmt-fix     # cargo fmt --all
make coverage    # cargo tarpaulin --config tarpaulin.ci.toml --locked, report in target/coverage/
```

### Project structure

The scaffold is hexagonal. A module may depend only on the ones in its last column (GR13).

| Path | Holds | Depends on |
|---|---|---|
| `src/domain` | The types and rules of the graph model | nothing |
| `src/config` | Finding, reading and checking `.workbench/config.yml`, and what `init` writes | `domain` |
| `src/ports/outbound` | The traits the core needs from the outside: store, files, parsers, git | `domain` |
| `src/use_cases` | Indexing and every query | `domain`, `config`, `ports` |
| `src/adapters/driven/store/sqlite` | The SQLite store | `domain`, `ports` |
| `src/adapters/driven/store/memgraph` | A stub for a Memgraph store, behind the `memgraph` feature. Later: not built in Release 1 | `domain`, `ports` |
| `src/adapters/driven/fs` | Reading files, walking folders, reading `.git` | `domain`, `ports` |
| `src/adapters/driven/parse` | Reading source code, manifests and compose files | `domain`, `ports` |
| `src/adapters/driving/cli` | The command line | `use_cases`, `config` |
| `src/adapters/driving/utcp` | The UTCP manual | `use_cases`, `config` |
| `src/main.rs` | Wiring: builds the adapters and hands them to the use cases | everything |
| `tests/` | Tests that run the binary | the binary only |
| `tests/fixtures/acme/` | The Acme Shop workspace as files | |

### Code style

A value type has one private field and one way in: `parse` for a value read from text, returning `Result<Self, DomainError>`. Every item outside `#[cfg(test)]` has a doc comment. A test may return `()` and use `unwrap` or `expect`, or return a `Result` and use `?`.

```rust
//! The name of a node.

use std::fmt;

use crate::domain::error::{DomainError, ValueKind};

/// The short name of a node, such as `Invoice`. It is never empty.
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct Name(String);

impl Name {
    /// Reads a name from text, refusing empty text.
    pub fn parse(input: &str) -> Result<Self, DomainError> {
        if input.is_empty() {
            return Err(DomainError::Malformed {
                value: ValueKind::Name,
                input: input.to_owned(),
                reason: "a name is not empty",
            });
        }
        Ok(Self(input.to_owned()))
    }

    /// The name as text.
    pub fn as_str(&self) -> &str {
        &self.0
    }
}

impl fmt::Display for Name {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(&self.0)
    }
}

#[cfg(test)]
mod tests {
    use super::Name;
    use crate::domain::error::DomainError;

    #[test]
    fn empty_name_is_refused() {
        assert!(matches!(Name::parse(""), Err(DomainError::Malformed { .. })));
    }

    #[test]
    fn name_keeps_its_text() -> Result<(), Box<dyn std::error::Error>> {
        let name = Name::parse("Invoice")?;
        assert_eq!(name.as_str(), "Invoice");
        Ok(())
    }
}
```

The snippet shows the style only. The rules of `Name` belong to the `graph-model` spec.

### Testing strategy

- **Unit tests** sit beside the code in `#[cfg(test)]` modules (GR3). There is no `src/lib.rs`, so only they can reach private code.
- **Binary tests** sit in `tests/` and run `workbench` as a process with `assert_cmd`, on a copy of `tests/fixtures/acme/` in a temporary folder made with `tempfile`. Every X rule enforced by Command is proven here.
- **Store tests** are generic over `S: GraphStore` and run on `MemoryStore` and on SQLite alike. X5 and the format check are proven here, and X5 again in the binary tests.
- **Fixtures.** Two forms of the Acme Shop workspace: `fixtures::acme()`, a `Graph` value compiled only for tests and used to test queries through `MemoryStore`, and `tests/fixtures/acme/`, the workspace as files: the configuration, the three compose files, the `pyproject.toml` files and the Python source, laid out as in [example-workspace.md](../../example-workspace.md#the-application), the Dockerfiles included, taken from `examples/acme-shop` and `docs/example-workspace.md`. Indexing the files gives the value, and a test checks it.
  - **The helper.** `fixtures::acme_checkout() -> tempfile::TempDir` copies `tests/fixtures/acme/` to a temporary folder. In each project folder for which the reference data (`examples/acme-shop/out/workspace.json`) shows a checkout, it runs `git init -b main`, `git add -A` and `git commit`, with author and committer `Acme Test <test@acme.invalid>` and the environment variables `GIT_AUTHOR_DATE` and `GIT_COMMITTER_DATE` both `2026-01-01T00:00:00Z`, so commit ids are stable.
  - **Expected checkout values.** Each project's branch is `main`. The commit id is computed by the helper and asserted equal to `examples/acme-shop/out/workspace.json`. If the reference holds different ids, the test compares the branch only, and the commit ids are whatever the helper produces.
  - **`git` is a dev-time tool** that the tests run. It is not a crate. Tests of `workspace-indexing` that need checkouts, compose files or Dockerfiles on disk use this helper.
- **GR rules** enforced by CI are proven by the CI jobs `rust-fmt`, `rust-clippy`, `rust-test`, `rust-deny` and `rust-coverage`, not by tests.

Each test names its level: **unit** (beside the code, `#[cfg(test)]`), **store** (generic over `S: GraphStore`, run on `MemoryStore` and SQLite), **binary** (in `tests/`, runs `workbench`).

### Boundaries

- **Always:** run the three checks before every commit, and `cargo deny check` when `Cargo.toml` or `Cargo.lock` changes; review each new crate for network I/O; give every item outside `#[cfg(test)]` a doc comment and every public type `Debug`; send results to standard output and everything else to standard error; exit `0`, `1` or `2` only; open the store read-only outside `index`; keep unit tests beside the code; write commit messages in Conventional Commits form.
- **Ask first:** a new crate in `Cargo.toml`; a licence added to `deny.toml`; a new rule id; a change to a stored format or to how ids are encoded; a new version of `tree-sitter-python`; a change to CI, in `.github/workflows/ci.yml`.
- **Never:** `unwrap`, `expect` or `panic!` outside tests (CI denies them with `clippy::unwrap_used`, `clippy::expect_used` and `clippy::panic`); `unsafe` or `todo!()` anywhere; a `src/lib.rs`; a network call or telemetry in Release 1; a query or UTCP tool that writes to the store; a merge with a red CI job; an AI attribution trailer in a commit message.

### Success criteria

| Test | Level | Asserts |
|---|---|---|
| CI jobs `rust-clippy` and `rust-test` | CI | Build and pass on the `stable` toolchain with edition `2024` (GR1) |
| CI job `rust-clippy` | CI | Passes with `-D warnings` over `--all-targets` (GR4, GR6 to GR10) |
| Every `rust-*` CI job | CI | Runs with `RUSTFLAGS: -D warnings`, `CARGO_INCREMENTAL: 0` and `CARGO_TERM_COLOR: always` from the workflow's `env` (GR11) |
| CI job `rust-fmt` | CI | `cargo fmt --all --check` passes (GR12) |
| CI job `rust-deny` | CI | `cargo deny check` passes (GR14) |
| All five CI jobs | CI | Green before a pull request is merged (GR24) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| X9: keep the graph current automatically, on use or with a file watcher | Later | Release 1 is manual only (ADR 0003). It would be added next to manual indexing, not in place of it |
| A Memgraph store | Later | `src/adapters/driven/store/memgraph` and the `memgraph` feature stay as a stub |
| A coverage threshold | Later | `fail-under` in `tarpaulin.ci.toml` is commented out until real code and tests exist |

## Open questions

None.
