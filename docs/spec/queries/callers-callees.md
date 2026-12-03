# Feature: Callers and callees

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q10`
Depends on: [node-ref](./node-ref.md), [walk](./walk.md)

## Objective

`callers` lists the functions and methods that call a node, each with the file and line of the call. `callees` lists what a node calls. Both cross projects. On a class, creating an instance counts as a call. Each call says how it was resolved, through an import, an annotation, a re-export or carried from callers (`Flow`), so a reader can tell a call that rests on every caller passing the same class from one read directly from the source. When it is done, both return the calls within a depth and a limit, in order, with the site and `resolved_by` of each.

## Interface

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct CallList { pub calls: Vec<Call> }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct Call { pub node: Location, pub site: Option<Site>, pub depth: u32, pub resolved_by: Option<Resolution> }

pub fn callers<S: GraphStore, F: Files>(
    ctx: &QueryContext<S, F>, node: &NodeRef, depth: Option<u32>, limit: Option<u32>,
) -> Result<Answer<CallList>, QueryError>;

pub fn callees<S: GraphStore, F: Files>(
    ctx: &QueryContext<S, F>, node: &NodeRef, depth: Option<u32>, limit: Option<u32>,
) -> Result<Answer<CallList>, QueryError>;
```

`depth` is 1 by default, 1 to 10; `limit` is 20 by default, 1 to 100 ([budgets](./budgets.md)). `Call::site` and `resolved_by` are those of the `Calls` or `Instantiates` edge that reached the node ([building-edges](../graph-model/building-edges.md), [provenance-and-resolution](../graph-model/provenance-and-resolution.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY27 | `callers` walks inwards and `callees` outwards, over `Calls` and `Instantiates` only, to `depth`. An `Instantiates` edge into a class counts as a call of the class | Command |
| QY28 | Each call holds the node reached as a `Location`, the site of the edge that reached it, its depth, and that edge's `resolved_by`. `calls` is in the order the walk gives: depth, then the location order of the node ([QY3](./query-results.md#rules), [QY20](./walk.md#rules)). Over the limit, the first `limit` calls of that order are returned and `truncated` is `more than <limit> callers` or `more than <limit> callees` ([QY2](./query-results.md#rules)) | Command |

## Behaviour

**Callers at two depths.** `callers` of `billing.worker.send_invoice` with `depth = 2` gives `billing.worker.relay_once` at depth 1, called at `src/billing/worker.py` line 22 column 12 with `resolved_by: SameFile`, and `billing.worker.main` at depth 2, called at line 29 column 8 with `SameFile` (QY27, QY28).

**A class.** `callers` of Class `billing.repo.InvoiceRepo` gives three `Instantiates` callers at depth 1: File `src/billing/worker.py` (site line 12 column 7), Function `tests.conftest.repo` (`tests/conftest.py` line 8 column 11) and Function `tests.test_services.test_process` (`tests/test_services.py` line 6 column 12), each with `resolved_by: Import` (QY27).

**Callees.** `callees` of `billing.worker.main` with `depth = 1` gives `billing.worker.relay_once`, called at `src/billing/worker.py` line 29 column 8 (QY27).

**How a call was resolved.** The caller of `InvoiceRepo.save` is `process`, with `resolved_by: Some(Flow)` (QY28).

**Deeper.** With `depth = 2`, the callers of each caller are added at depth 2 ([walk](./walk.md)).

**Over the limit.** A node with more callers than `limit` returns the first `limit`, in order, with `truncated` saying `more than <limit> callers` ([QY2](./query-results.md#rules)).

**No callers.** A node nothing calls gives empty `calls` and no error ([QY4](./query-results.md#rules)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The node is not found or is ambiguous | `QueryError::NotFound`, `QueryError::Ambiguous` ([QY9](./node-ref.md#rules)) | `n/a` |
| Never indexed | `QueryError::Store(StoreError::NotIndexed)` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `callers_of_send_invoice_at_two_depths` | Unit | `callers` of `billing.worker.send_invoice`, `depth = 2`: `billing.worker.relay_once` at depth 1, site `src/billing/worker.py` 22:12, `resolved_by: SameFile`; then `billing.worker.main` at depth 2, site `src/billing/worker.py` 29:8, `SameFile`; and no other call (QY27, QY28) |
| `callers_of_a_class_are_its_instantiations` | Unit | `callers` of `billing.repo.InvoiceRepo`, `depth = 1`: File `src/billing/worker.py` (12:7), `tests.conftest.repo` (8:11) and `tests.test_services.test_process` (6:12), in that order, each at depth 1 with `resolved_by: Import` (QY27) |
| `callees_of_main` | Unit | `callees` of `billing.worker.main`, `depth = 1`: only `billing.worker.relay_once`, site `src/billing/worker.py` 29:8, `SameFile` (QY27) |
| `callers_are_ordered_by_depth_then_location` | Unit | `callers` of `billing.services.process`, `depth = 2`: `billing.worker.relay_once` (`src/billing/worker.py`) and `tests.test_services.test_process` (`tests/test_services.py`) at depth 1, in that order, then `billing.worker.main` at depth 2 (QY28) |
| `callees_are_ordered_by_location` | Unit | `callees` of `billing.worker.relay_once`: `billing.db.SessionLocal` (`src/billing/db.py` line 7), `billing.outbox.pending` (`src/billing/outbox.py` line 24), `billing.outbox.mark_sent` (line 28), `billing.services.process` (`src/billing/services.py`), `billing.worker.send_invoice` (`src/billing/worker.py` line 15), all at depth 1, in that order (QY28) |
| `callers_over_the_limit_are_truncated` | Unit | A node given 25 callers in the test's fixture, `limit = 20`: the first 20 calls in the order of QY28, and `truncated == Some("more than 20 callers")` (QY28) |
| `callers_show_how_each_call_was_resolved` | Unit | The caller of `InvoiceRepo.save` is `process`, with `resolved_by: Flow` (QY28) |
| `callers_at_depth_two_include_callers_of_callers` | Unit | `callers` of `billing.worker.send_invoice` with `depth = 2` lists `billing.worker.main` with `depth == 2` (QY27) |
| `node_without_callers_gives_an_empty_list` | Unit | Empty `calls`, no error (QY4) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| Whether `site` can be absent on a `Calls` or `Instantiates` edge, so whether `Call::site` is `Option` | `Call`'s final type |
