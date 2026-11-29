# Feature: Resolving references

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S1`
Depends on: [index-transaction](./index-transaction.md)

## Objective

A reference that names something the parser could not place is stored as an unresolved reference, with the full data of its edge kind. Once every file is in, the indexer reads them back, and each one it resolves is replaced by exactly one edge with the same `from`, kind and site ([R4](../graph-model/unresolved-references.md#rules)). Stage 2 then reads every call site, binding and return of the workspace. When this feature is done, `unresolved`, `resolve` and `call_sites` behave as below on both stores, inside the index's transaction.

## Interface

```rust
async fn unresolved(&mut self) -> Result<Vec<UnresolvedReference>, StoreError>;
async fn resolve(&mut self, reference: &UnresolvedReference, edge: Edge) -> Result<(), StoreError>;
async fn call_sites(&mut self) -> Result<(Vec<CallSite>, Vec<Binding>, Vec<Return>), StoreError>;
```

| Operation | Does |
|---|---|
| `unresolved()` | Returns every reference in the store, each with its kind's data and its `flow_resolved` flag, as the writer sees it ([ST30](./index-transaction.md#rules)) |
| `resolve(reference, edge)` | Deletes the reference's row and inserts `edge`, in one step |
| `call_sites()` | Returns every call site, binding and return in the store, as the writer sees it |

The reference's kind data is stored in the columns of [ST15](./sqlite-schema.md#rules) and read back through `UnresolvedReference::restore` ([ST23](./row-mapping.md#rules)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST36 | `resolve` removes the reference and inserts the edge together: after it, the reference is not in `unresolved()` and the edge is in `edges` | Indexer |
| ST37 | `unresolved()` returns each stored reference with the same `EdgeKind`, data included, and the same `flow_resolved` it was written with | Indexer |

## Behaviour

**A reference that waits for its target.** `b.py` is read before `a.py`. Its call to `Invoice` is stored as a reference of kind `Instantiates`. Once `a.py` is in, the indexer resolves it: `resolve(reference, edge)` deletes the reference and inserts the `Instantiates` edge (ST36).

**An import across projects.** Billing's `worker.py` imports `shared_api.models.Invoice`. Its reference has kind `Imports { specifier: "shared_api.models.Invoice", alias: None, type_only: false }`, and reads back from `unresolved()` with that data, so the edge built from it carries the same data (ST37).

**A reference that stays unresolved.** `pydantic.BaseModel` names something outside the workspace. It stays in the store, and `unresolved()` returns it at every index.

**A reference resolved by stage 2b.** It stays in the store with `flow_resolved` set by [stage-two-results](./stage-two-results.md), and `unresolved()` returns it with the flag, so stage 2b can try it again (R4).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| `edge` is refused by the schema, such as a second edge with the same identity | `StoreError::Backend` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `resolve_replaces_the_reference_with_the_edge` | Store | After `replace_file` of `b.py` with one reference and of `a.py` with its target, `resolve` leaves `unresolved()` empty and the edge in `edges` (ST36) |
| `unresolved_keeps_import_data` | Store | A stored `Imports` reference with specifier `shared_api.models.Invoice`, alias `Some("Inv")` and `type_only` true reads back equal (ST37) |
| `unresolved_keeps_flow_resolved` | Store | On the seeded `acme()`, the reference of `r.save()` reads back with `flow_resolved` true (ST37) |
| `unresolved_reference_survives_another_file` | Store | `pydantic.BaseModel`'s reference is still in `unresolved()` after `replace_file` of an unrelated file |
| `call_sites_returns_every_record` | Store | On the seeded `acme()`, `call_sites()` holds `process`'s two call sites, the binding and return records of `acme()`, and nothing else |
| `resolve_rolls_back_with_the_writer` | Store | A `resolve` in a writer dropped without `commit` leaves the reference in the store and no edge (X5) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Which references to try, and the edge to build for each | `code-indexing` ([name-lookup](../code-indexing/name-lookup.md), [cross-project-imports](../code-indexing/cross-project-imports.md)) | The resolver |

## Open questions

| Question | Blocks |
|---|---|
| R4's exception: an `Overrides` reference whose bases all resolved, and none has the name, is removed with no edge. `resolve` needs an `Edge`, so this cannot be written. Add `drop_reference`, or `resolve(reference, Option<Edge>)`? | R4, ST36 |
| Does `resolve` check that the edge has the reference's `from`, kind and site (R4), and refuse it otherwise? With which error? | ST36 |
| Does `unresolved()` return references with `flow_resolved` set? Stage 2a should not resolve them again by name, but stage 2b needs them | ST37, `code-indexing` |
