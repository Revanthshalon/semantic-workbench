# Feature: Output streams

Status: approved
Module: [`ground-rules`](./README.md)
Capabilities: `X2`
Depends on: none

## Objective

Every command keeps its results on standard output and everything else on standard error. A UTCP client captures a command's result with `2>&1`, so with `--json` a successful query command must leave standard error empty or the JSON breaks. `index` is not a UTCP tool, so it is the one command whose `--json` run keeps its messages on standard error. When it is done, standard output holds only results, a successful `--json` query writes one clean JSON document and nothing to standard error unless `-v` is given, and `index --json` writes its summary as one JSON object on standard output.

## Interface

**Streams**, for every command:

| Stream | Holds |
|---|---|
| Standard output | Results, and nothing else. `workbench manual` writes only the manual |
| Standard error | Messages, warnings and progress. Empty when a query command given `--json` succeeds, unless `-v` is given. `index --json` is the exception: its progress lines and messages stay here |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| X2 | Results go to standard output. Messages, warnings and progress go to standard error. `workbench manual` writes only the manual to standard output. With `--json`, a query command that succeeds writes nothing to standard error, unless `-v` is given: with `-v` it may write messages to standard error, and standard output stays one clean JSON document. `index --json` writes its summary as one JSON object on standard output ([CL48](../command-line/json-output.md)), and keeps its progress lines and messages on standard error as without `--json`. On a configuration failure it writes the problems to standard error, nothing to standard output, and exits `1` | Command |

## Behaviour

**`--json`.** `workbench impact ... --json` prints one JSON document on standard output. When it succeeds, standard error is empty, because a UTCP client captures the result with `2>&1` and any notice would break the JSON (X2). With `-v`, it may write messages to standard error; standard output stays the same JSON.

**`index`.** `workbench index` writes its summary to standard error and nothing to standard output (X2). `workbench index --json` writes the summary as one JSON object on standard output and keeps the progress lines and messages on standard error. When the configuration has problems, it writes them to standard error, writes nothing to standard output and exits `1`.

**A closed pipe.** `workbench files | head -1` ends quietly with exit code `0`, with no panic text on standard error.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Standard output closed by the reader | Not an error | `0` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `results_go_to_stdout_and_messages_to_stderr` | Binary | `index` writes its summary to standard error, and nothing to standard output (X2) |
| `json_success_writes_nothing_to_standard_error` | Binary | Each query command with `--json`, on an indexed fixture, without `-v`: standard error is empty (X2) |
| [`index_json_prints_summary_on_stdout`](../command-line/json-output.md) | Binary | `index --json` on the Acme Shop fixture: exit `0`, standard output parses as one JSON object, and standard error holds the progress lines (X2) |
| [`index_json_config_failure_writes_nothing_to_stdout`](../command-line/json-output.md) | Binary | `index --json` on a fixture with a broken configuration: exit `1`, standard output is empty, and standard error names the problems (X2) |
| `manual_prints_one_json_document` | Binary | `workbench manual`: standard output parses as JSON, and standard error is empty (X2) |
| `closed_pipe_exits_quietly` | Binary | `files` piped into a reader that closes at once: exit code `0`, and no panic text |

## Out of scope (deferred)

None.

## Open questions

None.
