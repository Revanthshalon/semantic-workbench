# Feature: Store port

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S2`
Depends on: none (it uses the types of [graph-model](../graph-model/README.md))

## Objective

The rest of the program reaches the store through one port: `GraphStore` for reads and for starting an index, and `IndexWriter` for the writes of one index. The port offers the operations listed here and no others, so a second store, such as Memgraph later, implements a small trait and touches nothing else. The store never walks. A walk asks for the edges of a set of nodes, decides where to go next, and asks again, so `impact` and `explore` behave the same on any store. When this feature is done, the two traits and every type they use exist in `src/ports/outbound/store.rs`, and both stores implement them.

## Interface

All in `src/ports/outbound/store.rs`. Every type derives `Debug`, `Clone`, `PartialEq` and `Eq`, except the traits and `StoreError`, which derives `Debug` and `thiserror::Error`.

```rust
/// The reads of the graph, and the start of an index. Every read sees the graph of the
/// last committed index. No read promises an order: each returns a set, and the caller sorts.
pub trait GraphStore {
    /// The writer of one index.
    type Writer: IndexWriter;

    fn node(&self, id: &NodeId) -> Result<Option<Node>, StoreError>;
    fn nodes_named(&self, scope: Option<&Scope>, qualified_name: &str) -> Result<Vec<Node>, StoreError>;
    fn search(&self, text: &str, filter: &NodeFilter, limit: usize) -> Result<Vec<Node>, StoreError>;
    fn nodes_of_file(&self, file: &FileRef) -> Result<Vec<Node>, StoreError>;
    fn edges(&self, of: &[NodeId], direction: Direction, kinds: &[EdgeKindName]) -> Result<Vec<Edge>, StoreError>;
    fn files(&self, filter: &FileFilter) -> Result<Vec<FileRecord>, StoreError>;
    fn warnings(&self) -> Result<Vec<Warning>, StoreError>;
    fn checkouts(&self) -> Result<Vec<ProjectCheckout>, StoreError>;
    fn inferred_type(&self, node: &NodeId) -> Result<Option<InferredType>, StoreError>;
    fn reached_by(&self, node: &NodeId) -> Result<Vec<Root>, StoreError>;
    fn reached_from(&self, root: &Root) -> Result<Vec<NodeId>, StoreError>;
    fn route_paths(&self, route: &NodeId) -> Result<Vec<RoutePath>, StoreError>;
    fn route_paths_provided_by(&self, provider: &NodeId) -> Result<Vec<RoutePath>, StoreError>;
    fn unmatched_http_calls(&self, node: &NodeId) -> Result<Vec<UnmatchedHttpCall>, StoreError>;
    fn unmatched_messages(&self, node: &NodeId) -> Result<Vec<UnmatchedMessage>, StoreError>;
    fn payloads(&self, of: &NodeId) -> Result<Vec<MessagePayload>, StoreError>;   // of a topic, a queue or a class
    fn unreached_files(&self, filter: &FileFilter) -> Result<Vec<FileRecord>, StoreError>;
    fn counts(&self) -> Result<Counts, StoreError>;
    fn meta(&self) -> Result<StoreMeta, StoreError>;
    fn begin_index(&self, force: bool) -> Result<Self::Writer, StoreError>;
}

