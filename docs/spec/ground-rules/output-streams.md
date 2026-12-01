# Feature: Output streams

Status: approved
Module: [`ground-rules`](./README.md)
Capabilities: `X2`
Depends on: none

## Objective

Every command keeps its results on standard output and everything else on standard error. A UTCP client captures a command's result with `2>&1`, so with `--json` a successful command must leave standard error empty or the JSON breaks. When it is done, standard output holds only results, and a successful `--json` run writes one clean JSON document and nothing to standard error unless `-v` is given.

## Interface

**Streams**, for every command:

| Stream | Holds |
|---|---|
| Standard output | Results, and nothing else. `workbench manual` writes only the manual |
| Standard error | Messages, warnings and progress. Empty when a command given `--json` succeeds, unless `-v` is given |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| X2 | Results go to standard output. Messages, warnings and progress go to standard error. `workbench manual` writes only the manual to standard output. With `--json`, a command that succeeds writes nothing to standard error, unless `-v` is given: with `-v` it may write messages to standard error, and standard output stays one clean JSON document | Command |

## Behaviour

**`--json`.** `workbench impact ... --json` prints one JSON document on standard output. When it succeeds, standard error is empty, because a UTCP client captures the result with `2>&1` and any notice would break the JSON (X2). With `-v`, it may write messages to standard error; standard output stays the same JSON.

**`index`.** `workbench index` writes its summary to standard error and nothing to standard output (X2).

**A closed pipe.** `workbench files | head -1` ends quietly with exit code `0`, with no panic text on standard error.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Standard output closed by the reader | Not an error | `0` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `results_go_to_stdout_and_messages_to_stderr` | Binary | `index` writes its summary to standard error, and nothing to standard output (X2) |
| `json_success_writes_nothing_to_standard_error` | Binary | Each query command with `--json`, on an indexed fixture, without `-v`: standard error is empty, also when `index --json` meets a file that fails to parse (X2, [X10](./file-selection-and-failures.md)) |
| `manual_prints_one_json_document` | Binary | `workbench manual`: standard output parses as JSON, and standard error is empty (X2) |
| `closed_pipe_exits_quietly` | Binary | `files` piped into a reader that closes at once: exit code `0`, and no panic text |

## Out of scope (deferred)

None.

## Open questions

None.
