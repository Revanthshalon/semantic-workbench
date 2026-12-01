# Feature: Manual command

Status: draft
Module: [`utcp-manual`](./README.md)
Capabilities: `M1`, `M3`
Depends on: [manual-document](./manual-document.md), [graph-tools](./graph-tools.md), [modes](./modes.md), [command-line/wiring](../command-line/wiring.md)

## Objective

`workbench manual` prints the manual of one mode for one workspace to standard output. It checks the mode first, then finds the workspace, makes its path absolute and prints the manual built from the mode's tools. It never opens the store, so a workspace that was never indexed still gets a manual, and its tools say to run `workbench index` when they are called. The tools it lists answer as their commands do, and a session of tool calls leaves the graph as it was. When it is done, a UTCP client can load the output of `workbench manual` and run each of its twelve tools on the indexed Acme Shop workspace.

## Interface

**Command.**

```
workbench manual [--mode <name>] [--workspace <dir>] [-v]
```

| Flag | Meaning |
|---|---|
| `--mode <name>` | `developer-support` (the default), `operational-support` or `testing-support` ([modes](./modes.md)) |
| `--workspace <dir>` | The workspace, found as every command finds it ([configuration/workspace-location](../configuration/workspace-location.md)). It may be relative; the manual holds it absolute |
| `-v` | More detail in messages on standard error |

The command's place in the command tree, and its `Outcome`, belong to [command-line](../command-line/command-tree.md).

**Output.** Standard output holds the manual of [manual-document](./manual-document.md) and nothing else ([X2](../ground-rules/output-streams.md)). Standard error is empty when the command succeeds.

**Loading it.** A client either runs the command through its own `cli` call template:

```json
{
  "name": "workbench",
  "call_template_type": "cli",
  "commands": [
    {
      "command": "workbench manual --mode developer-support --workspace \"/home/you/acme/workspace\"",
      "append_to_final_output": true
    }
  ]
}
```

or reads a file written with `workbench manual --workspace ~/acme/workspace > ~/acme/workbench.utcp.json` through a `text` call template with a `file_path`. Either way the manual does not change until it is printed again, for example after upgrading `workbench`.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| UM23 | `manual` checks in this order: the mode name ([UM7](./modes.md)), then whether the mode is available ([UM9](./modes.md)), then the workspace. A refused mode is reported even when no workspace can be found | Command |
| UM24 | `manual` makes the workspace path absolute, then prints `print_manual(tool_specs(mode), workspace)` to standard output. A relative `--workspace` gives an absolute path in every command | Command |
| UM25 | `manual` never opens the store. It succeeds on a workspace that was never indexed, and on a store it could not read | Command |
| UM26 | A tool's command, run, prints the same JSON as the query command it names with `--json`: the manual adds no second implementation. A failure inside `manual` (`ManualError`) exits `1` with its message on standard error and nothing on standard output | Command |

## Behaviour

**The normal case.** In `/home/you/acme/workspace`, `workbench manual` prints the twelve-tool `developer-support` manual, every command ending `--json --workspace "/home/you/acme/workspace"`, and exits `0` with standard error empty.

**A relative workspace.** From `/home/you/acme`, `workbench manual --workspace workspace` writes `/home/you/acme/workspace` into every command (UM24).

**Never indexed.** On a fresh `init` with no `graph.db`, `workbench manual` exits `0` (UM25). Called through the manual, `status` then reports "Not indexed yet" with exit `0`, and `impact` exits `1` with `StoreError::NotIndexed`, whose message names `workbench index` ([queries/status](../queries/status.md), [X3](../ground-rules/exit-codes.md)).

**A reserved mode outside a workspace.** `workbench manual --mode testing-support` in a folder with no workspace exits `1` saying the mode is not available yet, not that no workspace was found (UM23).

**No workspace.** `workbench manual` in a folder with no workspace and no `WORKBENCH_WORKSPACE` exits `1`, naming `--workspace` and `WORKBENCH_WORKSPACE` ([configuration/workspace-location](../configuration/workspace-location.md)).

**A workspace path that can end its quotes.** A workspace at `/home/you/a$b` exits `1`, with `ManualError::UnsafeWorkspace` reported on standard error and nothing on standard output (UM26, [UM15](./argument-safety.md)).

