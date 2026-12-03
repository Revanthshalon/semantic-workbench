# Feature: One index at a time

Status: approved
Module: [`ground-rules`](./README.md)
Capabilities: `X5`
Depends on: none

## Objective

A workspace runs at most one `index` at a time, and each index is one write transaction. Queries keep answering from the last finished graph while an index runs, and an index that fails leaves the store as it was. When it is done, a second index stops at once with exit code `1`, and no reader ever sees a half-written graph.

## Interface

None. The types and functions named under Errors and Success criteria, such as `StoreError`, `begin_index` and `replace_file`, belong to the `storage` module. This feature fixes only the code, the message and the exit code.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| X5 | One `index` at a time per workspace. Queries keep working while an index runs, and see the graph as it was until the index finishes. An index that fails changes nothing. One index is one write transaction. While one index runs, a second cannot open its transaction and stops with exit code `1` and `an index is already running` | Command |

## Behaviour

**Two indexes at once.** A second `workbench index` started while one runs stops with exit code `1` and the message `an index is already running: wait for it to finish; queries still answer from the last graph`: the `StoreError` text, then the remedy the command line adds. A query run meanwhile answers from the graph as it was (X5).

**An index that fails.** An error rolls the write transaction back. The store holds the graph of the last successful index (X5).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A second index while one runs | `StoreError::IndexRunning`, `an index is already running` | `1` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `second_begin_index_is_index_running` | Store | While one writer from `begin_index` is held, a second `begin_index` gives `StoreError::IndexRunning` (X5) |
| `second_index_exits_1_while_one_runs` | Binary | With one index running, a second exits `1` with `an index is already running: wait for it to finish; queries still answer from the last graph`, and a query still answers from the old graph (X5) |
| `failed_index_changes_nothing` | Store | A writer dropped without `commit` after `replace_file` leaves every read equal to what it was before (X5) |

## Out of scope (deferred)

None.

## Open questions

None.
