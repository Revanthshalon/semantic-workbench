# Feature: Freshness

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q7`, `Q5`
Depends on: [query-results](./query-results.md)

## Objective

The graph changes only on `index` ([X1](../ground-rules/read-only-queries.md#rules)), so an answer may rest on a graph older than the files. Every answer says when the graph was indexed, how many files have changed since and which projects are now on another commit, so the user or the AI tool knows to run `workbench index`. The check reads almost nothing on a large workspace: one or two small files per project, then a stat per file, and a hash only where the stat cannot be trusted. When it is done, `freshness` returns a `Freshness` and writes nothing.

## Interface

```rust
pub async fn freshness<S: GraphStore, F: Files, G: Git>(
    store: &S, files: &F, git: &G, roots: &ProjectRoots,
) -> Result<Freshness, QueryError>;
```

It uses `check_file` and its `FileChange` (`Unchanged`, `Touched`, `Changed`, `Gone`) from [incremental-indexing](../code-indexing/incremental-indexing.md), which owns the racy-file rule; the store's `meta`, `checkouts` and `files` reads ([store-port](../storage/store-port.md)); and the `Git` port's `checkout` ([project-checkouts](../workspace-indexing/project-checkouts.md)). `indexed_at` is ISO 8601 text in UTC in `StoreMeta`; `freshness` converts it to nanoseconds since 1970 UTC, the unit of `FileStat::mtime`, before passing it to `check_file`.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY12 | Freshness works in two steps. First, each project's current commit, read through `Git`, is compared with the stored checkout; a project on another commit is listed in `moved_projects` with both commits. Second, each recorded file is checked by `check_file` with `indexed_at` from the store; `Changed` and `Gone` count in `changed_files`, `Unchanged` and `Touched` do not | Command |
| QY13 | Freshness writes nothing. A `Touched` file's record keeps its old size and mtime until the next index | Command |

## Behaviour

**Nothing changed.** On Acme Shop as indexed, `freshness` gives `changed_files == 0`, `moved_projects` empty and `indexed_at` from the store's `meta`. With every size and mtime equal to its record, no file is read (QY12).

**Touched, not edited.** A file with a newer mtime and the same bytes is read once, its hash equals the record, and it does not count (QY12). Its record is not updated (QY13).

**Racy.** A file with the same size and mtime as its record, whose recorded mtime is within 2 seconds of `indexed_at`, is hashed; new bytes count it as changed. The rule itself is [incremental-indexing](../code-indexing/incremental-indexing.md)'s.

**Edited or deleted.** An edited file counts as 1. A deleted file counts as 1 (QY12).

**Moved commit.** A project whose checkout moved to another commit since the index is listed with `indexed_commit` and `current_commit` (QY12).

**Never indexed.** The store has no `indexed_at` and no records: `indexed_at == None`, `changed_files == 0`, `moved_projects` empty.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The store fails a read | `QueryError::Store(error)` | `n/a` |
| A file's stat or read fails other than by being gone | `QueryError::Files(error)` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `nothing_changed_gives_zero` | Unit | `changed_files == 0`, `moved_projects` empty, and `indexed_at` from the store (QY12) |
| `unchanged_stat_is_not_hashed` | Unit | With every size and mtime equal, a counting `Files` sees no `read` (QY12) |
| `touched_but_unchanged_file_is_not_counted` | Unit | A newer mtime and the same bytes: `changed_files == 0`, and the file was read once (QY12) |
| `racy_file_is_counted` | Unit | Same size and mtime, mtime within 2 seconds of `indexed_at`, new bytes: `changed_files == 1` (QY12) |
| `moved_commit_is_reported` | Unit | A project whose checkout moved to another commit is in `moved_projects` with both commits (QY12) |
| `edited_file_is_counted` | Unit | `changed_files == 1` (QY12) |
| `deleted_file_is_counted` | Unit | `changed_files == 1` (QY12) |
| `touched_file_record_is_not_written` | Unit | After `freshness` on a touched file, the `MemoryStore`'s record has its old size and mtime (QY13) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Measuring what freshness costs on a large workspace | Not a spec rule | The design reads one or two files per project and a stat per file; a measurement checks it |

## Open questions

| Question | Blocks |
|---|---|
| Whether a project is "moved" when one side has no commit: not a git repository at the index but one now, or the reverse | `moved_projects` for non-git projects |
| Whether a file on disk with no record (new since the index) counts in `changed_files`. The sources count only recorded files | `changed_files` for new files |
| Owner decision: where `freshness` gets `Git` from, since `QueryContext` holds none: `QueryContext<S, F, G>`, or a separate argument as above | Every use case calling `freshness` |
