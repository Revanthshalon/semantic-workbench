# Feature: Reading edges

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S2`
Depends on: [store-port](./store-port.md), [memory-store](./memory-store.md)

## Objective

`edges` is the one read every walk uses: the edges out of a set of nodes, into it, or both, narrowed by kind. A walk asks for the edges of one depth, decides where to go, and asks again, so each step is one call and one indexed query ([ST2](./store-port.md#rules)). When this feature is done, `edges` returns exactly the edges described below on both stores.

## Interface

```rust
fn edges(&self, of: &[NodeId], direction: Direction, kinds: &[EdgeKindName]) -> Result<Vec<Edge>, StoreError>;
```

| `direction` | Returns | Served by |
|---|---|---|
| `Direction::Out` | Every edge whose source is in `of` | `edges_source_kind` |
| `Direction::In` | Every edge whose target is in `of` | `edges_target_kind` |
| `Direction::Both` | Every edge whose source or target is in `of`, each once | both |

`kinds` narrows the result to edges of those kinds. The result is a set: no order is promised, and a walk sorts what it gets ([store-port](./store-port.md#behaviour)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST26 | `edges` returns every edge of the asked direction whose kind is in `kinds`, each edge once, with its data, site, provenance and `resolved_by`, and follows no edge further | Indexer |

## Behaviour

**Backwards from `Invoice`.** `edges(&[invoice], Direction::In, &[EdgeKindName::Imports])` on the seeded `acme()` gives the `Imports` edges from billing's `worker.py` and `api.py` and from ledger's files, each with its specifier and site.

**Out of a binary.** `edges(&[worker], Direction::Out, &[EdgeKindName::Publishes])` gives the `Publishes` edge to Topic `kafka/invoice.created`.

**Both ways.** `Direction::Both` on a node with an edge to itself returns that edge once.

**Several nodes.** `of` with the files of one depth gives the edges of all of them in one call. An empty `of` gives an empty `Vec`.

**Calls on one line.** Two `Calls` edges from one function to another, on different lines, are two edges ([E6](../graph-model/graph-validation.md#rules)), and both are returned.

## Errors

None beyond the reads' common errors in [store-port](./store-port.md#errors).

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `edges_in_by_kind` | Store | `edges(&[invoice], In, &[Imports])` holds the `Imports` edges from billing's `worker.py` and `api.py`, and only `Imports` edges (ST26) |
| `edges_out_by_kind` | Store | `edges(&[worker], Out, &[Publishes])` is exactly the edge to `kafka/invoice.created` (ST26) |
| `edges_both_ways_once` | Store | `edges(&[api_binary], Both, &[EntryPoint, Runs])` holds the `EntryPoint` out of it and the `Runs` into it, each once (ST26) |
| `edges_of_several_nodes` | Store | `edges(&[worker_py, api_py], Out, &[Imports])` equals the union of the two single calls (ST26) |
| `edges_keep_their_data` | Store | The `Imports` edge from `worker.py` has its specifier, `type_only` false, site, provenance `TreeSitter` and `resolved_by` `CrossProject` (ST26) |
| `edges_of_empty_set_is_empty` | Store | `edges(&[], Out, &[Calls])` is empty |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The walk, its depth and its budget | `queries` ([walk](../queries/walk.md)) | Above the port |

## Open questions

| Question | Blocks |
|---|---|
| What an empty `kinds` means: every kind, or none? No source says | ST26, every caller that wants every kind |
