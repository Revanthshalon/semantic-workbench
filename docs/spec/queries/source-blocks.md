# Feature: Source blocks

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q2`, `Q5`
Depends on: [query-results](./query-results.md)

## Objective

The graph stores where each node is, not its source (ADR 0005). `node` and `explore` read a node's source from its file through its span, exactly as written, and say whether the file has changed since the index, so a reader knows the lines may not match. A file gone from disk gives no lines and no error. When it is done, `read_source` returns the lines of a parsed node with their state, and nothing for a declared node.

## Interface

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct SourceBlock { pub file: FileRef, pub start_line: u32, pub lines: Vec<String>, pub state: SourceState }

#[derive(Debug, Clone, Copy, PartialEq, Eq, serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum SourceState { Current, ChangedSinceIndex, Missing }

pub fn read_source<S: GraphStore, F: Files>(
    store: &S, files: &F, roots: &ProjectRoots, node: &Node,
) -> Result<Option<SourceBlock>, QueryError>;
```

The file is found as `roots.get(project)` joined with the node's `Origin::Parsed` path. The file's record, read from the store, gives the hash to compare with.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY14 | Source is read from the file through the node's span, never from the store. The lines are returned as written, from the span's first line to its last | Command |
| QY15 | A block's state is `Current` when the file's content hash equals its record, `ChangedSinceIndex` when it differs, and `Missing` when the file is gone. A `Missing` block has no lines, and is not an error | Command |
| QY16 | A span that ends past the end of a changed file returns the lines that exist | Command |
| QY17 | A declared node has no source: `read_source` returns `None` | Command |

## Behaviour

**Current.** The source of a function on lines 3 to 5 is those three lines, as written, with `start_line == 3` and `state == Current` (QY14, QY15).

**Changed since the index.** The file was edited: the lines of the span are read from the file as it is now, and the block is `ChangedSinceIndex` (QY15). If the file is now shorter than the span, the lines up to its end are returned (QY16).

**Missing.** The file is gone: `state == Missing`, `lines` empty, no error (QY15). `node` still shows the node's details.

**Declared.** Project `billing-api` or Service `api` gives `None` (QY17).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The file exists and cannot be read | `QueryError::Files(error)` | `n/a` |
| The node's project has no root in `ProjectRoots` | See Open questions | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `source_is_the_lines_of_the_span` | Unit | Lines 3 to 5 of a file, as written, with `start_line == 3` (QY14) |
| `current_file_is_marked_current` | Unit | An unchanged file gives `Current` (QY15) |
| `changed_file_is_marked` | Unit | An edited file gives `ChangedSinceIndex` (QY15) |
| `missing_file_is_marked` | Unit | A deleted file gives `Missing`, no lines and no error (QY15) |
| `span_past_the_end_returns_what_exists` | Unit | A span ending past the end of a shortened file gives the lines up to the end of the file (QY16) |
| `declared_node_has_no_source` | Unit | `None` for a `Project` (QY17) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| What `read_source` does when a node's project has no entry in `ProjectRoots` | The error table |
| How line endings and bytes that are not UTF-8 are carried into `lines` | QY14's "as written" for such files |
| Whether a block is `ChangedSinceIndex` on a hash difference alone, or also when its file is counted by `check_file` | The cost of `node` and `explore` on large files |
