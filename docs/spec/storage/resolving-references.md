# Feature: Resolving references

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S1`
Depends on: [index-transaction](./index-transaction.md)

## Objective

A reference that names something the parser could not place is stored as an unresolved reference, with the full data of its edge kind. Once every file is in, stage 2a resolves every stored reference again at every index. A reference keeps its row for as long as its node exists, whether or not it resolves, so a later change to another file can change its resolution. The row is marked resolved, and the edge it gives is stored with `stage` `2a` ([R4](../graph-model/unresolved-references.md#rules)). Stage 2 then reads every call site, binding and return of the workspace. When this feature is done, `clear_resolutions`, `unresolved`, `resolve`, `drop_reference` and `call_sites` behave as below on both stores, inside the index's transaction.

## Interface

```rust
fn clear_resolutions(&mut self) -> Result<(), StoreError>;
fn unresolved(&mut self) -> Result<Vec<UnresolvedReference>, StoreError>;
fn resolve(&mut self, reference: &UnresolvedReference, edge: Edge) -> Result<(), StoreError>;
fn drop_reference(&mut self, id: &ReferenceId) -> Result<(), StoreError>;
fn call_sites(&mut self) -> Result<(Vec<CallSite>, Vec<Binding>, Vec<Return>), StoreError>;
```

| Operation | Does |
|---|---|
| `clear_resolutions()` | Deletes every edge whose `stage` is `2a`, and marks every reference unresolved again (`resolved` `0`) |
| `unresolved()` | Returns every reference not marked resolved, each with its kind's data and its `flow_resolved` flag, as the writer sees it ([ST30](./index-transaction.md#rules)) |
| `resolve(reference, edge)` | Inserts `edge` with `stage` `2a` and marks the reference resolved. The reference keeps its row |
| `drop_reference(id)` | Marks the reference resolved with no edge. The row stays. It is the way out for an `Overrides` reference whose bases all resolved and none has the name ([RS27](../code-indexing/class-hierarchy.md#rules)) |
| `call_sites()` | Returns every call site, binding and return in the store, as the writer sees it |

`drop_reference` is a writer operation of its own, and `resolve` does not take an `Option<Edge>`. A reference that stage 2b resolved with a `Flow` edge is not marked resolved: it keeps `resolved` `0` and gets `flow_resolved` `1` from `replace_analysis`.

The reference's kind data is stored in the columns of [ST15](./sqlite-schema.md#rules) and read back through `UnresolvedReference::restore` ([ST23](./row-mapping.md#rules)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST36 | `resolve` inserts the edge and marks the reference resolved together: after it, the reference is not in `unresolved()`, its row is still stored, and the edge is in `edges` with `stage` `2a` | Indexer |
| ST37 | `unresolved()` returns each stored reference not marked resolved with the same `EdgeKind`, data included, and the same `flow_resolved` it was written with | Indexer |
| ST45 | `clear_resolutions` deletes every edge with `stage` `2a` and sets `resolved` to `0` on every reference, `flow_resolved` untouched. After it, `unresolved()` returns every stored reference. Edges of any other stage stay | Indexer |
| ST46 | `drop_reference` marks the reference resolved and inserts no edge. After it, the reference is not in `unresolved()` and its row is stored. A later `clear_resolutions` returns it to `unresolved()` | Indexer |

## Behaviour

**A reference that waits for its target.** `b.py` is read before `a.py`. Its call to `Invoice` is stored as a reference of kind `Instantiates`. Once `a.py` is in, the indexer resolves it: `resolve(reference, edge)` inserts the `Instantiates` edge and marks the row resolved (ST36).

**The next index.** `clear_resolutions` deletes that edge and marks the row unresolved, and 2a resolves it again, to the same edge if nothing changed, or to another if `a.py` changed (ST45).

**An import across projects.** Billing's `worker.py` imports `shared_api.models.Invoice`. Its reference has kind `Imports { specifier: "shared_api.models.Invoice", alias: None, type_only: false }`, and reads back from `unresolved()` with that data, so the edge built from it carries the same data (ST37).

**A reference that stays unresolved.** `pydantic.BaseModel` names something outside the workspace. It stays in the store, and `unresolved()` returns it after every 2a.

**A dropped reference.** `Leaf.save` overrides nothing, because every base resolved and none has `save`. `drop_reference` marks its row resolved with no edge. At the next index `clear_resolutions` returns it, so a `save` added to a base gives the `Overrides` edge (ST46).

**A reference resolved by stage 2b.** It stays in `unresolved()` with `flow_resolved` set by [stage-two-results](./stage-two-results.md), so stage 2b can try it again ([R4](../graph-model/unresolved-references.md#rules)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| `edge` is refused by the schema, such as a second edge with the same identity | `StoreError::Backend`, `store failed: <message>` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `resolve_marks_the_reference_and_inserts_the_edge` | Store | After `replace_file` of `b.py` with one reference and of `a.py` with its target, `resolve` leaves `unresolved()` empty, the edge in `edges` with `stage` `2a`, and the reference's row in the store, read by `graph()` after `clear_resolutions` (ST36) |
| `clear_resolutions_returns_every_reference` | Store | After a `resolve` and a `drop_reference`, `clear_resolutions` makes `unresolved()` hold both references again and deletes the `2a` edge, and an edge of `stage` `1` is still there (ST45) |
| `drop_reference_keeps_the_row_and_adds_no_edge` | Store | After `drop_reference` of a reference, `unresolved()` does not hold it, `counts().edges` is unchanged, and after `clear_resolutions` it is back (ST46) |
| `unresolved_keeps_import_data` | Store | A stored `Imports` reference with specifier `shared_api.models.Invoice`, alias `Some("Inv")` and `type_only` true reads back equal (ST37) |
| `unresolved_keeps_flow_resolved` | Store | On the seeded `acme()`, the reference of `r.save()` reads back with `flow_resolved` true (ST37) |
| `unresolved_reference_survives_another_file` | Store | `pydantic.BaseModel`'s reference is still in `unresolved()` after `replace_file` of an unrelated file |
| `call_sites_returns_every_record` | Store | On the seeded `acme()`, `call_sites()` holds `process`'s two call sites, the binding and return records of `acme()`, and nothing else |
| `resolve_rolls_back_with_the_writer` | Store | A `resolve` in a writer dropped without `commit` leaves the reference unresolved and no edge (X5) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Which references to try, and the edge to build for each | `code-indexing` ([name-lookup](../code-indexing/name-lookup.md), [cross-project-imports](../code-indexing/cross-project-imports.md)) | The resolver |

## Open questions

| Question | Blocks |
|---|---|
| Does `resolve` check that the edge has the reference's `from`, kind and site (R4), and refuse it otherwise? With which error? | ST36 |
