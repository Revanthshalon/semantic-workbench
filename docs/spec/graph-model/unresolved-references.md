# Feature: Unresolved references

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G8`
Depends on: [errors-and-rule-ids](./errors-and-rule-ids.md), [names-and-paths](./names-and-paths.md), [positions-and-templates](./positions-and-templates.md), [node-identity](./node-identity.md), [edge-kinds](./edge-kinds.md)

## Objective

An unresolved reference is a name the parser saw and could not yet connect to a node: a call, an import, a base class. Resolution turns it into an edge. One that cannot be resolved stays, for example an import into an excluded file. Each reference has its own computed identity, so indexing twice finds the same reference. When it is done, `UnresolvedReference` can be built and read back with a stable id, and it refuses a workspace edge kind (R2).

## Interface

| Field | Type | Meaning |
|---|---|---|
| `id` | computed | A hash of the four fields below, made the same way as a `NodeId` |
| `from` | `NodeId` | The node the reference appears in |
| `name` | text | The name as written |
| `kind` | `EdgeKind` | The kind of edge it becomes when resolved, with its data: a `Mounts` reference keeps its prefix. Never a workspace kind |
| `site` | `Site` | Where it appears |
| `flow_resolved` | flag | True for a reference that stage 2b resolved with `Flow`. It is kept so that 2b can try it again at the next index (R4), and queries do not count it as unresolved. Not part of the id. `new` sets it to false, and the value is never changed in place: stage 2 reports the ids it resolved with `Flow` in its output's `flow_resolved: Vec<ReferenceId>`, the store writes the flag, and `restore` reads it back |

The bytes the id hashes, and its known value for the first reference of `graph.json`, are defined in [node-identity](./node-identity.md).

```rust
// edge/reference.rs
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct UnresolvedReference {
    id: ReferenceId, from: NodeId, name: Name, kind: EdgeKind, site: Site,
    flow_resolved: bool,   // R4: kept after stage 2b resolved it. Not part of the id. `new` sets false
}
impl UnresolvedReference {
    /// R2: `kind` is a code kind. The id hashes `from`, `name`, `kind.name().as_str()`
    /// and the site's path, line and column, with `IdWriter`.
    pub fn new(from: NodeId, name: Name, kind: EdgeKind, site: Site) -> Result<Self, DomainError>;
    /// For stores reading rows back, as `Edge::restore` is. Computes the id from the same
    /// fields as `new`, checks R2 like `new`, and keeps the stored `flow_resolved`.
    pub fn restore(from: NodeId, name: Name, kind: EdgeKind, site: Site, flow_resolved: bool) -> Result<Self, DomainError>;
    pub fn id(&self) -> ReferenceId;
    pub fn from(&self) -> NodeId;
    pub fn name(&self) -> &Name;
    pub fn kind(&self) -> &EdgeKind;
    pub fn site(&self) -> &Site;
    pub fn flow_resolved(&self) -> bool;
}
```

The Rust field `name` is a `Name`, so an empty name cannot be held.

`UnresolvedReference` has no `resolved` field: the store holds that flag ([resolving-references](../storage/resolving-references.md)), and `unresolved()` returns only the references not marked resolved.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| R1 | `from` is a node in the graph | Graph |
| R2 | `kind` is a code edge kind | Build |
| R3 | No two references share an id | Graph |
| R4 | A resolved reference keeps its row, marked resolved, and exactly one edge with the same `from`, kind and site comes from it. An `Overrides` reference whose bases all resolved, and none has the name, is marked resolved with no edge. A reference resolved with `Flow` is not marked resolved: it keeps its row and gets `flow_resolved`, so that it can be tried again when the flow edges are rebuilt at the next index. Every index resolves every reference again | Indexer |

## Behaviour

- `UnresolvedReference::new` and `UnresolvedReference::restore` both check R2, and both compute the id from `from`, `name`, `kind.name().as_str()` and the site. The kind's data is not hashed.
- Reference ids follow the same pattern as node ids: two builds of one reference give one id, and another line gives another id.
- `restore` keeps the stored `flow_resolved`. `new` always gives `false`. Neither changes the id.
- A `Mounts` reference keeps its kind's data, so `kind()` returns the `Mounts` with its prefix.
- R1 and R3 are checked by `Graph::validate` ([graph-validation](./graph-validation.md)).
- R4 is kept by the indexer, which tests it. It has no test here.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| `new` or `restore` given a workspace edge kind | `DomainError::Rule { rule: RuleId::R2, message }`, printed as `rule R2: <message>` | `n/a` |
| A finished graph that breaks R1 or R3 | Not an error: `Graph::validate` returns a `RuleViolation` naming the rule | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_r2_refuses_workspace_kind` | Unit | `DependsOn` is refused with R2 |
| `rule_r2_accepts_code_kind` | Unit | `Calls` is accepted |
| `mounts_reference_keeps_its_prefix` | Unit | `kind()` returns the `Mounts` with its prefix |
| `same_fields_same_id` | Unit | Two builds give one id. Another line gives another id |
| `restore_keeps_flow_resolved` | Unit | `restore` with `flow_resolved: true` gives a reference whose `flow_resolved()` is true and whose id equals `new`'s for the same fields. `new` gives false |
| `restore_still_checks_r2` | Unit | `restore` with `DependsOn` is refused with R2 |
| `rule_r1_reference_from_unknown_node` | Unit | `validate` returns exactly one violation, R1 |
| `rule_r3_refuses_duplicate_reference` | Unit | `validate` returns exactly one violation, R3 |

## Out of scope (deferred)

None. Keeping the Indexer rules is deferred at module level: see [README](./README.md#out-of-scope-deferred).

## Open questions

None.
