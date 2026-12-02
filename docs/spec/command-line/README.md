# Module: Command line: R1

Status: draft
Module id: `command-line`
Capabilities: `U1` to `U8`, `U11`, and `M1` (the `manual` command, moved from `utcp-manual`); `U9` and `U10` are deferred to Later
Depends on: `queries`, `configuration`, `skills`, `utcp-manual`, `workspace-indexing`, `code-indexing`, `storage` (the `index` run is wired here)
Consolidates: [usage-guide.md](../../usage-guide.md) (commands, flags, sample output, exit codes, troubleshooting), [capability map §U](../../capability-map.md#u-command-line), the install section of the usage guide, [ADR 0009](../../adrs/0009-flat-commands-one-mcp-tool-each.md) (flat commands, `query` is the name search), and the parts of [modes.md](../../modes.md) that name `init --enable-shared-skills`, `skills link` and `manual --mode`; the CLI part of the old `utcp-manual/manual-command` page

## Objective

This module is the `workbench` binary as a person or an AI tool meets it. It turns a command line into a typed command, finds the workspace, opens the store the way the command needs, calls one use case, and prints the result as text for people or as JSON for programs. It decides nothing about the graph: every rule about what an answer holds belongs to `queries`, `configuration`, `skills` or the indexing modules. It also makes the binary installable with Cargo and Homebrew on macOS and Linux. When it is done, the quick start of the usage guide runs as written on the Acme Shop workspace, every command has a test that runs the binary, and `cargo install --path . --locked` and `brew install` each give a working `workbench`.

## Features

| Feature | Covers | Rules | Depends on |
|---|---|---|---|
| [command-tree](./command-tree.md) | `Cli`, `Command`, `Outcome`; the synopsis of every command, every flag with its type and default, the global flags, `*` as no filter, `--help` and `--version` | CL1 to CL9 | none |
| [read-output](./read-output.md) | Text of `explore`, `node`, `node --file`, `query`, `callers`, `callees`, `impact`, `impact --tests`, `neighbors`, `files`, `deps`, the freshness footer, and no colour off a terminal | CL10 to CL19, CL44 | none |
| [manage-output](./manage-output.md) | Text of `init`, `skills link`, `check`, `index` and `status` | CL20 to CL27 | none |
| [json-output](./json-output.md) | What `--json` prints: one pretty JSON document of the use case's `Answer` | CL28 to CL31 | command-tree |
| [wiring](./wiring.md) | `run`, `Env`, `Output`, `main`: finding the workspace, loading the configuration, opening the store, calling the use case, mapping each error to an exit code, a closed pipe; the full `index` run (`run_index`, the one `IndexOptions`, the merged `IndexSummary`); the tests that run the binary on the Acme Shop workspace | CL32 to CL39, CL45 to CL47, CL49 to CL53 | command-tree, read-output, manage-output, json-output |
| [manual-subcommand](./manual-subcommand.md) | `workbench manual`: order of checks, no store opened, the output of a tool call, and that every tool of the manual parses as a `Cli` command | UM21, UM23 to UM26 | command-tree, wiring |
| [installation](./installation.md) | `cargo install`, the release workflow for four targets, the Homebrew formula | CL40 to CL43 | command-tree |

`read-output` and `manage-output` depend on no feature of this module: each renderer is a pure function over result types owned by other modules, tested by building a result by hand. Their dependencies on other modules are listed in each feature.

## Shared decisions

**The ground rules apply.** [Output streams (X2)](../ground-rules/output-streams.md), [exit codes (X3)](../ground-rules/exit-codes.md), [read-only queries (X1)](../ground-rules/read-only-queries.md), [one index at a time (X5)](../ground-rules/one-index-at-a-time.md) and [supported platforms (X8)](../ground-rules/no-network-supported-platforms.md) are owned by `ground-rules`. This module keeps them and re-owns none of them. Where a test named in a ground-rules feature runs through this module's binary, this module names it and links it; it does not rename or copy it.

**Three thin layers.** The command tree turns arguments into a `Command` and nothing else. A renderer turns a result into a `String`, as a pure function. `run` builds nothing but the adapters, calls one use case and maps its outcome. A rule about the graph found in this module is in the wrong place.

**Where the code goes** ([GR13](../ground-rules/README.md#project-structure)):

| Path | Holds |
|---|---|
| `src/adapters/driving/cli/mod.rs` | `Cli`, `Command`, the global flags |
| `src/adapters/driving/cli/exit.rs` | `Outcome` and its exit code |
| `src/adapters/driving/cli/render/read.rs` | Text of the read commands |
| `src/adapters/driving/cli/render/manage.rs` | Text of `init`, `skills link`, `check`, `index`, `status` |
| `src/adapters/driving/cli/run.rs` | `run`, `Env`, `Output` |
| `src/main.rs` | The adapters, writing the two streams, the exit code |
| `tests/cli.rs` | Tests that run the binary |
| `.github/workflows/release.yml` | The release workflow |

**Crates.** `clap` with `derive`, `serde_json`; `assert_cmd` and `tempfile` as dev-dependencies. Each is added when first needed, with `cargo deny check` passing ([GR20](../ground-rules/README.md#working-rules-gr), [GR14](../ground-rules/README.md#rust-code-gr)).

**The command is `workbench query`.** The use case and the UTCP tool for it are named `search` ([ADR 0009](../../adrs/0009-flat-commands-one-mcp-tool-each.md)). This module uses `query` for the command and `search` for what it calls.

**Defaults belong to `queries`.** Every numeric option is passed to its use case as `Option<u32>`; the default, the range and the clamping are set in [queries/budgets](../queries/budgets.md). This module repeats the values in help text only.

**`manual` is owned here, built there.** `Command::Manual` is a variant of the tree, and [manual-subcommand](./manual-subcommand.md) owns the command. `utcp-manual` is a library and does not depend on this module: it builds the manual document and the tool list ([utcp-manual/manual-document](../utcp-manual/manual-document.md), [utcp-manual/graph-tools](../utcp-manual/graph-tools.md)), and what `--mode` accepts belongs to [utcp-manual/modes](../utcp-manual/modes.md).

**Test levels.** **Unit** tests sit beside the code: `Cli::try_parse_from` for the tree, hand-built results for the renderers. **Binary** tests sit in `tests/cli.rs` and run `workbench` with `assert_cmd` on a copy of `tests/fixtures/acme/` in a `tempfile` folder. **CI** names a workflow job.

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| U9: summaries and suggested links, each with its own command | Later | Needs an LLM; not designed |
| U10: shell completions | Later | Not designed |
| `workbench ops` subcommands of the `operational-support` mode | Release 3 | The mode ships in Release 3 ([modes.md](../../modes.md#the-operational-tools)) |
| Windows builds | not planned | [X8](../ground-rules/no-network-supported-platforms.md) |

## Open questions

| Question | Blocks |
|---|---|
| Where does the Homebrew formula live: a tap in this repository, or Homebrew's own collection? The formula name may differ from `workbench` ([#16](https://github.com/Revanthshalon/semantic-workbench/issues/16)) | [installation](./installation.md) |
