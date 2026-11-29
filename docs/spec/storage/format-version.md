# Feature: Format version

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S3`
Depends on: [opening-the-store](./opening-the-store.md)

## Objective

The store records the version of its schema in `meta`. A newer `workbench` that finds a store of another version refuses it, with a message that says to run `workbench index --force`, instead of migrating it. The store is derived data, so a rebuild is always correct and never loses anything, and migration code would be written and tested for no gain (ADR 0008). When this feature is done, every open checks the version, and a store of any other version, a store with no `meta`, and a file that is not SQLite are all refused the same way.

## Interface

`meta` holds one row per key:

| Key | Value |
|---|---|
| `format_version` | The version of the schema: `1` |
| `workbench_version` | The version of `workbench` that last wrote the store |
| `indexed_at` | When the last index started reading files, as a time ([value-encoding](./value-encoding.md)). It is the start, not the end, so that a file saved while a long index runs counts as racy for `code-indexing`'s racy-file rule ([incremental-indexing](../code-indexing/incremental-indexing.md)) |

```rust
// src/adapters/driven/store/sqlite/mod.rs
/// The format version this build writes and reads.
pub const FORMAT_VERSION: u32 = 1;
```

`GraphStore::meta()` returns these as `StoreMeta { format_version, workbench_version, indexed_at }`. [index-transaction](./index-transaction.md) says when an index writes `workbench_version` and `indexed_at`.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST19 | `meta` holds `format_version`, `workbench_version` and `indexed_at`, one row each | Indexer |
| ST20 | `format_version` is `1`. Any change to the schema raises it | Review |
| ST21 | A store whose `format_version` is not `1`, a file with no `meta` table or no `format_version` row, and a file that is not SQLite are each refused when opened, with `StoreError::WrongFormat`. There are no migrations: `workbench index --force` drops every table and creates the schema again ([ST31](./index-transaction.md#rules)) | Indexer |

## Behaviour

**The same version.** A store with `format_version` `1` is opened.

**Another version.** A store whose `format_version` is `2` is refused with `StoreError::WrongFormat { found: Some(2) }`. The command line prints that the store was written by another version, and to run `workbench index --force` ([wiring](../command-line/wiring.md)).

**No `meta`, or not SQLite.** A file with no `meta` table, or a text file at the store's path, is refused with `StoreError::WrongFormat { found: None }`.

**The cost of an upgrade.** An upgrade that changes the format costs one full index. Nothing that cannot be rebuilt from the workspace is kept in the store.

**`status` and the version.** `status` reads `meta()` and shows when the graph was indexed. A store of another version never reaches `status`: opening it fails first.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| `format_version` is not `1` | `StoreError::WrongFormat { found: Some(n) }`, `store was written by another version` | `n/a` |
| No `meta` table, or no `format_version` row | `StoreError::WrongFormat { found: None }` | `n/a` |
| The file is not SQLite | `StoreError::WrongFormat { found: None }` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `new_store_records_format_1` | Store | On a new store, `meta().format_version` is `1` (ST19, ST20) |
| `store_of_format_1_opens` | Unit | A seeded SQLite store, closed and opened again, opens (ST21) |
| `store_of_format_2_is_refused` | Unit | After `format_version` is set to `2` by SQL, `open_for_reading` and `open_for_writing` each give `WrongFormat { found: Some(2) }` (ST21) |
| `store_without_meta_is_refused` | Unit | A SQLite file with only a table `t` gives `WrongFormat { found: None }` (ST21) |
| `file_that_is_not_sqlite_is_refused` | Unit | A file holding `hello` gives `WrongFormat { found: None }` (ST21) |
| `force_rebuilds_a_store_of_format_2` | Unit | On that store, `begin_index(true)` then `commit` gives a store that opens, with `format_version` `1` (ST21, ST31) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The sentence printed for `WrongFormat` | `command-line` ([wiring](../command-line/wiring.md)) | The store returns the error |

## Open questions

| Question | Blocks |
|---|---|
| Owner decision: how `index --force` gets past `WrongFormat`. Option A: `open_for_writing(path: &Path, force: bool)`, where `force` skips the format check. Option B: `open_for_writing` accepts any format, and `begin_index(false)` checks the format and gives `WrongFormat`, while `begin_index(true)` does not. Also: does `--force` replace a file that is not SQLite at all? The sources say only that `--force` "works on a store of another format version" | ST21, the signature of `open_for_writing`, `force_rebuilds_a_store_of_format_2` |
| What `meta().workbench_version` gives on a store whose schema exists but that no index has committed: empty text, the opening build's version, or an error? `StoreMeta` holds a `String`, not an `Option` | `meta()` on a new store, `new_store_records_format_1` |
