# Feature: Opening the store

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S1`
Depends on: [sqlite-schema](./sqlite-schema.md), [store-port](./store-port.md)

## Objective

The SQLite store is one file, opened in one of two ways. `index` opens it for writing, which creates the file and its schema when there is none. Every query opens it for reading, which never creates, changes or writes the file ([X1](../ground-rules/read-only-queries.md#rules)). Every connection uses `rusqlite` and WAL, so queries, including those an AI tool makes, keep reading while an index writes. When this feature is done, `SqliteStore::open_for_reading` and `SqliteStore::open_for_writing` exist, every connection has the four settings below, and a missing file opened for reading gives `NotIndexed`.

## Interface

```rust
// src/adapters/driven/store/sqlite/mod.rs
/// The SQLite store: one file, opened for reading or for writing. It holds the path and a
/// `rusqlite::Connection` for reads. `begin_index` opens a second connection for the writer.
#[derive(Debug)]
pub struct SqliteStore { /* the path, the read connection, and whether it may write */ }

impl SqliteStore {
    /// For every query. Never creates, changes or writes the file.
    pub fn open_for_reading(path: &Path) -> Result<Self, StoreError>;
    /// For `index`. Creates the file and the schema of format 2 when the file does not exist.
    /// `force` skips the format check ([format-version](./format-version.md)). A file that is
    /// not SQLite is refused even with `force`.
    pub fn open_for_writing(path: &Path, force: bool) -> Result<Self, StoreError>;
}
impl GraphStore for SqliteStore { type Writer = SqliteWriter; /* ... */ }
```

`path` is the graph file the configuration resolved: `.workbench/graph.db` under the workspace root unless `storage.path` says otherwise ([storage-and-analysis](../configuration/storage-and-analysis.md)).

Every connection is opened with:

| Setting | Value | Why |
|---|---|---|
| `journal_mode` | `WAL` | Queries keep reading while an index writes |
| `foreign_keys` | `ON` | The edge and reference tables rely on it. SQLite leaves it off by default |
| `synchronous` | `NORMAL` | Safe with WAL, and the store can always be rebuilt |
| `busy_timeout` | `0` | A second index's `BEGIN IMMEDIATE` gets `SQLITE_BUSY` at once, and that is `StoreError::IndexRunning`, so [X5](../ground-rules/one-index-at-a-time.md#rules)'s "stops at once" holds. Readers never wait: in WAL a reader does not block the writer, nor the writer a reader |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST16 | Every connection to the store runs with `journal_mode` `WAL`, `foreign_keys` `ON`, `synchronous` `NORMAL` and `busy_timeout` `0` | Indexer |
| ST17 | A store opened for reading never creates, changes or writes the file. Its `begin_index` returns an error | Indexer |
| ST18 | Opening a file that does not exist for reading gives `StoreError::NotIndexed`. Opening it for writing creates it with the schema of format `2` and `format_version` `2` in `meta` | Indexer |

## Behaviour

**A query on the indexed Acme Shop.** `open_for_reading(".workbench/graph.db")` opens the file, checks the format ([format-version](./format-version.md)), and answers reads. The file is not written.

**A query before any index.** The file does not exist. `open_for_reading` gives `StoreError::NotIndexed` (ST18). What the query then prints is the `queries` module's: every query but `status` fails, and `status` reports "Not indexed yet" with no error ([status](../queries/status.md)).

**The first index.** `open_for_writing` creates the file and runs `schema.sql` (ST18), then the index begins ([index-transaction](./index-transaction.md)).

**A second writer.** `begin_index` runs `BEGIN IMMEDIATE`. With the timeout at `0` it does not wait for the lock: `SQLITE_BUSY` becomes `StoreError::IndexRunning` ([index-transaction](./index-transaction.md)).

**Reading while an index writes.** With WAL, a reader opened while a writer holds its transaction sees the last committed graph ([X5](../ground-rules/one-index-at-a-time.md#rules)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| `open_for_reading` of a file that does not exist | `StoreError::NotIndexed`, `no graph yet: run "workbench index"` | `n/a` |
| The file is not SQLite, has no `meta`, or is of another format version | `StoreError::WrongFormat { found }`, `store was written by another version` ([format-version](./format-version.md)) | `n/a` |
| `begin_index` on a store opened for reading | `StoreError::Backend("store opened for reading")`, `store failed: store opened for reading` | `n/a` |
| The file cannot be opened or created | `StoreError::Backend`, `store failed: <message>` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `connection_settings_are_set` | Unit | On a store opened either way, `PRAGMA journal_mode` gives `wal`, `PRAGMA foreign_keys` `1`, `PRAGMA synchronous` `1` and `PRAGMA busy_timeout` `0` (ST16) |
| `reading_a_missing_file_is_not_indexed` | Unit | `open_for_reading` of a path in an empty folder gives `StoreError::NotIndexed`, whose message is `no graph yet: run "workbench index"`, and the file still does not exist (ST18) |
| `writing_a_missing_file_creates_the_schema` | Unit | `open_for_writing` of a new path creates the file; `meta()` gives `format_version` `2` (ST18) |
| `reading_open_writes_nothing` | Unit | After a store is seeded and closed, `open_for_reading` and every read leave the file's bytes and its `-wal` file unchanged (ST17) |
| `reading_open_cannot_begin_an_index` | Unit | `begin_index(false)` on a store opened for reading returns `StoreError::Backend`, whose message is `store failed: store opened for reading` (ST17) |
| `reader_sees_old_graph_while_writer_holds` | Unit | With a writer from one `open_for_writing` holding a `remove_file` of billing's `src/billing/services.py`, a second store from `open_for_reading` still finds its nodes |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Resolving `storage.path` | `configuration` | The store is handed a path |

## Open questions

| Question | Blocks |
|---|---|
| Does `open_for_writing` create a missing `.workbench/` folder, or must it exist? `init` writes `.workbench/config.yml`, so it usually exists | ST18 when `storage.path` names a new folder |
| Is the schema created in its own transaction when the file is created, or inside the first index's transaction? If inside, a failed first index leaves a file with no `meta`, and the next query gets `WrongFormat` instead of `NotIndexed` | ST18, [index-transaction](./index-transaction.md) |
| A store whose schema exists but that no index has committed (no `indexed_at`): do reads give `NotIndexed` or empty answers? | ST18, decision on `status` |
