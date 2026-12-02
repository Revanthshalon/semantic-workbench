# Feature: Query results

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q1` to `Q7`, `Q10` to `Q14`
Depends on: none

## Objective

Every query returns the same envelope: `Answer<T>`, holding the plain result, the freshness of the graph and a note of what a budget left out. A result points at nodes through `Location`, so the command line and an AI tool can name each node again. This feature defines those types, the context every use case takes, and the one error type. When it is done, every use case has the types it returns, and the rules every answer keeps are written once here.

## Interface

```rust
// src/use_cases/query/results.rs
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct Answer<T> { pub result: T, pub freshness: Freshness, pub truncated: Option<String> }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct Freshness { pub indexed_at: Option<String>, pub changed_files: u64, pub new_files: u64 }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct Location {
    pub node: NodeId, pub kind: NodeKindName, pub scope: Scope, pub qualified_name: String,
    pub path: Option<RelPath>, pub line: Option<u32>,
}

/// What every use case takes. Built once per command by `command-line`.
#[derive(Debug)]
pub struct QueryContext<S, F> { pub store: S, pub files: F, pub roots: ProjectRoots }

/// Each project's folder on disk and its `exclude` patterns, built from the configuration.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ProjectRoots(/* private */);
impl ProjectRoots {
    pub fn new(roots: Vec<(ProjectId, PathBuf, Vec<String>)>) -> ProjectRoots;
    pub fn get(&self, project: &ProjectId) -> Option<&Path>;
    pub fn exclude(&self, project: &ProjectId) -> &[String];
    pub fn projects(&self) -> Vec<ProjectId>;
}

