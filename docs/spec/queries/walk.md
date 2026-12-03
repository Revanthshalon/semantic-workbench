# Feature: The walk

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q3`, `Q4`, `Q10`
Depends on: [query-results](./query-results.md), [budgets](./budgets.md)

## Objective

`callers`, `callees`, `neighbors`, `impact`, `tests_to_run` and `explore` all walk the graph. The walk runs here, above the store port: it asks the store for the edges of a set of nodes, decides where to go next, and asks again (ADR 0007). The rules of a walk are part of the product, so they are written once, tested without a database, and behave the same on every store. When it is done, `walk` reaches every node within a depth and a node budget, once each, without looping on recursion.

## Interface

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Step { pub direction: Direction, pub kinds: Vec<EdgeKindName> }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct Reached { pub node: NodeId, pub depth: u32, pub via: Edge }

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct WalkResult { pub reached: Vec<Reached>, pub truncated: bool }

pub fn walk<S: GraphStore>(
    store: &S, start: &[NodeId], step: &Step, max_depth: u32, max_nodes: u32,
) -> Result<WalkResult, QueryError>;
```

`walk` uses only `store.edges(of, direction, kinds)` ([reading-edges](../storage/reading-edges.md)). `Direction::In` follows edges against their direction, from target to source.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY18 | The walk is breadth first. It calls `store.edges` once for each depth, with every node first reached at the depth before. It reads each node it reaches with `store.node`, to order it | Command |
| QY19 | A node is reached once, at its smallest depth, with `via` the edge that reached it. The start nodes are never in `reached`, so recursion and mutual recursion end | Command |
| QY20 | `reached` is ordered by depth, then by the location order of the node ([QY3](./query-results.md#rules)). The walk stops when `max_nodes` nodes are reached, and returns `truncated == true`; the nodes it keeps are the first in that order, so a depth that would pass the budget is sorted before it is cut. The callers pass the walk's node budget of 2,000 ([QY11](./budgets.md#rules)) unless they say otherwise | Command |

## Behaviour

**One step out.** From `send_invoice` over `Calls` and `Instantiates`, outwards: Class `Invoice` at depth 1 (QY18).

**Two steps in.** A caller of a caller is at depth 2 (QY18).

**Reached twice.** A node that is both a direct caller and a caller's caller is one entry, at depth 1 (QY19).

**Recursion.** A function that calls itself is not in its own `reached`. Two functions that call each other: the walk returns (QY19).

**Budget.** With `max_nodes = 1`, one node is reached and `truncated == true` (QY20).

**Order.** From Class `Invoice`, inwards over `Imports`, `TypeOf` and `Returns`, one step: 13 nodes at depth 1, billing-api's nine first, in the order of their files and lines, then ledger-api's four (QY20).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The store fails | `QueryError::Store(error)` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `one_step_out` | Unit | From `send_invoice` over `Calls` and `Instantiates`, out: `Invoice` at depth 1 (QY18) |
| `two_steps_in` | Unit | A caller of a caller is at depth 2 (QY18) |
| `node_reached_twice_is_listed_once_at_the_smaller_depth` | Unit | One entry, depth 1 (QY19) |
| `recursion_does_not_loop` | Unit | A function that calls itself is not in its own `reached` (QY19) |
| `mutual_recursion_ends` | Unit | Two functions that call each other: the walk returns (QY19) |
| `budget_cuts_the_walk_short` | Unit | With `max_nodes = 1`: one node and `truncated == true` (QY20) |
| `reached_are_ordered_by_depth_then_location` | Unit | From `shared_api.models.Invoice`, `In` over `Imports`, `TypeOf` and `Returns`, `max_depth = 1`: `reached` is, in this order, File `src/billing/outbox.py`, Parameter `billing.outbox.record.invoice`, File `src/billing/routes/invoices.py`, Route `billing.routes.invoices.get_invoice@GET /{invoice_id}` (line 13), Function `billing.routes.invoices.get_invoice` (line 14), Route `billing.routes.invoices.create_invoice@POST /` (line 18), Function `billing.routes.invoices.create_invoice` (line 19), File `src/billing/worker.py`, Parameter `billing.worker.send_invoice.invoice`, File `src/ledger/clients.py`, Function `ledger.clients.fetch_invoice`, File `src/ledger/consumer.py`, Parameter `ledger.consumer.record_entry.invoice`, all at depth 1 (QY20) |
| `budget_keeps_the_first_nodes_in_location_order` | Unit | The same walk with `max_nodes = 3`: `reached` is File `src/billing/outbox.py`, Parameter `billing.outbox.record.invoice` and File `src/billing/routes/invoices.py`, and `truncated == true` (QY20) |
| `store_is_asked_once_per_depth` | Unit | A counting store sees two `edges` calls for `max_depth = 2` (QY18) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| A recursive query inside the store | Never | The store never walks (ADR 0007) |

## Open questions

| Question | Blocks |
|---|---|
| Which edge is `via` when two edges reach a node at the same depth | QY3 for `via` |
| Capability Q3 asks for "a node and edge budget"; only the node budget is specified. Is there an edge budget, and what is it? | Q3's edge budget |
| Whether the walk stops at `max_depth` when the edges of the last depth would reach nothing new (one call fewer) | The exact count in `store_is_asked_once_per_depth` |