**Tool calls.** The `impact` tool called with `shared-api:shared_api.models.Invoice` and depth `2` runs `workbench impact "shared-api:shared_api.models.Invoice" --depth "2" --json --workspace "/home/you/acme/workspace"` and returns exactly what that command prints (UM26). Its answer carries `result` and `freshness` ([queries/query-results](../queries/query-results.md), [queries/freshness](../queries/freshness.md)). Every query command opens the store read-only, so a session of calls leaves `graph.db` unchanged ([X1](../ground-rules/read-only-queries.md)).

**A closed pipe.** `workbench manual | head -1` exits `0` quietly ([X2](../ground-rules/output-streams.md)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A name that is not a mode | `UnknownMode` ([modes](./modes.md)) | `2` |
| `operational-support` or `testing-support` | A message that the mode is not available yet ([modes](./modes.md)) | `1` |
| No workspace found | `LocateError` ([configuration/workspace-location](../configuration/workspace-location.md)) | `1` |
| The workspace path holds `"`, `$`, a backtick, `\`, a newline or a NUL | `ManualError::UnsafeWorkspace` | `1` |
| A tool fails a safety check | `ManualError::UnsafeTool` | `1` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `manual_lists_twelve_tools` | Binary | `workbench manual` on the fixture: the `tools` names are the twelve of [UM10](./modes.md), in order (UM24) |
| `relative_workspace_flag_is_made_absolute` | Binary | Run from the fixture's parent with `--workspace` and the folder's relative name, every command holds the absolute path (UM24) |
| `reserved_mode_is_refused_before_the_workspace_is_found` | Binary | `manual --mode testing-support` in an empty temporary folder exits `1`, standard error holds "not available yet" and not `--workspace` (UM23) |
| `manual_works_before_the_first_index` | Binary | On a fixture copy never indexed: `manual` exits `0`; the `status` template exits `0` and reports not indexed; the `impact` template exits `1` and its output holds `workbench index` (UM25) |
| `manual_does_not_open_the_store` | Binary | With `graph.db` replaced by bytes that are not SQLite, `manual` exits `0` and prints the manual (UM25) |
| `every_listed_command_runs_on_the_indexed_fixture` | Binary | On the indexed fixture, each of the twelve commands, filled with sample values, run by `sh`: exit `0`, and standard output parses as JSON with `result` and `freshness` (UM26) |
| `impact_through_the_manual_equals_impact_json` | Binary | The output of the filled `impact` template equals that of `workbench impact shared-api:shared_api.models.Invoice --depth 2 --json`, but for the time in `freshness` (UM26) |
| `explore_returns_source_flow_and_blast_radius` | Binary | The filled `explore` template for a question about `Invoice` returns the source, the call flow and the blast radius ([queries/explore](../queries/explore.md)) (UM26) |
| [`queries_cannot_write`](../ground-rules/read-only-queries.md) | Binary | Owned by `ground-rules`; runs the twelve templates and covers M3 for this module |
| `unsafe_workspace_path_exits_1` | Binary | A fixture copy in a folder whose name holds `$`: `manual` exits `1`, standard output is empty, standard error is not (UM26) |
| [`manual_prints_one_json_document`](../ground-rules/output-streams.md) | Binary | Owned by `ground-rules`; covers the output of this command |
| [`no_workspace_exits_1_and_names_the_flag`](../configuration/workspace-location.md) | Binary | Owned by `configuration`; covers `manual` with no workspace |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Serving the manual by URL (M4) | Later | No process runs in Release 1 |

## Open questions

| Question | Blocks |
|---|---|
| Does `manual` load and check the configuration, or only locate the workspace? An invalid `config.yml` would exit `1` in the first case and still print a manual in the second | UM24 |
| The message text of `ManualError::UnsafeWorkspace` and `ManualError::UnsafeTool` on standard error | UM26 |
| Which load path the usage guide shows first: the `text` call template over a file, or the `cli` call template that runs `manual`. The `text` path is not checked against a client (TO_REFINE) | Interface (loading) |
| Confirm with a real client that standard error reaches the result of a failed call, as the UTCP pages say (TO_REFINE) | UM26 |
| Should `status` say that a manual was written by an older version of `workbench`? Not decided | Nothing in Release 1 |
| Does `manual` accept `--json`? Its output is always JSON; the command tree decides | [command-line/command-tree](../command-line/command-tree.md) |
