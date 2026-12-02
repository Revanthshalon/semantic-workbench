# Module: Storage: R1

Status: draft
Module id: `storage`
Capabilities: `S1` to `S3` (`S4` is deferred to Later)
Depends on: `graph-model`
Consolidates: [storage-model.md](../../storage-model.md), [capability map §S](../../capability-map.md#s-storage), the "Storing the model" section of [domain-model.md](../../domain-model.md#storing-the-model), [`examples/acme-shop/SCHEMA.md`](../../../examples/acme-shop/SCHEMA.md) (storage names), ADRs [0006](../../adrs/0006-one-nodes-table-one-edges-table-typed-columns.md), [0007](../../adrs/0007-walks-run-above-the-store-port.md), [0008](../../adrs/0008-no-migrations-the-store-is-rebuilt.md), and the parts of [python-parsing.md](../../python-parsing.md) and ADR [0005](../../adrs/0005-source-is-read-from-files-not-stored.md) that say what is stored

## Objective

This module keeps the knowledge graph between commands. `workbench index` writes the graph into one SQLite file, and every query reads it back, so an AI tool's question is answered without parsing the workspace again. The rest of the program reaches the store only through one port, `GraphStore` with its `IndexWriter`, so a second store can be added later without touching the indexer or the queries, and walks are done above the port so that they behave the same on any store. The store is derived data: it records a format version, refuses a store of any other version, and is rebuilt by `workbench index --force` instead of migrated. `MemoryStore` implements the same port over a `Graph`, so the indexer and the queries are tested without SQLite, and one set of store tests proves that both stores behave alike.

When this module is done, the Acme Shop graph written through the port reads back equal on `MemoryStore` and on SQLite, every write of an index lands in one transaction, and every store test passes on both stores.

## Features

| Feature | Covers | Rules | Depends on |
|---|---|---|---|
| [store-port](./store-port.md) | `GraphStore`, `IndexWriter` (with `graph`), `Direction`, `NodeFilter`, `FileFilter`, `FileRef`, `ParsedFile`, `WorkspaceLayer`, `Analysis`, `Counts`, `StoreMeta`, `StoreError`; walks above the port | ST1, ST2, ST3 | none |
| [memory-store](./memory-store.md) | `MemoryStore`, the store tests and the `seed` helper they share | ST4 | store-port |
| [value-encoding](./value-encoding.md) | How each value is written into a column: ids, hashes, names, scope, origin, site, templates, shapes, arguments, flags, lists, times | ST5, ST6, ST7, ST8, ST9, ST10 | none |
| [sqlite-schema](./sqlite-schema.md) | The full SQL of format `2`: tables, checks, indexes, the edge `stage`, the full-text index and its triggers; what the schema enforces | ST11, ST12, ST13, ST14, ST15, ST49 | value-encoding |
| [opening-the-store](./opening-the-store.md) | `SqliteStore`, opening for reading or for writing, the connection settings, a missing file | ST16, ST17, ST18 | sqlite-schema, store-port |
| [format-version](./format-version.md) | `meta`, format version `2`, `WrongFormat`, no migrations | ST19, ST20, ST21 | opening-the-store |
| [row-mapping](./row-mapping.md) | Rows to domain values and back, for every table; the stage of an edge; the Acme Shop round trip | ST22, ST23, ST24, ST44, ST47 | value-encoding, sqlite-schema, store-port |
| [node-lookup](./node-lookup.md) | `node`, `nodes_named`, `nodes_of_file` | none | store-port, memory-store |
| [full-text-search](./full-text-search.md) | `search`: the full-text index, route full paths, filters and limit | ST25, ST50, ST51 | node-lookup |
| [reading-edges](./reading-edges.md) | `edges` out of, into, or both ways from a set of nodes, by kind | ST26 | store-port, memory-store |
| [reading-records](./reading-records.md) | `files`, `unreached_files`, `warnings`, `checkouts`, `counts`, `meta` | ST27 | store-port, memory-store |
| [reading-analysis](./reading-analysis.md) | `inferred_type`, `reached_by`, `reached_from`, `route_paths`, `route_paths_provided_by`, `unmatched_http_calls`, `unmatched_messages`, `payloads` | ST28 | store-port, memory-store |
| [index-transaction](./index-transaction.md) | `begin_index`, `commit`, the writer's view of its own writes, `--force`, the `meta` an index writes | ST29, ST30, ST31, ST32 | store-port, memory-store, opening-the-store, format-version |
| [replacing-a-file](./replacing-a-file.md) | `replace_file`, `remove_file`, the stage `1` edges into a deleted node | ST33, ST34, ST35 | index-transaction |
| [resolving-references](./resolving-references.md) | `clear_resolutions`, `unresolved`, `resolve`, `drop_reference`, `call_sites` | ST36, ST37, ST45, ST46 | index-transaction |
| [workspace-layer](./workspace-layer.md) | `rebuild_workspace_layer`: nodes updated in place, workspace edges, warnings, checkouts, entry file records | ST38, ST39, ST40, ST43, ST48 | index-transaction |
| [stage-two-results](./stage-two-results.md) | `replace_analysis`: delete the results of stage 2, then insert the new ones | ST41, ST42 | index-transaction |

## Shared decisions

These hold for every feature of the module. A feature repeats none of them. The [ground rules](../ground-rules/README.md) apply as well.

### Where the store is

One SQLite file, `.workbench/graph.db` unless `storage.path` says otherwise. The [configuration](../configuration/storage-and-analysis.md) resolves the path and hands it to the store; this module never reads the configuration. The file is derived data: deleting it loses nothing, and `workbench index --force` rebuilds it.

### The port is the only way in

The indexer and the queries use `GraphStore` and `IndexWriter` ([store-port](./store-port.md)) and nothing else. `src/use_cases` never names `SqliteStore` or `rusqlite`. Only `src/main.rs` builds a `SqliteStore` and hands it over.

### Which rules this module enforces, and how

The domain types are the first guard. The schema is the second, for the rules that are cheap to state in SQL. The schema enforces many rules owned by [graph-model](../graph-model/README.md); [sqlite-schema](./sqlite-schema.md) lists them by id and owns none of them. Every rule the schema cannot state needs more than one row to decide, and `Graph::validate` checks it before anything is written.

Every read returns a set and promises no order. The `queries` module sorts what it shows, and applies every limit after sorting. The `ST` rules are this module's own. Their Enforced values mean:

- **Type**: the port's signatures cannot express a break.
- **Indexer**: kept by how the store writes during an index or answers a read, and proven by a store test or a unit test named in the feature.
- **CI**: a CI job fails when the rule breaks. Here that is `rust-test`, which runs every store test on both stores.
- **Review**: only a reviewer can catch a break.

### What "workspace node" and "stage 2 edge" mean here

- A **workspace node** is a node whose `kind_name().is_workspace()` is true ([node-kinds](../graph-model/node-kinds.md)).
- A **workspace edge** is an edge whose `stage` is `workspace`: one written by `rebuild_workspace_layer`. Its provenance does not decide it: the layer's `Contains` edges from a project to its entry file have provenance `TreeSitter`.
- A **stage 2 edge** is an edge whose `resolved_by` is `Flow`, `RouteMatch`, `MessageMatch` or `CommandMatch`. That is every `Flow` edge, and every `Requests`, `Sends`, `Receives` and `Invokes` edge.
- The **stage 2 records** are the rows of `inferred_types`, `reach`, `route_paths` with `route_path_providers`, `unmatched_http_calls`, `unmatched_messages` and `message_payloads`.

### Store tests

A store test is a plain function generic over `S: GraphStore`, in `src/ports/outbound/store_tests.rs`. It is given a new, empty store, and is run twice: on `MemoryStore` in `memory_store.rs`, and on `SqliteStore` over a file in a `tempfile` folder in the SQLite adapter's tests. A test of Level **Store** is such a function. A test of Level **Unit** runs on one store only: SQLite for the schema and the encoding, `MemoryStore` for its own behaviour. No test here is of Level Binary, except those [one-index-at-a-time](../ground-rules/one-index-at-a-time.md) owns.

The Acme Shop fixtures come from [graph-validation](../graph-model/graph-validation.md): `fixtures::acme_workspace_layer()` (27 nodes, 54 edges) and `fixtures::acme()`. A store test seeds a store with the `seed` helper of [memory-store](./memory-store.md), which writes a `Graph` through the port. No store test fills a table by hand.

### Tech stack

| Crate | Why |
|---|---|
| `rusqlite` 0.43 with the `bundled` feature | The SQLite store. `bundled` builds SQLite with FTS5 and the JSON functions. It is blocking, so the port and every use case are plain `fn`: a single-process CLI runs one transaction at a time, so a futures runtime would add a runtime and the `Send` problem for nothing, and a later Memgraph adapter can run its own runtime inside a synchronous method ([ground rules](../ground-rules/README.md#tech-stack)) |
| `serde_json` | The JSON arrays of lists, call-site arguments, collection shapes and candidates |
| `thiserror` | `StoreError` |
| `tempfile`, as a dev-dependency | A fresh SQLite file for each store test |

Each is added when first needed ([GR20](../ground-rules/README.md#working-rules-gr)). No other crate is used in this module.

The SQL is written as text and run with `rusqlite` at run time. The bundled SQLite provides FTS5 and the JSON functions (`json_array_length`); the schema uses both.

### Commands

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
cargo deny check                               # when Cargo.toml or Cargo.lock changes
```

```bash
cargo test --locked ports::outbound::         # the port, MemoryStore and the store tests on it
cargo test --locked adapters::driven::store:: # the SQLite store, and the store tests on it
```

### Project structure

| Path | Holds |
|---|---|
| `src/ports/outbound/store.rs` | `GraphStore`, `IndexWriter` and every type they use |
| `src/ports/outbound/memory_store.rs` | `MemoryStore` |
| `src/ports/outbound/store_tests.rs` | The store tests and `seed`, `#[cfg(test)]` only |
| `src/adapters/driven/store/sqlite/mod.rs` | `SqliteStore`, opening, the format check |
| `src/adapters/driven/store/sqlite/schema.sql` | The SQL of format `2`, exactly as in [sqlite-schema](./sqlite-schema.md) |
| `src/adapters/driven/store/sqlite/encode.rs` | The value encoding |
| `src/adapters/driven/store/sqlite/rows.rs` | Rows to domain values and back |
| `src/adapters/driven/store/sqlite/read.rs` | The read operations |
| `src/adapters/driven/store/sqlite/write.rs` | `SqliteWriter` and the write operations |

### Code style

Every read of a row builds its value through the domain's constructors and `restore` functions, and a row that does not build is an error, never skipped. From `rows.rs`:

```rust
/// Reads a `framework` column back into a `Framework`. `app` is read only into `Fastapi`.
fn framework(name: &str, app: Option<&str>) -> Result<Framework, StoreError> {
    match (name, app) {
        ("none", None) => Ok(Framework::NoFramework),
        ("fastapi", app) => Ok(Framework::Fastapi { app: app.map(QualifiedName::parse).transpose()? }),
        ("angular", None) => Ok(Framework::Angular),
        (other, _) => Err(StoreError::Row { table: "nodes", message: format!("framework {other}") }),
    }
}
```

### Boundaries

- **Always:** reach the store through the port. Write every value with the encoding of [value-encoding](./value-encoding.md). Build every value read back through its constructor or `restore`. Run every store test on both stores. Change `schema.sql` and [sqlite-schema](./sqlite-schema.md) in the same change.
- **Ask first:** any change to the schema, which raises the format version ([ST20](./format-version.md#rules)). A new operation on the port. A new crate. A new `StoreError` variant.
- **Never:** a walk inside the store: a recursive query, or an operation that follows more than one step of edges ([ST2](./store-port.md#rules)). A migration. A write from a store opened for reading. `INSERT OR REPLACE` on `nodes`, which would delete the edges that start at the node. `VACUUM` on the store: `nodes` has a text key, so its `rowid` is not stable across a `VACUUM`, and `nodes_fts` points at rows by `rowid` (`content_rowid = 'rowid'`). Keeping anything in the store that cannot be rebuilt from the workspace. `src/use_cases` naming `SqliteStore` or `rusqlite`.

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Memgraph as a second store (`S4`), and `storage.backend: memgraph` | Later | On the roadmap and not designed. `src/adapters/driven/store/memgraph` stays a stub behind the `memgraph` feature |
| Resolving `storage.path` and its default, and refusing the Memgraph fields | `configuration` ([storage-and-analysis](../configuration/storage-and-analysis.md)) | The store is handed a path |
| "Has a file changed?" and the racy-file rule (`check_file`) | `code-indexing` ([incremental-indexing](../code-indexing/incremental-indexing.md)); `queries` reuses it ([freshness](../queries/freshness.md)) | They read files through the `Files` port. The store only keeps `size`, `mtime` and the record's own `indexed_at` for them |
| One index at a time, one write transaction, a failed index changes nothing (`X5`) | `ground-rules` ([one-index-at-a-time](../ground-rules/one-index-at-a-time.md)) | Owned there. [index-transaction](./index-transaction.md) implements it |
| Queries never write, and open the store read-only (`X1`) | `ground-rules` ([read-only-queries](../ground-rules/read-only-queries.md)) | Owned there. [opening-the-store](./opening-the-store.md) offers the read-only open |
| The order of writes in an index: the workspace layer, then the files, then the references, then stage 2; and `Graph::validate` before writing | `workspace-indexing` ([index-workspace-layer](../workspace-indexing/index-workspace-layer.md)), `code-indexing` ([analysis-pipeline](../code-indexing/analysis-pipeline.md)) | The store writes what it is given, in the order it is called |
| The `--force` flag, and the sentences printed for each `StoreError` | `command-line` ([command-tree](../command-line/command-tree.md), [wiring](../command-line/wiring.md)) | The store returns the error; the command line words it |
| What a query does with `NotIndexed`: every query but `status` fails, `status` reports "Not indexed yet" | `queries` ([status](../queries/status.md)) | The store only returns the error |
| The `Files`, `Git` and framework-probe ports, and the query result types | `workspace-indexing`, `queries` | Not the store's |
| Running stage 2 only from the changed nodes outward | Later | Stage 2 is replaced in full at every index. A speed-up, not missing behaviour |
| Batch sizes: how many rows go into one statement | Implementation | No behaviour depends on it |

## Open questions

| Question | Blocks |
|---|---|
| The template's Enforced values have none for "kept by the store, proven by a store test". This module uses Indexer for it. Should a value such as `Store` be added to TEMPLATE.md? | Nothing: the Enforced column of every `ST` rule may change name |
| Is `MemoryStore` compiled only for tests (`#[cfg(test)]`), or always? Nothing outside tests uses it in Release 1 | [memory-store](./memory-store.md), `#![allow(dead_code)]` removal |
