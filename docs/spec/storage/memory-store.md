# Feature: Memory store

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S2`
Depends on: [store-port](./store-port.md)

## Objective

`MemoryStore` implements `GraphStore` and `IndexWriter` over a `Graph` held in memory, so the indexer and every query can be tested without SQLite. One set of store tests, generic over the port, runs on `MemoryStore` and on SQLite alike, and proves that the two behave the same. The `seed` helper writes a whole `Graph` through the port, so a store test never fills a table by hand. When this feature is done, `MemoryStore` passes every store test, and `seed` puts `fixtures::acme()` into any store.

## Interface

```rust
// src/ports/outbound/memory_store.rs
/// A store in memory: the committed graph behind a mutex.
#[derive(Debug, Default)]
pub struct MemoryStore { /* the committed Graph, the stage of each edge, its StoreMeta, and whether a writer is held */ }

impl From<Graph> for MemoryStore {
    /// A store whose committed graph is `graph`.
    fn from(graph: Graph) -> Self;
}
impl GraphStore for MemoryStore { type Writer = MemoryWriter; /* ... */ }

/// The writer of one index on a `MemoryStore`: a working copy of the graph, put in place by `commit`.
#[derive(Debug)]
pub struct MemoryWriter { /* ... */ }
impl IndexWriter for MemoryWriter { /* ... */ }
```

```rust
// src/ports/outbound/store_tests.rs, #[cfg(test)] only
/// Writes `graph` into `store` through the port, in one index, and commits.
pub(crate) fn seed<S: GraphStore>(store: &S, graph: &Graph) -> Result<(), StoreError>;
```

`seed` calls, on one writer from `begin_index(false)`:

1. `rebuild_workspace_layer` with the graph's workspace nodes, the edges whose derived stage is `workspace` (see below), its warnings, its checkouts, and the file records of its entry `File` nodes ([ST43](./workspace-layer.md#rules)).
2. `replace_file` once for each file record, with the code nodes whose scope is `Project` of the record's project and whose origin's path is the record's path, the edges whose derived stage is `1` or `2a` and that start at those nodes or are the `Contains` edge from the `Project` node to the file's `File` node, and the references, call sites, bindings and returns held by those nodes. In both fixtures every code node lies in a file that has a record.
3. `replace_analysis` with the edges whose derived stage is `2b`, `2d` or `2f`, and the stage 2 records of the graph, the ids of the references whose `flow_resolved` is true, and no warnings.
4. `commit`.

Each store test is written as:

```rust
/// One store test: given a new, empty store.
pub(crate) fn round_trip_of_acme<S: GraphStore>(store: S) -> Result<(), Box<dyn std::error::Error>>;
```

`memory_store.rs` runs each with `MemoryStore::default()`. The SQLite adapter runs each with a `SqliteStore` opened for writing on a new file in a `tempfile` folder ([opening-the-store](./opening-the-store.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST4 | `MemoryStore` behaves as the SQLite store does: every store test passes on both. A behaviour of one store that a store test cannot see on the other is a bug in the test set | CI |

## Behaviour

**Reads.** Each read answers from the committed graph, as SQLite does: the same values, by the same filters.

**An index.** `begin_index` takes the "writer held" flag, or returns `StoreError::IndexRunning` when it is already taken ([X5](../ground-rules/one-index-at-a-time.md#rules)). The writer works on a copy of the committed graph. `commit` puts the copy in place and clears the flag. Dropping the writer clears the flag and throws the copy away, so the committed graph is unchanged.

**The stage of an edge.** The store holds, beside each edge, the stage of the operation that wrote it, the same six-valued set as SQLite's `stage` column ([sqlite-schema](./sqlite-schema.md)). `rebuild_workspace_layer` deletes the edges held with stage `workspace` and inserts the layer's with that stage, exactly as SQLite does ([workspace-layer](./workspace-layer.md)). The stage is not in the `Graph`, and no read returns it.

**Search.** `MemoryStore::search` splits each stored name, qualified name, doc string and signature with the rule of [ST49](./sqlite-schema.md#rules), folds case, and matches each word of the query as a token prefix, all words required, as [ST50 and ST51](./full-text-search.md#rules) say. The shared `search_*` store tests pass on both stores.

**What the writer checks.** The writer keeps what SQLite's schema keeps, so that a store test fails the same way on both: a deleted node takes with it the edges that start at it and the rows that name it ([ST13](./sqlite-schema.md#rules)), and `commit` is refused while an edge ends at a node that is not there ([ST12](./sqlite-schema.md#rules)).

**`From<Graph>`.** The store holds the graph as if one index had committed it. `meta()` gives format version `2`. Each edge of `graph` is held with its derived stage (see below).

**The derived stage.** A `Graph` holds no stage, so `From<Graph>` and `seed` derive each edge's stage, in this order, the first line that fits deciding:

| Edge | Stage |
|---|---|
| Kind is not `Invokes`, and provenance is `Manifest`, `Compose`, `Dockerfile` or `Declared` | `workspace` |
| Kind is `Contains`, and the target is an entry `File` node (the target of an `EntryPoint` edge whose derived stage is `workspace`) | `workspace` |
| `resolved_by` is `Flow` | `2b` |
| `resolved_by` is `RouteMatch` | `2d` |
| `resolved_by` is `MessageMatch` or `CommandMatch` | `2f` |
| Any other `resolved_by`, a stage 2a resolution | `2a` |
| No `resolved_by` | `1` |

`Invokes` is left out of the first line whatever its provenance: the Acme `Invokes` edge has provenance `Compose` and `resolved_by` `CommandMatch`, and its stage is `2f`. On `examples/acme-shop/site/graph.json` this derivation matches the `stage` of all 287 edges: 151 of `1`, 76 of `2a`, 54 of `workspace`, 3 of `2f`, 2 of `2d` and 1 of `2b`. A graph holds no reference that stage 2a resolved, so a seeded store has `2a` edges whose references are not stored; `clear_resolutions` deletes them.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| `begin_index` while a `MemoryWriter` is held | `StoreError::IndexRunning`, `an index is already running` | `n/a` |
| `commit` while an edge ends at a missing node | The `StoreError` variant chosen in [store-port](./store-port.md#open-questions) | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `seed_writes_the_whole_graph` | Store | After `seed(&store, &acme()?)`, `counts()` equals the node, edge and file counts of `acme()` |
| `seed_of_the_workspace_layer_counts_27_and_54` | Store | After `seed` of `acme_workspace_layer()`, `counts()` gives 27 nodes and 54 edges |
| `memory_store_from_graph_reads_it_back` | Unit | `MemoryStore::from(acme()?)`: `node` of every node of `acme()` gives that node |
| `derived_stage_matches_graph_json` | Unit | `MemoryStore::from` of the graph read from `examples/acme-shop/site/graph.json` holds, for each of its 287 edges, the stage that edge has in the file: 151 `1`, 76 `2a`, 54 `workspace`, 3 `2f`, 2 `2d`, 1 `2b` |
| `seed_stages_match_from_graph` | Store | After `seed` of `acme()`, `SELECT stage, count(*) FROM edges GROUP BY stage` on SQLite gives the same six counts, 5 of the 54 `workspace` edges being the `Contains` edges into entry files |
| `memory_store_holds_the_stage_of_the_writer_operation` | Unit | On a `MemoryStore`, after `rebuild_workspace_layer`, `replace_file`, `resolve` and `replace_analysis` each write one edge, the held stages are `workspace`, `1`, `2a` and, for a flow, requests, messages and invokes edge, `2b`, `2d`, `2f`, `2f` (ST44) |
| `memory_writer_dropped_leaves_the_graph` | Unit | `MemoryStore::from(acme()?)`, a writer that removes billing's `worker.py` and is dropped: `nodes_of_file` of it still gives its nodes |
| `every_store_test_runs_on_both_stores` | Unit | The list of store tests run in `memory_store.rs` equals the list run in the SQLite adapter (ST4) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| Is `MemoryStore` compiled only for tests? No Release 1 command uses it | `#[cfg(test)]` on `memory_store.rs` |
| What do `workbench_version` and `indexed_at` hold on a `MemoryStore::from(graph)`? No source says | `meta()` on a seeded `MemoryStore` |
| How `every_store_test_runs_on_both_stores` checks the two lists: a macro that expands each test for both stores would make the test unnecessary. Which form? | The test's form |
