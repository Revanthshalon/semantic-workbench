# Feature: Dependencies

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q6`
Depends on: [query-results](./query-results.md)

## Objective

`deps` lists the local dependencies between projects, each with its scope and where it came from: a manifest or the configuration. Runtime links, such as an HTTP call or a topic, are not dependencies; `neighbors` shows them. The UTCP tool is `dependencies`. When it is done, `deps` returns every `DependsOn` edge of the graph as a dependency.

## Interface

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct DependencyList { pub dependencies: Vec<Dependency> }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct Dependency { pub from: ProjectId, pub to: ProjectId, pub scope: DependencyScope, pub provenance: Provenance }

pub fn deps<S: GraphStore, F: Files>(ctx: &QueryContext<S, F>) -> Result<Answer<DependencyList>, QueryError>;
```

`DependencyScope` and `Provenance` are graph-model's ([edge-kinds](../graph-model/edge-kinds.md), [provenance-and-resolution](../graph-model/provenance-and-resolution.md)). At most one `DependsOn` edge joins two projects ([E7](../graph-model/graph-validation.md#rules)). `deps` reads them through the port as a walk does: from the `Workspace` node, `cf04ba99fe901113` on Acme Shop, it follows `Contains` out to each `Project` node, then asks `edges(projects, Out, [DependsOn])` ([reading-edges](../storage/reading-edges.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY51 | `deps` lists every `DependsOn` edge, and no other kind, as a dependency with its two projects, its scope and its provenance, ordered by the `from` project id and then the `to` project id ([QY3](./query-results.md#rules)). `ConnectsTo`, `Publishes` and `Subscribes` are never listed | Command |

## Behaviour

On Acme Shop, `deps` gives two dependencies (QY51):

```
billing-api -> shared-api    build   manifest (pyproject.toml)
ledger-api  -> shared-api    build   manifest (pyproject.toml)
```

The layout is `command-line`'s; the values are `Dependency { from: billing-api, to: shared-api, scope: Build, provenance: Manifest }` and the same from `ledger-api`.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Never indexed | `QueryError::Store(StoreError::NotIndexed)` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `deps_lists_both_dependencies_on_shared_api` | Unit | `billing-api -> shared-api` and `ledger-api -> shared-api`, each `Build` and `Manifest` (QY51) |
| `deps_are_ordered_by_from_then_to` | Unit | The two dependencies come in the order `billing-api -> shared-api`, `ledger-api -> shared-api`, whatever order the store returns the edges in (QY3) |
| `deps_leaves_runtime_links_out` | Unit | No `ConnectsTo`, `Publishes` or `Subscribes` (QY51) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| Where the manifest's file name (`pyproject.toml`), shown in the usage guide, comes from: `Provenance::Manifest` holds none | `Dependency`'s fields |
