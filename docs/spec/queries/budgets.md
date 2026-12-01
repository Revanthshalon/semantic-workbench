# Feature: Budgets and defaults

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q1`, `Q2`, `Q3`, `Q4`, `Q5`, `Q10`
Depends on: [query-results](./query-results.md)

## Objective

Every answer has a size budget, so a question about a node with thousands of callers, or an `explore` across a large workspace, cannot flood the caller. This feature fixes every option's default and range, and how a value outside its range is handled: it is brought into range, not refused. These are the command defaults; the UTCP manual owns its tools' defaults and may pass other values. When it is done, `clamp` exists and every query reads its limits from the table below.

## Interface

```rust
pub fn clamp(value: Option<u32>, default: u32, min: u32, max: u32) -> u32;
```

| Query | Option | Default | Range |
|---|---|---|---|
| `search` | `limit` | 10 | 1 to 100 |
| `callers`, `callees` | `limit` | 20 | 1 to 100 |
| `callers`, `callees` | `depth` | 1 | 1 to 10 |
| `neighbors` | `depth` | 1 | 1 to 10 |
| `impact` | `depth`, the code part only | 2 | 1 to 10 |
| `file` (`node --file`) | `offset`, a 1-based line number | 1 | 1 and up |
| `file` (`node --file`) | `limit`, in lines | 2,000 | 1 to 2,000 |
| `explore` | `max_files` | 8 | 1 to 20 |
| `explore` | characters of source in all | 24,000 | fixed |
| `explore` | characters of source per file | 6,500 | fixed |
| any walk | nodes visited | 2,000 | fixed |

The `explore` budgets are those of the reference tool for a large project.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY10 | A value outside its range is brought to the nearest end of the range, not refused. A value left out takes its default | Command |
| QY11 | Each option has the default and range of the table above. A fixed budget cannot be changed by the caller | Command |
| QY56 | `offset` of `file` is a 1-based line number: line `1` is the first line of the file. It defaults to `1` and its minimum is `1`; `0` is brought to `1` (QY10). It has no maximum: an `offset` past the last line gives no lines | Command |

## Behaviour

`clamp(Some(500), 10, 1, 100)` is `100`. `clamp(None, 10, 1, 100)` is `10`. `clamp(Some(0), 10, 1, 100)` is `1` (QY10). So `impact --depth 0` walks the code part to depth 1, and `search --limit 500` returns at most 100 matches.

When a budget cuts an answer short, the answer's `truncated` says so ([QY2](./query-results.md#rules)). The walk's node budget is applied by [walk](./walk.md); the `explore` budgets by [explore](./explore.md).

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `clamp_brings_a_value_into_range` | Unit | `clamp(Some(500), 10, 1, 100) == 100`; `clamp(None, 10, 1, 100) == 10`; `clamp(Some(0), 10, 1, 100) == 1` (QY10) |
| `impact_depth_zero_is_one` | Unit | `impact` on `Invoice` with `depth = Some(0)` gives the same answer as with `depth = Some(1)` (QY10, QY11) |
| `file_offset_defaults_to_one` | Unit | `file` with `offset = None` returns from line 1, and `offset = Some(0)` gives the same answer (QY56, QY10) |
| `file_limit_defaults_to_two_thousand_lines` | Unit | `file` with `limit = None` on a file of 2,500 lines returns 2,000 lines and a `truncated` note (QY11) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The UTCP tools' defaults | `utcp-manual` | The manual passes every argument explicitly |

## Open questions

| Question | Blocks |
|---|---|
| The default `direction` of `neighbors`. The usage guide gives none; the UTCP manual drafts `both` | The command default of `neighbors --direction` |
| Whether `search` inside `explore` uses the `search` limit for each word, or another | [explore](./explore.md) step 1 |