/// The writes of one index, in one transaction. Dropping the writer without `commit`
/// rolls every write back (X5).
pub trait IndexWriter {
    /// Every node, edge, reference not marked resolved, and record, read inside the open transaction,
    /// so it holds the writes already made, committed or not. Stage 2 reads its graph here.
    fn graph(&mut self) -> Result<Graph, StoreError>;
    fn replace_file(&mut self, parsed: ParsedFile) -> Result<(), StoreError>;
    fn remove_file(&mut self, file: &FileRef) -> Result<(), StoreError>;
    fn unresolved(&mut self) -> Result<Vec<UnresolvedReference>, StoreError>;
    fn clear_resolutions(&mut self) -> Result<(), StoreError>;
    fn resolve(&mut self, reference: &UnresolvedReference, edge: Edge) -> Result<(), StoreError>;
    fn drop_reference(&mut self, id: &ReferenceId) -> Result<(), StoreError>;
    fn rebuild_workspace_layer(&mut self, layer: WorkspaceLayer) -> Result<(), StoreError>;
    fn call_sites(&mut self) -> Result<(Vec<CallSite>, Vec<Binding>, Vec<Return>), StoreError>;
    fn replace_analysis(&mut self, analysis: Analysis) -> Result<(), StoreError>;
    fn commit(self) -> Result<(), StoreError>;
}
```

Every method is a plain `fn`: the store runs one transaction at a time in a single process, so a futures runtime would add a runtime and the `Send` problem and give nothing. A later Memgraph adapter can run its own runtime inside a synchronous method. The SQLite adapter uses `rusqlite` 0.43 with the `bundled` feature, which builds SQLite with FTS5.

| Type | Fields or variants | Meaning |
|---|---|---|
| `Direction` | `Out`, `In`, `Both` | Which edges `edges` returns: those that start at a node of the set, those that end at one, or both. `Copy`. Not `MessageDirection`, which is a message's `Send` or `Receive` |
| `NodeFilter` | `{ pub kinds: Vec<NodeKindName>, pub project: Option<ProjectId> }` | Narrows `search` |
| `FileFilter` | `{ pub project: Option<ProjectId>, pub status: Option<ParseStatus> }` | Narrows `files` and `unreached_files` |
| `FileRef` | `{ pub project: ProjectId, pub path: RelPath }` | One file of one project. `Hash` too |
| `ParsedFile` | `{ pub record: FileRecord, pub nodes: Vec<Node>, pub edges: Vec<Edge>, pub unresolved: Vec<UnresolvedReference>, pub call_sites: Vec<CallSite>, pub bindings: Vec<Binding>, pub returns: Vec<Return> }` | What one parse of one file gives |
| `WorkspaceLayer` | `{ pub nodes: Vec<Node>, pub edges: Vec<Edge>, pub warnings: Vec<Warning>, pub checkouts: Vec<ProjectCheckout>, pub files: Vec<FileRecord> }` | What the workspace layer of one index gives. `files` holds one record for each binary's entry `File` node: five for Acme Shop |
| `Analysis` | `{ pub flow_edges: Vec<Edge>, pub flow_resolved: Vec<ReferenceId>, pub inferred: Vec<InferredType>, pub reach: Vec<Reach>, pub route_paths: Vec<RoutePath>, pub requests: Vec<Edge>, pub unmatched_http_calls: Vec<UnmatchedHttpCall>, pub messages: Vec<Edge>, pub unmatched_messages: Vec<UnmatchedMessage>, pub payloads: Vec<MessagePayload>, pub invokes: Vec<Edge>, pub warnings: Vec<Warning> }` | The results of stage 2. `messages` holds the `Sends` and `Receives` edges |
| `Counts` | `{ pub nodes: u64, pub edges: u64, pub files: u64 }` | `Copy` |
| `StoreMeta` | `{ pub format_version: u32, pub workbench_version: String, pub indexed_at: Option<String> }` | The `meta` values ([format-version](./format-version.md)) |

```rust
#[derive(Debug, thiserror::Error)]
pub enum StoreError {
    /// X5: another index holds the write transaction.
    #[error("an index is already running")]
    IndexRunning,
    /// S3: the store is of another format version, has no `meta`, or is not SQLite.
    /// `found` is the version read, or `None` when there was none to read.
    #[error("store was written by another version")]
    WrongFormat { found: Option<u32> },
    /// No store has been written yet.
    #[error("no graph yet: run \"workbench index\"")]
    NotIndexed,
    /// `remove_file`, or `replace_file` with a `Contains` edge, on a binary's entry `File` node (ST34, ST48).
    #[error("\"{path}\" is a binary's entry file: it is removed with its binary")]
    EntryFile { path: RelPath },
    /// Proposed: a row that does not build its domain value.
    #[error("bad row in \"{table}\": {message}")]
    Row { table: &'static str, message: String },
    /// Proposed: a domain value refused while reading a row.
    #[error("stored value refused: {0}")]
    Domain(#[from] DomainError),
    /// Proposed: any other error of the database or the file system, with its message.
    #[error("store failed: {0}")]
    Backend(String),
}
```

Which operation each part of the program uses:

| Operation | Used by |
|---|---|
| `node` | every query |
| `nodes_named` | naming a node |
| `search` | `query` (the `search` use case), `explore` |
| `nodes_of_file` | `node --file` |
| `edges` | `callers`, `callees`, `impact`, `neighbors`, `explore`, `deps` |
| `files` | `files`, `status`, `index` |
| `warnings` | `status` |
| `checkouts` | `status`, and `context_status` in the `operational-support` mode |
| `counts` | `status` |
| `meta` | `status`, every answer |
| `call_sites` | `index`, stage 2 |
| `inferred_type` | `node` |
| `route_paths` | `node`, `impact`, `search` |
| `route_paths_provided_by` | `node`, `impact` |
| `reached_by`, `reached_from` | `node`, `impact` |
| `unreached_files` | `files --unreached` |
| `unmatched_http_calls` | `node` |
| `unmatched_messages`, `payloads` | `node`, `impact` |
| `begin_index` and every `IndexWriter` operation | `index` |
| `IndexWriter::graph` | `index`, stage 2: fills `StageTwoInput.graph` |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST1 | The indexer and the queries reach the store only through `GraphStore` and `IndexWriter`, and the port offers exactly the operations listed here. `src/use_cases` never names a store's own type or its library | Review |
| ST2 | The store never walks. No operation follows more than one step of edges, and no store uses a recursive query. A walk is done above the port, with one `edges` call per step | Review |
| ST3 | Every write goes through an `IndexWriter` from `begin_index`. `GraphStore`'s reads take `&self` and no read writes the store | Type |

## Behaviour

**A walk.** `impact` on Class `Invoice` of `shared-api` calls `edges(&[invoice], Direction::In, &[EdgeKindName::Imports])`, gets the `Imports` edges from billing's `worker.py` and `api.py`, then calls `edges` again on those files with `EntryPoint`, and so on. Each step is one call, and the store decides nothing about where to go (ST2).

**Reads during an index.** Every `GraphStore` read sees the graph of the last commit, even while a writer is held ([X5](../ground-rules/one-index-at-a-time.md#rules)). A writer's own reads, `unresolved`, `call_sites` and `graph`, see its uncommitted writes ([ST30](./index-transaction.md#rules)).

**The writer reads the whole graph.** `graph()` reads inside the writer's transaction, so after `replace_file` of billing's `worker.py` it holds that file's nodes and edges although no reader can see them yet. Stage 2 builds its `StageTwoInput` from it ([ST30](./index-transaction.md#rules)).

**The stage of an edge.** An edge is not given a stage by its caller. The store records which writer operation wrote it: [workspace-layer](./workspace-layer.md) and [sqlite-schema](./sqlite-schema.md) say how.

**No order.** A read returns a set. Store tests compare results as sets, or after sorting. The `queries` module orders what it shows, and applies any `limit` after sorting.

**Each operation's behaviour** is in the feature that owns it: [node-lookup](./node-lookup.md), [full-text-search](./full-text-search.md), [reading-edges](./reading-edges.md), [reading-records](./reading-records.md), [reading-analysis](./reading-analysis.md), [index-transaction](./index-transaction.md), [replacing-a-file](./replacing-a-file.md), [resolving-references](./resolving-references.md), [workspace-layer](./workspace-layer.md) and [stage-two-results](./stage-two-results.md).

## Errors

Each variant has one message, the text of its `#[error]` attribute. `<name>` is a placeholder. A test asserts the whole string. The command line prints the message as it is, and adds a hint after a colon where [wiring](../command-line/wiring.md) says so.

| Condition | Error or code | Message | Exit code |
|---|---|---|---|
| A second `begin_index` while a writer is held | `StoreError::IndexRunning` ([X5](../ground-rules/one-index-at-a-time.md#rules)) | `an index is already running` | `n/a` |
| The store is of another format version, has no `meta`, or is not SQLite | `StoreError::WrongFormat { found }` ([format-version](./format-version.md)) | `store was written by another version` | `n/a` |
| No store has been written yet | `StoreError::NotIndexed` ([opening-the-store](./opening-the-store.md)) | `no graph yet: run "workbench index"` | `n/a` |
| `remove_file`, or `replace_file` with a `Contains` edge, on an entry `File` node ([ST34](./replacing-a-file.md#rules), [ST48](./workspace-layer.md#rules)) | `StoreError::EntryFile { path }` | `"<path>" is a binary's entry file: it is removed with its binary`, such as `"src/billing/api.py" is a binary's entry file: it is removed with its binary` | `n/a` |
| A row does not build its value | `StoreError::Row { table, message }` ([row-mapping](./row-mapping.md)) | `bad row in "<table>": <message>` | `n/a` |
| A stored value is refused by a domain type | `StoreError::Domain` ([row-mapping](./row-mapping.md)) | `stored value refused: <domain error>`, where `<domain error>` is the `DomainError` text of [errors-and-rule-ids](../graph-model/errors-and-rule-ids.md) | `n/a` |
| The database or the file system fails | `StoreError::Backend` | `store failed: <message>`, `<message>` being the library's own | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `store_error_index_running_text` | Unit | `StoreError::IndexRunning.to_string()` is `an index is already running` |
| `store_error_wrong_format_text` | Unit | `StoreError::WrongFormat { found: Some(1) }.to_string()` and the one with `None` are each `store was written by another version` |
| `store_error_not_indexed_text` | Unit | `StoreError::NotIndexed.to_string()` is `no graph yet: run "workbench index"` |
| `store_error_entry_file_text` | Unit | `StoreError::EntryFile { path: "src/billing/api.py" }.to_string()` is `"src/billing/api.py" is a binary's entry file: it is removed with its binary` |
| `store_error_row_domain_backend_text` | Unit | `Row { table: "nodes", message: "framework x" }` is `bad row in "nodes": framework x`; `Domain` of the `DomainError` `rule A1: empty` is `stored value refused: rule A1: empty`; `Backend("disk full")` is `store failed: disk full` |
| `memory_store_implements_the_port` | Unit | A function generic over `S: GraphStore` compiles and runs with `MemoryStore` (ST1) |
| `sqlite_store_implements_the_port` | Unit | The same function compiles and runs with `SqliteStore` (ST1) |
| `writer_graph_sees_uncommitted_stage_one_writes` | Store | On a new store, `begin_index(false)`, `rebuild_workspace_layer` of `acme_workspace_layer()` and `replace_file` of billing's `worker.py` with its parse, without `commit`: the same writer's `graph()` holds that file's nodes and edges and the 27 layer nodes, and `counts()` on the store still gives zeros (ST3, ST30) |
| `walk_needs_one_edges_call_per_step` | Store | Following `Imports` backwards from `Invoice`, then `EntryPoint` backwards, on the seeded `acme()`, takes two `edges` calls, and the second gives Binary `worker` and Binary `api` of `billing-api` (ST2) |

ST3 is kept by the trait signatures and has no test.

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| A Memgraph implementation of the port | Later | `S4` |
| The walk itself | `queries` ([walk](../queries/walk.md)) | It runs above the port |

## Open questions

| Question | Blocks |
|---|---|
| `StoreError` is sourced only as "includes `IndexRunning`, `WrongFormat { found: Option<u32> }` and `NotIndexed`". `Row`, `Domain` and `Backend` are proposed, and `EntryFile` is added for entry files. Are these the right extra variants? | Every feature's Errors table |
| A record whose file was only touched (same hash, new size and mtime) needs its record rewritten without a parse. No `IndexWriter` operation does that alone. Is it `replace_file` with the file's current nodes, or a new `touch_file(record: FileRecord)`? | [replacing-a-file](./replacing-a-file.md), `code-indexing` [incremental-indexing](../code-indexing/incremental-indexing.md) |
