# Feature: Index transaction

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S1`
Depends on: [store-port](./store-port.md), [memory-store](./memory-store.md), [opening-the-store](./opening-the-store.md), [format-version](./format-version.md)

## Objective

`workbench index` writes through one writer, which holds one write transaction from `begin_index` to `commit`. That is how this module keeps [X5](../ground-rules/one-index-at-a-time.md#rules), which `ground-rules` owns: a reader never sees half an index, a failed index changes nothing, and a second index cannot start while one runs. The writer's own reads see its uncommitted writes, so stage 2 can read the call sites the same index just wrote. `begin_index(true)` drops every table and creates the schema again, which is also how a store of another format version is rebuilt. When this feature is done, `begin_index` and `commit` behave as below on both stores, and `meta` records each index.

## Interface

```rust
fn begin_index(&self, force: bool) -> Result<Self::Writer, StoreError>;   // GraphStore
fn commit(self) -> Result<(), StoreError>;                                // IndexWriter
fn graph(&mut self) -> Result<Graph, StoreError>;                         // IndexWriter
```

```rust
// src/adapters/driven/store/sqlite/write.rs
/// The writer of one index on SQLite: one `rusqlite` connection holding one write transaction.
#[derive(Debug)]
pub struct SqliteWriter { /* the connection, with its open transaction */ }
impl IndexWriter for SqliteWriter { /* ... */ }
```

| Step | What happens |
|---|---|
| `begin_index(false)` | Opens its own connection and runs `BEGIN IMMEDIATE`. When another writer holds the write lock, SQLite answers `SQLITE_BUSY` at once, because the busy timeout is `0` ([opening-the-store](./opening-the-store.md)), and that is `StoreError::IndexRunning`. Writes `indexed_at`, the time the index starts, into `meta` |
| `begin_index(true)` | As above, then drops every table, trigger and index, and creates the schema of format `2` again, inside the same transaction, on a store of any format version |
| the writes | `replace_file`, `remove_file`, `resolve`, `rebuild_workspace_layer`, `replace_analysis`, each in the transaction |
| `commit` | Writes `workbench_version`, then commits. Every reader opened afterwards sees the new graph |
| drop without `commit` | Rolls back every write, `meta` included |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST29 | Every write of one index goes through the one writer `begin_index` returned, in one write transaction that `commit` ends. `GraphStore`'s reads see none of it until `commit` | Indexer |
| ST30 | A writer's own reads, `unresolved`, `call_sites` and `graph`, see every write the writer has made so far. `graph` returns every node, edge, reference not marked resolved and record in the transaction | Indexer |
| ST31 | `begin_index(true)` drops every table and creates the schema of format `2` again, inside the index's transaction, whatever the store's format version was. A store rebuilt this way holds only what the index then writes | Indexer |
| ST32 | `meta`'s `indexed_at` is the time the index started, written by `begin_index`; `workbench_version` is the version of the `workbench` that commits. Both are committed with the index, or rolled back with it | Indexer |

The rule that one index runs at a time, and that a failed index changes nothing, is [X5](../ground-rules/one-index-at-a-time.md#rules). This feature implements it; its tests are named there and run here.

## Behaviour

**A normal index.** `begin_index(false)`, then the workspace layer, the files, the references and stage 2, then `commit`. A query run during the index answers from the graph as it was (X5, ST29).

**A second index.** While one writer is held, `begin_index` on the same store, or on a second `SqliteStore` opened on the same file, returns `StoreError::IndexRunning` without waiting (X5).

**A failed index.** The indexer returns an error and drops the writer. Every read gives what it gave before the index, and `indexed_at` is unchanged (X5, ST32).

**Stage 2 reads stage 1.** After `replace_file` of billing's `worker.py`, the same writer's `call_sites()` holds the call sites of the new parse, and `graph()` holds its nodes and edges (ST30).

**`--force`.** `begin_index(true)` on the indexed Acme Shop empties the store inside the transaction, so a reader still sees the old graph until `commit`, and after `commit` sees only what the forced index wrote (ST31). On a store of another format version, it gives a store of format `2` ([format-version](./format-version.md)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Another writer holds the write transaction | `StoreError::IndexRunning`, `an index is already running` ([X5](../ground-rules/one-index-at-a-time.md#rules)) | `n/a` |
| `begin_index` on a store opened for reading | See [opening-the-store](./opening-the-store.md#open-questions) | `n/a` |
| The commit is refused, such as by an edge that ends at a missing node ([ST12](./sqlite-schema.md#rules)) | `StoreError::Backend`, `store failed: <message>` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `second_begin_index_is_index_running` | Store | Owned by [one-index-at-a-time](../ground-rules/one-index-at-a-time.md#success-criteria): while one writer is held, a second `begin_index` gives `StoreError::IndexRunning` (X5) |
| `failed_index_changes_nothing` | Store | Owned by [one-index-at-a-time](../ground-rules/one-index-at-a-time.md#success-criteria): a writer dropped without `commit` after `replace_file` leaves every read as it was (X5) |
| `writes_are_unseen_until_commit` | Store | On the seeded `acme()`, a writer's `remove_file` of billing's `src/billing/services.py`: before `commit`, `nodes_of_file` still gives its nodes; after, none (ST29) |
| `second_sqlite_store_on_the_same_file_is_index_running` | Unit | Two `SqliteStore`s from `open_for_writing` on one file: with a writer of the first held, `begin_index` on the second gives `IndexRunning` at once (X5, ST29) |
| `writer_reads_its_own_writes` | Store | After `replace_file` with a call site from `process`, the same writer's `call_sites()` holds it, and `unresolved()` holds the file's references (ST30) |
| `writer_graph_sees_uncommitted_stage_one_writes` | Store | Owned by [store-port](./store-port.md#success-criteria): a writer's `graph()` holds the writes the writer has made but not committed (ST30) |
| `force_empties_the_store` | Store | On the seeded `acme()`, `begin_index(true)` then `commit` with no writes gives zero counts (ST31) |
| `force_is_unseen_until_commit` | Store | With `begin_index(true)` held, `counts()` still gives the counts of `acme()` (ST29, ST31) |
| `indexed_at_is_written_by_the_index` | Store | On a new store, after `begin_index(false)` and `commit`, `meta().indexed_at` is `Some`; after a second index dropped without `commit`, it is unchanged (ST32) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The message and exit code of a second index | `ground-rules` ([one-index-at-a-time](../ground-rules/one-index-at-a-time.md)) | X5 |
| The order of writes inside an index | `workspace-indexing`, `code-indexing` | The store writes what it is given |
| The `--force` flag | `command-line` | `begin_index` takes a `bool` |

## Open questions

| Question | Blocks |
|---|---|
| Who supplies the time written to `indexed_at`: the store's clock in `begin_index`, or the caller, such as a `begin_index(force, started_at)` parameter, so tests are deterministic? | ST32, the port signature |
| Is `indexed_at` written by `begin_index` or by `commit`? storage-model.md says it is "when the last index started reading files", which may be later than `begin_index` if the workspace layer is read first | ST32 |
| Can SQLite drop and create the FTS5 table inside the index's transaction while readers hold WAL snapshots? If not, `--force` needs another way, such as writing a new file and renaming it at commit | ST31 |
