# Feature: Status

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q7`
Depends on: [freshness](./freshness.md)

## Objective

`status` reports the state of the graph: when it was indexed, how many nodes, edges and files it holds, the branch and commit each project was on, how many files have changed since and which projects are now on another commit, the warnings of the last index and the files that failed to parse. It is the one query that answers on a store never indexed, so a user can see that the graph does not exist yet. When it is done, `status` returns a `StatusReport` on any store and never fails because nothing was indexed.

## Interface

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct StatusReport {
    pub indexed_at: Option<String>, pub counts: Counts, pub checkouts: Vec<ProjectCheckout>,
    pub warnings: Vec<Warning>, pub failed_files: Vec<FileRecord>,
}

pub async fn status<S: GraphStore, F: Files>(ctx: &QueryContext<S, F>) -> Result<Answer<StatusReport>, QueryError>;
```

`Counts { nodes, edges, files }` and the `meta`, `checkouts`, `warnings` and `files` reads are the store's ([store-port](../storage/store-port.md)). The changed files and moved projects are in the answer's `freshness` ([freshness](./freshness.md)). `Warning` and `ProjectCheckout` are [warnings-and-checkouts](../graph-model/warnings-and-checkouts.md)'.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY52 | `status` reports `indexed_at`, the counts of nodes, edges and files, every project's checkout, every warning of the last index and every file that failed to parse. The changed files and moved projects are its freshness | Command |
| QY53 | When `store.meta().indexed_at` is `None`, `status` returns an `Answer` whose report has `indexed_at == None`, zero counts and empty lists, and no error. The command line prints "Not indexed yet". How `status` gets a store when the store file does not exist is owned by [wiring](../command-line/wiring.md) | Command |

## Behaviour

**Indexed.** On `fixtures::acme()`, `status` reports counts equal to the fixture's numbers of nodes, edges and file records, the fixture's checkouts, and its warnings, among them the one `HttpCallWithoutLink` warning on `ledger.clients.fetch_invoice` that [graph-validation](../graph-model/graph-validation.md#the-acme-shop-graph) defines (QY52).

**Changed since.** Three files edited since the index give `freshness.changed_files == 3` (QY52).

**Never indexed.** An empty `MemoryStore` gives `indexed_at == None`, and no error (QY53).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The store fails a read other than being never indexed | `QueryError::Store(error)` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `status_reports_counts_checkouts_and_warnings` | Unit | `counts` equals the numbers of nodes, edges and file records in `fixtures::acme()`; `checkouts` equals the fixture's checkouts; `warnings` equals the store's warnings and holds one `HttpCallWithoutLink` whose subject is `ledger.clients.fetch_invoice` (QY52) |
| `status_lists_failed_files` | Unit | A fixture with one failed file lists it with its message (QY52) |
| `status_on_an_empty_store_says_not_indexed` | Unit | `indexed_at == None`, and no error (QY53) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The "Not indexed yet" text and the status layout | `command-line` | Rendering |

## Open questions

| Question | Blocks |
|---|---|
| The usage guide's sample shows "4 projects, 3 stacks", but `Counts` holds only nodes, edges and files. Add counts by kind, or drop them from the output? | `StatusReport`'s fields |
| The order of warnings, checkouts and failed files | QY3 for `status` |
| Which checkouts `fixtures::acme()` holds, and whether it holds the `StackNamedAfterFolder` warning the example workspace lists. [graph-validation](../graph-model/graph-validation.md) defines only the `HttpCallWithoutLink` warning; the usage guide's sample and the example workspace show two warnings | Exact values in `status_reports_counts_checkouts_and_warnings` |
| Whether `status` runs `freshness` on a never-indexed store, or returns an empty freshness without reading the files | QY53's cost |
