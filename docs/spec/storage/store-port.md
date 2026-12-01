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
/// last committed index.
pub trait GraphStore {
    /// The writer of one index.
    type Writer: IndexWriter;

    async fn node(&self, id: &NodeId) -> Result<Option<Node>, StoreError>;
    async fn nodes_named(&self, scope: Option<&Scope>, qualified_name: &str) -> Result<Vec<Node>, StoreError>;
    async fn search(&self, text: &str, filter: &NodeFilter, limit: usize) -> Result<Vec<Node>, StoreError>;
    async fn nodes_of_file(&self, file: &FileRef) -> Result<Vec<Node>, StoreError>;
    async fn edges(&self, of: &[NodeId], direction: Direction, kinds: &[EdgeKindName]) -> Result<Vec<Edge>, StoreError>;
    async fn files(&self, filter: &FileFilter) -> Result<Vec<FileRecord>, StoreError>;
    async fn warnings(&self) -> Result<Vec<Warning>, StoreError>;
    async fn checkouts(&self) -> Result<Vec<ProjectCheckout>, StoreError>;
    async fn inferred_type(&self, node: &NodeId) -> Result<Option<InferredType>, StoreError>;
    async fn reached_by(&self, node: &NodeId) -> Result<Vec<Root>, StoreError>;
    async fn reached_from(&self, root: &Root) -> Result<Vec<NodeId>, StoreError>;
    async fn route_paths(&self, route: &NodeId) -> Result<Vec<RoutePath>, StoreError>;
    async fn route_paths_provided_by(&self, provider: &NodeId) -> Result<Vec<RoutePath>, StoreError>;
    async fn unmatched_http_calls(&self, node: &NodeId) -> Result<Vec<UnmatchedHttpCall>, StoreError>;
    async fn unmatched_messages(&self, node: &NodeId) -> Result<Vec<UnmatchedMessage>, StoreError>;
    async fn payloads(&self, of: &NodeId) -> Result<Vec<MessagePayload>, StoreError>;   // of a topic, a queue or a class
    async fn unreached_files(&self, filter: &FileFilter) -> Result<Vec<FileRecord>, StoreError>;
    async fn counts(&self) -> Result<Counts, StoreError>;
    async fn meta(&self) -> Result<StoreMeta, StoreError>;
    async fn begin_index(&self, force: bool) -> Result<Self::Writer, StoreError>;
}

/// The writes of one index, in one transaction. Dropping the writer without `commit`
/// rolls every write back (X5).
pub trait IndexWriter {
    async fn replace_file(&mut self, parsed: ParsedFile) -> Result<Vec<FileRef>, StoreError>;
    async fn remove_file(&mut self, file: &FileRef) -> Result<Vec<FileRef>, StoreError>;
    async fn unresolved(&mut self) -> Result<Vec<UnresolvedReference>, StoreError>;
    async fn resolve(&mut self, reference: &UnresolvedReference, edge: Edge) -> Result<(), StoreError>;
    async fn rebuild_workspace_layer(&mut self, layer: WorkspaceLayer) -> Result<(), StoreError>;
    async fn call_sites(&mut self) -> Result<(Vec<CallSite>, Vec<Binding>, Vec<Return>), StoreError>;
    async fn replace_analysis(&mut self, analysis: Analysis) -> Result<(), StoreError>;
    async fn commit(self) -> Result<(), StoreError>;
}
```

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
    /// No store has been written yet. Display text not set: see Open questions.
    NotIndexed,
    /// Proposed: a row that does not build its domain value.
    Row { table: &'static str, message: String },
    /// Proposed: a domain value refused while reading a row.
    Domain(#[from] DomainError),
    /// Proposed: any other error of the database or the file system, with its message.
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

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST1 | The indexer and the queries reach the store only through `GraphStore` and `IndexWriter`, and the port offers exactly the operations listed here. `src/use_cases` never names a store's own type or its library | Review |
| ST2 | The store never walks. No operation follows more than one step of edges, and no store uses a recursive query. A walk is done above the port, with one `edges` call per step | Review |
| ST3 | Every write goes through an `IndexWriter` from `begin_index`. `GraphStore`'s reads take `&self` and no read writes the store | Type |

## Behaviour

**A walk.** `impact` on Class `Invoice` of `shared-api` calls `edges(&[invoice], Direction::In, &[EdgeKindName::Imports])`, gets the `Imports` edges from billing's `worker.py` and `api.py`, then calls `edges` again on those files with `EntryPoint`, and so on. Each step is one call, and the store decides nothing about where to go (ST2).

**Reads during an index.** Every `GraphStore` read sees the graph of the last commit, even while a writer is held ([X5](../ground-rules/one-index-at-a-time.md#rules)). A writer's own reads, `unresolved` and `call_sites`, see its uncommitted writes ([ST30](./index-transaction.md#rules)).

**Each operation's behaviour** is in the feature that owns it: [node-lookup](./node-lookup.md), [full-text-search](./full-text-search.md), [reading-edges](./reading-edges.md), [reading-records](./reading-records.md), [reading-analysis](./reading-analysis.md), [index-transaction](./index-transaction.md), [replacing-a-file](./replacing-a-file.md), [resolving-references](./resolving-references.md), [workspace-layer](./workspace-layer.md) and [stage-two-results](./stage-two-results.md).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A second `begin_index` while a writer is held | `StoreError::IndexRunning`, `an index is already running` ([X5](../ground-rules/one-index-at-a-time.md#rules)) | `n/a` |
| The store is of another format version, has no `meta`, or is not SQLite | `StoreError::WrongFormat { found }`, `store was written by another version` ([format-version](./format-version.md)) | `n/a` |
| No store has been written yet | `StoreError::NotIndexed` ([opening-the-store](./opening-the-store.md)) | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `store_error_index_running_text` | Unit | `StoreError::IndexRunning.to_string()` is `an index is already running` |
| `memory_store_implements_the_port` | Unit | A function generic over `S: GraphStore` compiles and runs with `MemoryStore` (ST1) |
| `sqlite_store_implements_the_port` | Unit | The same function compiles and runs with `SqliteStore` (ST1) |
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
| `StoreError` is sourced only as "includes `IndexRunning`, `WrongFormat { found: Option<u32> }` and `NotIndexed`". `Row`, `Domain` and `Backend` are proposed. Are these the right extra variants? | Every feature's Errors table |
| `IndexRunning` and `WrongFormat` take their texts from the usage guide's troubleshooting table. No source gives a text for `NotIndexed` ("Not indexed yet" is what `status` reports, not an error), nor for `Row`, `Domain` and `Backend`. What are they? Does `WrongFormat`'s text also carry "Run `workbench index --force`", or does the command line add it? | The `#[error]` attributes of `NotIndexed`, `Row`, `Domain`, `Backend` |
| `async fn` in a trait gives futures that are not `Send`. `current_thread` runtime, or `impl Future + Send` signatures? | Both traits |
| A record whose file was only touched (same hash, new size and mtime) needs its record rewritten without a parse. No `IndexWriter` operation does that alone. Is it `replace_file` with the file's current nodes, or a new `touch_file(record: FileRecord)`? | [replacing-a-file](./replacing-a-file.md), `code-indexing` [incremental-indexing](../code-indexing/incremental-indexing.md) |
| R4's exception for an `Overrides` reference removed with no edge has no operation: `resolve` needs an `Edge`. Add `drop_reference(&ReferenceId)`, or let `resolve` take `Option<Edge>`? | [resolving-references](./resolving-references.md) |
