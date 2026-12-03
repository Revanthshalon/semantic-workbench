# Feature: Stage two results

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S1`
Depends on: [index-transaction](./index-transaction.md)

## Objective

Stage 2 runs after every file is in and every reference has been tried. It always works on the whole graph, so the store deletes every result of the previous stage 2 and writes the new ones, inside the index's transaction. Deleting first keeps the results free of leftovers from a call site that is gone. When this feature is done, `replace_analysis` does the two steps below on both stores, and the stage 2 edges and records in the store are exactly those of the last index.

## Interface

```rust
fn replace_analysis(&mut self, analysis: Analysis) -> Result<(), StoreError>;
```

`Analysis` ([store-port](./store-port.md)), inside the index's transaction:

1. Delete every stage 2 edge, every edge whose `resolved_by` is `Flow`, `RouteMatch`, `MessageMatch` or `CommandMatch`. Delete every row of `inferred_types`, `reach`, `route_paths` with their providers, `unmatched_http_calls`, `unmatched_messages` and `message_payloads`. Set `flow_resolved` back to `0` on every reference.
2. Insert `flow_edges`, `requests`, `messages` (the `Sends` and `Receives` edges) and `invokes`; the payloads, the unmatched messages, the inferred types, the reach records, the route paths with their providers, and the unmatched HTTP calls. Set `flow_resolved` to `1` on each reference whose id is in `flow_resolved`. Insert `warnings`, without deleting any stored warning. Each inserted edge gets the stage of its list: `2b` for `flow_edges`, `2d` for `requests`, `2f` for `messages` and `invokes` ([row-mapping](./row-mapping.md#rules)).

`edges_stage_two` serves step 1's delete.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST41 | `replace_analysis` first deletes every stage 2 edge and every stage 2 record, and clears `flow_resolved` on every reference, then inserts the given results. After it, the stage 2 edges and records in the store are exactly those of `analysis` | Indexer |
| ST42 | After `replace_analysis`, a reference has `flow_resolved` `1` exactly when its id is in `analysis.flow_resolved` | Indexer |

## Behaviour

**Acme Shop.** On the seeded `acme()`, `replace_analysis` with the same results leaves `r`'s inferred type `InvoiceRepo` (evidence 2), the `Flow` edge from `r.save()` to `InvoiceRepo.save`, the route path `GET /v1/invoices/{invoice_id}`, the `Requests` edges from `fetch_invoice` and `test_get_invoice`, the `Sends` and `Receives` edges with their `Invoice` payloads, and the `Invokes` edge to `ledger-consumer run` (ST41).

**A call removed.** The test's call to `process` is removed and stage 2 runs again. Its results keep `r`'s inferred type, from `worker.py`'s call, and no longer have `test_services.py` reaching `services.py`. `replace_analysis` with them leaves exactly that in the store (ST41).

**A call with another class.** A call that passes another class to `process` makes stage 2 give no inferred type for `r` and no `Flow` edge. After `replace_analysis`, both are gone from the store, and the reference of `r.save()` has `flow_resolved` `0` (ST41, ST42).

**Edges not made by stage 2 stay.** `Calls` edges with `resolved_by` `Import`, and every workspace edge, are untouched.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A row of `analysis` is refused by the schema, such as a candidate list of exactly one | `StoreError::Backend`, `store failed: <message>` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `replace_analysis_with_the_same_results_changes_nothing` | Store | On the seeded `acme()`, `replace_analysis` with `acme()`'s stage 2 results leaves every analysis read and every `edges` read equal (ST41) |
| `replace_analysis_drops_results_not_given` | Store | `replace_analysis` with `acme()`'s results minus the reach of `test_services.py`: `reached_by` of `services.py` no longer holds `Test(test_services.py)`, and still holds `Binary(worker)` (ST41) |
| `replace_analysis_drops_flow_edge_and_type` | Store | `replace_analysis` with no inferred type and no flow edges: `inferred_type(r)` is `None`, `edges(&[process], Out, &[Calls])` holds no edge with `resolved_by` `Flow`, and `r.save()`'s reference has `flow_resolved` false (ST41, ST42) |
| `replace_analysis_keeps_other_edges` | Store | After `replace_analysis` with empty results, every edge of `acme()` whose `resolved_by` is not a stage 2 resolution is still there, and the `Invokes`, `Requests`, `Sends` and `Receives` edges are gone (ST41) |
| `replace_analysis_sets_flow_resolved` | Store | A reference whose id is in `flow_resolved` reads back with the flag true, and one not in it with false (ST42) |
| `replace_analysis_adds_its_warnings` | Store | After `rebuild_workspace_layer` with one warning and `replace_analysis` with the `HttpCallWithoutLink` warning, `warnings()` holds both |

The end-to-end checks, indexing the fixture, changing a call and indexing again, belong to `code-indexing` ([analysis-pipeline](../code-indexing/analysis-pipeline.md)).

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Computing stage 2 | `code-indexing` ([analysis-pipeline](../code-indexing/analysis-pipeline.md)) | The store writes what it is given |
| Running stage 2 only from the changed nodes outward | Later | A speed-up that gives the same graph |

## Open questions

| Question | Blocks |
|---|---|
| `replace_analysis` adds `analysis.warnings` without deleting, so A3 relies on the workspace layer being written first in the same index. See [workspace-layer](./workspace-layer.md#open-questions) | A3, `replace_analysis_adds_its_warnings` |
| Must every edge in `flow_edges` have `resolved_by` `Flow`, every edge in `requests` be `Requests`, and so on, or does the store accept any edge in any list? | ST41 on bad input |
