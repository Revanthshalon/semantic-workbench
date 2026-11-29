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
pub struct Freshness { pub indexed_at: Option<String>, pub changed_files: u64, pub moved_projects: Vec<MovedProject> }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct MovedProject { pub project: ProjectId, pub indexed_commit: Option<String>, pub current_commit: Option<String> }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct Location {
    pub node: NodeId, pub kind: NodeKindName, pub scope: Scope, pub qualified_name: String,
    pub path: Option<RelPath>, pub line: Option<u32>,
}

/// What every use case takes. Built once per command by `command-line`.
#[derive(Debug)]
pub struct QueryContext<S, F> { pub store: S, pub files: F, pub roots: ProjectRoots }

/// Each project's folder on disk, built from the configuration.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ProjectRoots(/* private */);
impl ProjectRoots {
    pub fn new(roots: Vec<(ProjectId, PathBuf)>) -> ProjectRoots;
    pub fn get(&self, project: &ProjectId) -> Option<&Path>;
}

#[derive(Debug, thiserror::Error)]
pub enum QueryError {
    NotFound { asked: String },   // the field name `asked` is Proposed
    Ambiguous(Vec<Location>),
    Store(StoreError),            // Proposed
    Files(FilesError),            // Proposed
}

impl Location { pub fn of(node: &Node) -> Location; }
```

| Field | Meaning |
|---|---|
| `Answer::result` | The query's result type, listed below |
| `Answer::truncated` | `None` for a complete answer. Otherwise a note of what the budget left out ([QY2](#rules)) |
| `Freshness::indexed_at` | `indexed_at` from the store's `StoreMeta`: ISO 8601 text in UTC; `None` when the store was never indexed |
| `Freshness::changed_files` | How many recorded files have changed or are gone since the index ([freshness](./freshness.md)). The count stands for the list of changed files: an answer says how many, not which |
| `Freshness::moved_projects` | The projects whose checkout is on another commit than at the index |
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
| QY1 | Every answer carries its freshness: when the graph was indexed, how many files have changed since, and which projects are on another commit | Type |
| QY2 | Every answer has a budget. `truncated` is `None` when the answer is complete. When a budget cut it short, `truncated` says so and says what was left out. A use case with a `limit` asks the store for `limit + 1` items; when more than `limit` come back it keeps the first `limit` and `truncated` is `more than <limit> <items>`, such as `more than 20 callers`. It does not count the exact total | Command |
| QY3 | Results are ordered, so the same question on the same graph and the same files gives an equal answer | Command |
| QY4 | A question that matches nothing gives an empty result that says so, not an error. Only naming a node that does not exist is an error ([QY9](./node-ref.md#rules)) | Command |
| QY5 | Every query except `status` first reads `store.meta()`. When its `indexed_at` is `None`, the query returns `QueryError::Store(StoreError::NotIndexed)` and reads nothing else. This holds for every store, `MemoryStore` included. `status` instead returns an `Answer` whose `indexed_at` is `None` ([QY53](./status.md#rules)) | Command |
| QY6 | A use case prints nothing and does not know who called it. The command line and the UTCP manual reach the same use cases, so neither can answer differently | Review |

## Behaviour

**A complete answer.** `search` for `Invoice` on Acme Shop returns `Answer { result: SearchResult { matches: [Class Invoice] }, freshness: Freshness { indexed_at: Some(..), changed_files: 0, moved_projects: [] }, truncated: None }` (QY1, QY2).

**A cut answer.** `callers` with `limit 1` on a node with two callers asks for two, returns one call, and `truncated` is `more than 1 callers` (QY2). The plural is fixed, not adjusted to the number.

**Nothing found.** `search` for a name no node has returns an empty `matches` and no error (QY4).

**Never indexed.** `callers` on an empty `MemoryStore`, whose `meta().indexed_at` is `None`, returns `QueryError::Store(StoreError::NotIndexed)`. `status` on the same store returns an `Answer` with `indexed_at == None` ([QY53](./status.md#rules)) (QY5). How `status` gets a store when the store file does not exist is owned by [wiring](../command-line/wiring.md).

**A location.** `Location::of` Class `Invoice` gives its id, `NodeKindName::Class`, `Scope::Project(shared-api)`, `shared_api.models.Invoice`, `src/shared_api/models.py` and its first line. For Service `api` of stack `billing-api` it gives `Scope::Stack(billing-api)` and no path or line.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A named node does not exist | `QueryError::NotFound { asked }`, `asked` the text given | `n/a` |
| A named node matches several nodes | `QueryError::Ambiguous(locations)` | `n/a` |
| The store was never indexed (not `status`) | `QueryError::Store(StoreError::NotIndexed)` | `n/a` |
| The store fails a read | `QueryError::Store(error)` | `n/a` |
| A file cannot be read for a reason other than being gone | `QueryError::Files(error)` | `n/a` |

`command-line` maps every `QueryError` to exit code `1` ([exit-codes](../ground-rules/exit-codes.md)).

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `location_of_a_parsed_node_has_path_and_line` | Unit | `Location::of` Class `Invoice` has `kind == Class`, scope `shared-api`, path `src/shared_api/models.py` and a line |
| `location_of_a_declared_node_has_no_path` | Unit | `Location::of` Service `api` of stack `billing-api` has `path == None` and `line == None` |
| `every_query_but_status_refuses_an_empty_store` | Unit | On an empty `MemoryStore`, `search`, `node`, `file`, `callers`, `callees`, `neighbors`, `impact`, `tests_to_run`, `explore`, `files` and `deps` each return `QueryError::Store(StoreError::NotIndexed)` (QY5) |
| `same_question_gives_equal_answers` | Unit | Running each use case twice on `fixtures::acme()` gives equal `Answer`s (QY3) |
| `answer_serialises_with_its_three_fields` | Unit | `serde_json::to_value` of an `Answer` has the keys `result`, `freshness` and `truncated` |
| `limit_asks_for_one_more_and_says_more_than` | Unit | `callers` of a node with two callers and `limit = 1`: the store is asked for 2, one call is returned, and `truncated == Some("more than 1 callers")` (QY2) |

QY2 and QY4 are tested by each query's own truncation and empty-result tests.

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| The `Display` text of each `QueryError` variant | The messages `command-line` prints for a failed query |
| Whether `QueryError::Store`, `QueryError::Files` and the field `asked` stand as Proposed | The error type's final form |
| `QueryContext` holds no `Git`, which [freshness](./freshness.md) needs. Owner decision: `QueryContext<S, F, G>` with a `git: G` field, or `Git` passed to each use case as a separate argument | Every use case's final signature |