#[derive(Debug, thiserror::Error)]
pub enum QueryError {
    #[error("no node matches \"{asked}\"")]
    NotFound { asked: String },   // the field name `asked` is Proposed
    #[error("{} nodes match: use a scope or an id to pick one", .0.len())]
    Ambiguous(Vec<Location>),
    #[error("\"{text}\" is not a valid reference: write {form}")]
    BadReference { text: String, form: &'static str },
    #[error(transparent)]
    Store(#[from] StoreError),    // Proposed
    #[error(transparent)]
    Files(#[from] FilesError),    // Proposed
}

impl Location { pub fn of(node: &Node) -> Location; }

/// The canonical order of nodes ([QY3](#rules)). Compares nodes, not locations, because a location has no column.
pub fn location_order(a: &Node, b: &Node) -> std::cmp::Ordering;
```

| Field | Meaning |
|---|---|
| `Answer::result` | The query's result type, listed below |
| `Answer::truncated` | `None` for a complete answer. Otherwise a note of what the budget left out ([QY2](#rules)) |
| `Freshness::indexed_at` | `indexed_at` from the store's `StoreMeta`: ISO 8601 text in UTC; `None` when the store was never indexed |
| `Freshness::changed_files` | How many recorded files have changed or are gone since the index ([freshness](./freshness.md)). The count stands for the list of changed files: an answer says how many, not which |
| `Freshness::new_files` | How many files on disk, in the project folders and not skipped as `index` skips them, have no record: new since the index ([freshness](./freshness.md)) |
| `Location::path`, `line` | The file and first line of a parsed node, from its `Origin::Parsed` span; `None` for a declared node |

`NotFound` and `Ambiguous` come from the sources. `Store`, `Files` and the field name `asked` are **Proposed** by this spec: the sources say a store error and a file error reach the caller, but name no variant.

The result types, each defined by the feature that returns it:

| `T` | Returned by | Defined in |
|---|---|---|
| `SearchResult` | `search` | [search](./search.md) |
| `NodeView` | `node` | [node-view](./node-view.md) |
| `FileView` | `file` | [node-view](./node-view.md) |
| `CallList` | `callers`, `callees` | [callers-callees](./callers-callees.md) |
| `NeighborsResult` | `neighbors` | [neighbors](./neighbors.md) |
| `ImpactResult` | `impact` | [impact](./impact.md), with the sections of [contracts](./contracts.md) |
| `TestList` | `tests_to_run` | [tests-to-run](./tests-to-run.md) |
| `ExploreResult` | `explore` | [explore](./explore.md) |
| `FileList` | `files` | [files](./files.md) |
| `DependencyList` | `deps` | [deps](./deps.md) |
| `StatusReport` | `status` | [status](./status.md) |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY1 | Every answer carries its freshness: when the graph was indexed, how many recorded files have changed since, and how many files on disk are new | Type |
| QY2 | Every answer has a budget. `truncated` is `None` when the answer is complete. When a budget cut it short, `truncated` says so and says what was left out. A use case with a `limit` finishes its walk and sorts the whole result ([QY3](#rules)), then keeps the first `limit`; when it dropped any, `truncated` is `more than <limit> <items>`, such as `more than 20 callers`. It does not count the exact total. A use case does not ask the store for `limit + 1` rows: the store's reads have no order, so a cut made there would keep arbitrary rows. `search` asks the store for every match, so that it can rank before it cuts ([QY21](./search.md#rules)) | Command |
| QY3 | Results are ordered, so the same question on the same graph and the same files gives an equal answer. No store read promises an order; every use case sorts what it got, and every `limit` cuts after the sort. The **location order** compares two nodes by: their scope (nodes in `Project` scopes first, by project id; then nodes in `Stack` scopes by stack name; then nodes in the `Workspace` scope last, the same order as the groups of `impact`, [QY37](./impact.md#rules)); then their path, a node with no path before every node with one; then the start line and the start column of the span; then the kind name, as its snake-case storage text in byte order; then the qualified name in byte order; then the node id as its 16 hex characters. The orders of the lists are in the table below. Every list of nodes or locations that the table does not order otherwise is in location order. The edges of `explore`'s `flow` are sorted by the location order of the source node, then that of the target node, then the edge kind's snake-case name | Command |
| QY4 | A question that matches nothing gives an empty result that says so, not an error. Only naming a node that does not exist is an error ([QY9](./node-ref.md#rules)) | Command |
| QY5 | Every query except `status` first reads `store.meta()`. When its `indexed_at` is `None`, the query returns `QueryError::Store(StoreError::NotIndexed)` and reads nothing else. This holds for every store, `MemoryStore` included. `status` instead returns an `Answer` whose `indexed_at` is `None` ([QY53](./status.md#rules)) | Command |
| QY57 | A `truncated` note that is not a `limit` note ([QY2](#rules)) is one of these exact texts: the walk's node budget, `more than <max_nodes> nodes reached`; `explore`'s files left out, `<n> files left out: <paths>`, the paths in the location order joined by `, `; `file`'s lines left out, `<n> lines left out after line <last>`, `<last>` being the last line returned. `impact` and `tests_to_run` use the walk's note when the walk budget cuts them | Command |
| QY6 | A use case prints nothing and does not know who called it. The command line and the UTCP manual reach the same use cases, so neither can answer differently | Review |

The order of each list, whichever feature returns it. A "node" below is ordered by the location order; a use case that holds `Location`s sorts the nodes before it builds them.

| List | Order |
|---|---|
| `reached` of a walk, `calls` of `callers` and `callees`, `reached` of `neighbors` | Depth, then the location order of the node reached ([walk](./walk.md)) |
| `by_scope` of `impact` | Project scopes by project id, then Stack scopes by stack name, then the Workspace scope. The entries of one scope: the location order of the node ([impact](./impact.md)) |
| `tests` of `impact` and `tests_to_run` | Test id ([QY40](./tests-to-run.md#rules)) |
| `matches` of `search` | Rank, then the location order ([QY21](./search.md#rules)) |
| `files` of `files`; `failed_files` of `status` | Project id, then path |
| `dependencies` of `deps` | `from` project id, then `to` project id |
| `warnings` of `status` | The location order of the subject node, a warning with no subject first; then the warning code's snake-case text |
| `checkouts` of `status` | Project id |
| `nodes` of a `FileView`; the locations of `Ambiguous` | The location order |
| `flow` of `explore` | The edge's source node in location order, then its target node, then the edge kind name ([explore](./explore.md)) |
| `blast_radius` of `explore`; the lists of nodes and locations in the contract sections of `impact` and in every `NodeDetails` | The location order of the node. A `Root` is ordered by the location order of its node |
| Other lists inside the contract sections and `NodeDetails` | `paths`: full path text, then method. `tests`: test id ([QY40](./tests-to-run.md#rules)). `options`: byte order. `http_calls`: the call's site, by path, line and column. `senders` and `handlers`: the location order of the sending or handling node |

## Behaviour

**A complete answer.** `search` for `Invoice` with kind `Class` on Acme Shop returns `Answer { result: SearchResult { matches: [Class Invoice, InvoiceRow, InvoiceIn, InvoiceRepo] }, freshness: Freshness { indexed_at: Some(..), changed_files: 0, new_files: 0 }, truncated: None }` (QY1, QY2).

**A cut answer.** `callers` of `billing.services.process` with `limit 1` finds its callers `relay_once` and `test_process`, sorts them, returns `relay_once` and `truncated` is `more than 1 callers` (QY2, QY3). The plural is fixed, not adjusted to the number.

**Nothing found.** `search` for a name no node has returns an empty `matches` and no error (QY4).

**Never indexed.** `callers` on an empty `MemoryStore`, whose `meta().indexed_at` is `None`, returns `QueryError::Store(StoreError::NotIndexed)`. `status` on the same store returns an `Answer` with `indexed_at == None` ([QY53](./status.md#rules)) (QY5). How `status` gets a store when the store file does not exist is owned by [wiring](../command-line/wiring.md).

**A location.** `Location::of` Class `Invoice` gives its id, `NodeKindName::Class`, `Scope::Project(shared-api)`, `shared_api.models.Invoice`, `src/shared_api/models.py` and its first line. For Service `api` of stack `billing-api` it gives `Scope::Stack(billing-api)` and no path or line.

## Errors

Each variant has one message. `<name>` is a placeholder, and a test asserts the whole string.

| Condition | Error or code | Message | Exit code |
|---|---|---|---|
| A named node does not exist | `QueryError::NotFound { asked }`, `asked` the text given | `no node matches "<asked>"` | `n/a` |
| A named node matches several nodes | `QueryError::Ambiguous(locations)` | `<n> nodes match: use a scope or an id to pick one`. [wiring](../command-line/wiring.md) prints this line, then one location line per candidate | `n/a` |
| A reference is not well formed ([node-ref](./node-ref.md)) | `QueryError::BadReference { text, form }` | `"<text>" is not a valid reference: write <form>` | `n/a` |
| The store was never indexed (not `status`) | `QueryError::Store(StoreError::NotIndexed)` | `no graph yet: run "workbench index"` | `n/a` |
| The store fails a read | `QueryError::Store(error)` | The `StoreError` message ([store-port](../storage/store-port.md#errors)) | `n/a` |
| A file cannot be read for a reason other than being gone | `QueryError::Files(error)` | The `FilesError` message | `n/a` |

`command-line` maps every `QueryError` to exit code `1` ([exit-codes](../ground-rules/exit-codes.md)).

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `location_of_a_parsed_node_has_path_and_line` | Unit | `Location::of` Class `Invoice` has `kind == Class`, scope `shared-api`, path `src/shared_api/models.py` and a line |
| `location_of_a_declared_node_has_no_path` | Unit | `Location::of` Service `api` of stack `billing-api` has `path == None` and `line == None` |
| `every_query_but_status_refuses_an_empty_store` | Unit | On an empty `MemoryStore`, `search`, `node`, `file`, `callers`, `callees`, `neighbors`, `impact`, `tests_to_run`, `explore`, `files` and `deps` each return `QueryError::Store(StoreError::NotIndexed)` (QY5) |
| `same_question_gives_equal_answers` | Unit | Running each use case twice on `fixtures::acme()` gives equal `Answer`s (QY3) |
| `answer_serialises_with_its_three_fields` | Unit | `serde_json::to_value` of an `Answer` has the keys `result`, `freshness` and `truncated` |
| `limit_cuts_after_the_sort_and_says_more_than` | Unit | `callers` of `billing.services.process` with `limit = 1`: one call is returned, `billing.worker.relay_once`, not `tests.test_services.test_process`, and `truncated == Some("more than 1 callers")`. `ReversedStore` ([queries/README](./README.md#testing-strategy)) over the same store gives the same answer (QY2, QY3) |
| `location_order_compares_scope_path_position` | Unit | Sorting Service `api` of stack `billing-api`, Stack `billing-api` (Workspace scope), Binary `api` of `billing-api`, `File src/billing/outbox.py`, Parameter `billing.outbox.record.invoice` (line 20 of that file), `File src/billing/worker.py` and `File src/ledger/clients.py` gives this order: Binary `api` of `billing-api` (no path), `outbox.py`, the parameter, `worker.py`, `clients.py` (project `ledger-api`), Service `api` of stack `billing-api`, Stack `billing-api`, whatever order they start in (QY3, E1) |
| `location_order_breaks_ties_by_kind_name_then_id` | Unit | Two nodes added to a copy of the fixture at the same path, line and column: a `Function` `f` and a `Class` `f` order `Class` first (`class` before `function`). Two `Function`s with the same position and different qualified names order by qualified name. Two with every field equal but the ordinal order by id text (QY3) |
| `query_error_texts` | Unit | `NotFound { asked: "shared-api:shared_api.models.Nope" }` is `no node matches "shared-api:shared_api.models.Nope"`; `Ambiguous` of two locations is `2 nodes match: use a scope or an id to pick one`; `Store(NotIndexed)` is `no graph yet: run "workbench index"` |
| `rule_qy57_truncated_note_texts` | Unit | A walk cut at `max_nodes = 3` gives `more than 3 nodes reached`; `explore` with `max_files = 1` that leaves out one file `src/billing/outbox.py` gives `1 files left out: billing-api:src/billing/outbox.py`; `file` of a 2,500-line file with `limit` `None` gives `500 lines left out after line 2000` (QY57) |

QY2 and QY4 are tested by each query's own truncation and empty-result tests.

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| Whether `QueryError::Store`, `QueryError::Files` and the field `asked` stand as Proposed | The error type's final form |
