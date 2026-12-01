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
pub struct MemoryStore { /* the committed Graph, its StoreMeta, and whether a writer is held */ }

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
pub(crate) async fn seed<S: GraphStore>(store: &S, graph: &Graph) -> Result<(), StoreError>;
```

`seed` calls, on one writer from `begin_index(false)`:

1. `rebuild_workspace_layer` with the graph's workspace nodes, the edges that start at a workspace node and are not stage 2 edges, its warnings, its checkouts, and the file records of its entry `File` nodes ([ST43](./workspace-layer.md#rules)).
2. `replace_file` once for each file record, with the code nodes whose scope is `Project` of the record's project and whose origin's path is the record's path, the edges that start at those nodes and are not stage 2 edges, and the references, call sites, bindings and returns held by those nodes. In both fixtures every code node lies in a file that has a record.
3. `replace_analysis` with the stage 2 edges and records of the graph, the ids of the references whose `flow_resolved` is true, and no warnings.
4. `commit`.

Each store test is written as:

```rust
/// One store test: given a new, empty store.
pub(crate) async fn round_trip_of_acme<S: GraphStore>(store: S) -> Result<(), Box<dyn std::error::Error>>;
```

`memory_store.rs` runs each with `MemoryStore::default()`. The SQLite adapter runs each with a `SqliteStore` opened for writing on a new file in a `tempfile` folder ([opening-the-store](./opening-the-store.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST4 | `MemoryStore` behaves as the SQLite store does: every store test passes on both. A behaviour of one store that a store test cannot see on the other is a bug in the test set | CI |

## Behaviour

**Reads.** Each read answers from the committed graph, as SQLite does: the same values, by the same filters.

**An index.** `begin_index` takes the "writer held" flag, or returns `StoreError::IndexRunning` when it is already taken ([X5](../ground-rules/one-index-at-a-time.md#rules)). The writer works on a copy of the committed graph. `commit` puts the copy in place and clears the flag. Dropping the writer clears the flag and throws the copy away, so the committed graph is unchanged.

**What the writer checks.** The writer keeps what SQLite's schema keeps, so that a store test fails the same way on both: a deleted node takes with it the edges that start at it and the rows that name it ([ST13](./sqlite-schema.md#rules)), and `commit` is refused while an edge ends at a node that is not there ([ST12](./sqlite-schema.md#rules)).

**`From<Graph>`.** The store holds the graph as if one index had committed it. `meta()` gives format version `1`.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| `begin_index` while a `MemoryWriter` is held | `StoreError::IndexRunning` | `n/a` |
| `commit` while an edge ends at a missing node | The `StoreError` variant chosen in [store-port](./store-port.md#open-questions) | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `seed_writes_the_whole_graph` | Store | After `seed(&store, &acme()?)`, `counts()` equals the node, edge and file counts of `acme()` |
| `seed_of_the_workspace_layer_counts_27_and_54` | Store | After `seed` of `acme_workspace_layer()`, `counts()` gives 27 nodes and 54 edges |
| `memory_store_from_graph_reads_it_back` | Unit | `MemoryStore::from(acme()?)`: `node` of every node of `acme()` gives that node |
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
