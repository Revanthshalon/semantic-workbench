# Feature: Freshness

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q7`, `Q5`
Depends on: [query-results](./query-results.md)

## Objective

The graph changes only on `index` ([X1](../ground-rules/read-only-queries.md#rules)), so an answer may rest on a graph older than the files. Every answer says when the graph was indexed, how many recorded files have changed since and how many files are new, so the user or the AI tool knows to run `workbench index`. The check reads almost nothing on a large workspace: a stat per file, and a hash only where the stat cannot be trusted. When it is done, `freshness` returns a `Freshness` and writes nothing.

## Interface

```rust
pub fn freshness<S: GraphStore, F: Files>(
    store: &S, files: &F, roots: &ProjectRoots,
) -> Result<Freshness, QueryError>;
```

It uses `check_file` and its `FileChange` (`Unchanged`, `Touched`, `Changed`, `Gone`) from [incremental-indexing](../code-indexing/incremental-indexing.md), which owns the racy-file rule; the store's `meta` and `files` reads ([store-port](../storage/store-port.md)); and the `Files` port's `walk` ([index-workspace-layer](../workspace-indexing/index-workspace-layer.md)). `freshness` uses no `Git`. `indexed_at` is ISO 8601 text in UTC in `StoreMeta`; `freshness` converts it to nanoseconds since 1970 UTC, the unit of `FileStat::mtime`, before passing it to `check_file`.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY12 | Each recorded file is checked by `check_file`, which uses the record's own `indexed_at`; `Changed` and `Gone` count in `changed_files`, `Unchanged` and `Touched` do not | Command |
| QY13 | Freshness writes nothing. A `Touched` file's record keeps its old size and mtime until the next index | Command |
| QY55 | Each project folder is walked with `Files::walk`, with the project's `exclude` patterns and the skip rules of `index` ([X4](../ground-rules/file-selection-and-failures.md#rules)). A file found with no record counts in `new_files`. A recorded file the walk does not find is not counted here | Command |

## Behaviour

**Nothing changed.** On Acme Shop as indexed, `freshness` gives `changed_files == 0`, `new_files == 0` and `indexed_at` from the store's `meta`. With every size and mtime equal to its record, no file is read (QY12, QY55).

**Touched, not edited.** A file with a newer mtime and the same bytes is read once, its hash equals the record, and it does not count (QY12). Its record is not updated (QY13).

**Racy.** A file with the same size and mtime as its record, whose recorded mtime is within 2 seconds of the record's own `indexed_at`, is hashed; new bytes count it as changed. The rule itself is [incremental-indexing](../code-indexing/incremental-indexing.md)'s.

**Edited or deleted.** An edited file counts as 1. A deleted file counts as 1 (QY12).

**A new file.** A file added to `billing-api` after the index has no record and is not skipped: `new_files == 1` (QY55). A file under `node_modules` or matched by an `exclude` pattern is not counted.

**Never indexed.** The store has no `indexed_at` and no records: `indexed_at == None`, `changed_files == 0`, `new_files == 0`. No project folder is walked.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The store fails a read | `QueryError::Store(error)` | `n/a` |
| A file's stat or read fails other than by being gone | `QueryError::Files(error)` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `nothing_changed_gives_zero` | Unit | `changed_files == 0`, `new_files == 0`, and `indexed_at` from the store (QY12, QY55) |
| `unchanged_stat_is_not_hashed` | Unit | With every size and mtime equal, a counting `Files` sees no `read` (QY12) |
| `touched_but_unchanged_file_is_not_counted` | Unit | A newer mtime and the same bytes: `changed_files == 0`, and the file was read once (QY12) |
| `racy_file_is_counted` | Unit | Same size and mtime, mtime within 2 seconds of the record's `indexed_at`, new bytes: `changed_files == 1` (QY12) |
| `new_file_is_counted` | Unit | A file in a project folder with no record: `new_files == 1` (QY55) |
| `skipped_new_file_is_not_counted` | Unit | A new file under `node_modules`, and one matched by the project's `exclude`: `new_files == 0` (QY55) |
| `edited_file_is_counted` | Unit | `changed_files == 1` (QY12) |
| `deleted_file_is_counted` | Unit | `changed_files == 1` (QY12) |
| `touched_file_record_is_not_written` | Unit | After `freshness` on a touched file, the `MemoryStore`'s record has its old size and mtime (QY13) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Measuring what freshness costs on a large workspace | Not a spec rule | The design reads a stat per file and walks each project folder once; a measurement checks it |

## Open questions

None.
