# Feature: Building edges

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G5`, `G6`, `G7`
Depends on: [errors-and-rule-ids](./errors-and-rule-ids.md), [positions-and-templates](./positions-and-templates.md), [node-identity](./node-identity.md), [building-nodes](./building-nodes.md), [edge-kinds](./edge-kinds.md), [provenance-and-resolution](./provenance-and-resolution.md)

## Objective

This feature defines `Edge`, the value that joins two nodes, and how one is built and read back. An edge is built from its two end nodes, so the rules about its ends and its provenance are checked when it is built, and a store reads edges back without the nodes. It also defines `EdgeKey`, what makes two edges the same edge. When it is done, `Edge::new` and `Edge::restore` refuse an edge that breaks a Build rule of its kind, and two edges that differ only in their kind's data have equal keys.

## Interface

### Edge

| Field | Type | Required | Meaning |
|---|---|---|---|
| `source` | `NodeId` | yes | The node the edge starts at |
| `target` | `NodeId` | yes | The node the edge ends at |
| `kind` | `EdgeKind` | yes | One of the 29 edge kinds, with its data |
| `site` | `Site` | no | Where in a file the relationship occurs, when it has a place |
| `provenance` | `Provenance` | yes | How the edge came to exist. `Declared` holds `note`, the free text of a hand-written dependency or link, when there is one |
| `resolved_by` | `Resolution` | no | The rule that resolved the reference this edge came from. Empty for an edge not made by resolution |

An edge's identity is its source, target, kind and site. The data of a kind is not part of it, and neither is `resolved_by`. Two calls from one function to another on different lines are two edges, because the site differs.

### Rust

```rust
// edge/mod.rs
#[derive(Debug, Clone, PartialEq, Eq)]   // `serde::Serialize` by hand: {"source", "target", "kind", "data", "site", "provenance", "note", "resolved_by"}, `kind` the `EdgeKindName` and `data` the kind's data, `null` for a kind with none
pub struct Edge {
    source: NodeId, target: NodeId, kind: EdgeKind,
    site: Option<Site>, provenance: Provenance, resolved_by: Option<Resolution>,
}
pub struct EdgeInput { pub kind: EdgeKind, pub site: Option<Site>, pub provenance: Provenance, pub resolved_by: Option<Resolution> }

/// What makes two edges the same edge (E6). The kind's data is not part of it.
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct EdgeKey { pub source: NodeId, pub target: NodeId, pub kind: EdgeKindName, pub site: Option<Site> }

impl Edge {
    /// E1, E2, E3, E13.
    pub fn new(source: &Node, target: &Node, input: EdgeInput) -> Result<Self, DomainError>;
    /// For stores only: E2, E3, E13. Skips E1, which `validate` checked before the write.
    pub fn restore(source: NodeId, target: NodeId, input: EdgeInput) -> Result<Self, DomainError>;
    pub fn source(&self) -> NodeId;
    pub fn target(&self) -> NodeId;
    pub fn kind(&self) -> &EdgeKind;
    pub fn site(&self) -> Option<&Site>;
    pub fn provenance(&self) -> &Provenance;
    pub fn resolved_by(&self) -> Option<Resolution>;
    pub fn key(&self) -> EdgeKey;
}
```

## Rules

None. `Edge::new` checks rules owned by other features: [E1](./edge-kinds.md#rules) and [E2](./edge-kinds.md#rules), [E3](./provenance-and-resolution.md#rules) and [E13](./provenance-and-resolution.md#rules). `EdgeKey` is the key of rule [E6](./graph-validation.md#rules), which `Graph::validate` checks.

## Behaviour

- The checks are `match` expressions over `EdgeKindName` and `NodeKindName`, with no `_` arm.
- `Edge::restore` skips only E1. It still checks E2, E3 and E13.
- A store reads edges back with `Edge::restore`, since what it holds passed `validate` before the write.
- `Edge::key` gives the source, the target, `kind.name()` and the site. Two `Imports` edges that differ only in `alias` have equal keys. Two `Calls` edges between the same functions on different lines have different keys, because the site differs.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| `Edge::new` or `Edge::restore` given a value that breaks E1 (`new` only), E2, E3 or E13 | `DomainError::Rule { rule: RuleId::<Id>, message }`, naming the rule broken | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `restore_still_checks_e3` | Unit | `Edge::restore` with `Runs` and `Manifest` is refused with E3 |
| `restore_still_checks_e2` | Unit | `Edge::restore` of `DependsOn` with the same source and target is refused with E2 |
| `restore_still_checks_e13` | Unit | `Edge::restore` of `Handles` with `resolved_by: None` is refused with E13 |
| `key_ignores_data` | Unit | Two `Imports` edges that differ only in `alias` have equal keys |

## Out of scope (deferred)

None.

## Open questions

None.
