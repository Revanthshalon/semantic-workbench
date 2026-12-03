# Feature: Node identity

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G1`, `G8`
Depends on: [errors-and-rule-ids](./errors-and-rule-ids.md), [names-and-paths](./names-and-paths.md), [positions-and-templates](./positions-and-templates.md), [node-kinds](./node-kinds.md), [scope-and-origin](./scope-and-origin.md), [edge-kinds](./edge-kinds.md)

## Objective

This feature defines how a node's id and an unresolved reference's id are computed: the inputs, the bytes written for them, and the hash. Ids are computed, never assigned, so indexing twice gives the same ids and updates nodes instead of duplicating them, and edges can be built before anything is stored. The Rust ids must equal those that `examples/acme-shop/lib/ids.py` computes. When it is done, `NodeId` and `ReferenceId` exist, the `pub(crate)` id writer writes exactly the bytes listed here, and the known inputs give the known ids.

## Interface

| Type | Holds | Rule |
|---|---|---|
| `NodeId` | A node's identity | Computed, never assigned: 64 bits, shown as 16 lowercase hex characters such as `9f2c41d07ab35e18`. See [Node identity](#node-identity) |
| `ReferenceId` | An unresolved reference's identity | Computed as a `NodeId` is, from the reference's own fields |

```rust
// id.rs
/// 64 bits of a BLAKE3 hash. Shown as 16 lowercase hex characters.
/// No PartialOrd or Ord: the order of ids means nothing.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
#[derive(serde::Serialize)] #[serde(into = "String")]   // 16 lowercase hex characters
pub struct NodeId([u8; 8]);
impl NodeId {
    pub fn parse(hex: &str) -> Result<Self, DomainError>;   // for ids typed by a user or read from a store
    pub fn as_bytes(&self) -> &[u8; 8];
}
impl fmt::Display for NodeId { /* 16 lowercase hex */ }

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
#[derive(serde::Serialize)] #[serde(into = "String")]   // 16 lowercase hex characters
pub struct ReferenceId([u8; 8]);       // same API as NodeId

// There is no public NodeId or ReferenceId constructor besides `parse`. Ids are computed
// only inside `Node`'s and `UnresolvedReference`'s constructors, by a `pub(crate)` id writer
// that writes the bytes listed under Node identity.

/// Writes length-prefixed fields into a BLAKE3 hasher. Only `Node` and `UnresolvedReference` compute ids.
pub(crate) struct IdWriter(blake3::Hasher);
impl IdWriter {
    pub(crate) fn new() -> Self;
    pub(crate) fn field(&mut self, bytes: &[u8]) -> &mut Self;  // u32 LE length, then the bytes
    pub(crate) fn node_id(&self) -> NodeId;                     // first 8 bytes of the hash
    pub(crate) fn reference_id(&self) -> ReferenceId;
}
```

The node constructors are in [building-nodes](./building-nodes.md). `UnresolvedReference::new` and `restore` are in [unresolved-references](./unresolved-references.md).

### Node identity

The id is a hash of five inputs:

1. The scope: its type, and the `ProjectId` or `ComposeName` it carries.
2. The path from the origin, or nothing for a declared node.
3. The kind.
4. The qualified name.
5. The ordinal: how many earlier nodes in the same file share the first four inputs (scope, path, kind and qualified name). A node is earlier when its span starts earlier, by line and then by column. The kind is one of the four inputs, so ordinals count per kind: a `Function` `f` and a `Class` `f` in one file both have ordinal `0`. The first has `0`.

The hash is BLAKE3, and the id is its first 8 bytes. Each input is written with its length in front of it before hashing, so two different sets of inputs can never produce the same bytes. Two nodes sharing an id is about a 1 in 40 million chance in a graph of a million nodes, and rule [N6](./graph-validation.md#rules) stops the index if it ever happens.

The bytes of a node id, in order:

1. Each field below is written by `IdWriter::field`: its length in bytes as a `u32`, little-endian, then the bytes themselves. Text is written as UTF-8.
2. Field 1: the scope's type, `workspace`, `project` or `stack`.
3. Field 2: the scope's name, the `ProjectId` or `ComposeName`. Empty (length `0`) for `workspace`.
4. Field 3: the origin's path. Empty for a declared node. A `RelPath` is never empty, so this cannot be confused with a real path.
5. Field 4: `NodeKindName::as_str()`, the snake-case name used in storage, such as `function`. Never the enum's discriminant.
6. Field 5: the qualified name.
7. Field 6: the ordinal, as 4 bytes, little-endian. Like every field it has its length in front, so it is written as `04 00 00 00` and then the 4 bytes.
8. The id is the first 8 bytes of the BLAKE3 hash of all the bytes above, shown as 16 lowercase hex characters.

The bytes of a reference id, in order, each written with `IdWriter::field` as above:

1. `from`: the 8 bytes of the `NodeId`, not its hex text.
2. `name`, as UTF-8.
3. `kind.name().as_str()`, the `EdgeKindName` storage name, such as `calls`. The kind's data is not hashed.
4. The site's path.
5. The site's line, as 4 bytes, little-endian.
6. The site's column, as 4 bytes, little-endian.
7. The id is the first 8 bytes of the BLAKE3 hash of all the bytes above.

The scope's type names are the `Scope` storage names of [scope-and-origin](./scope-and-origin.md). The kind names are the frozen `NodeKindName::as_str` values of [node-kinds](./node-kinds.md) and `EdgeKindName::as_str` values of [edge-kinds](./edge-kinds.md).

Known values. The Rust implementation must give exactly these:

| Inputs | Result |
|---|---|
| Node id: scope type `workspace`, scope name empty, path empty, kind `workspace`, qualified name `workspace`, ordinal `0` | `cf04ba99fe901113` |
| The 55 bytes hashed for the containment root id | `09000000776f726b7370616365000000000000000009000000776f726b737061636509000000776f726b73706163650400000000000000` |
| Node id: scope type `workspace`, scope name empty, path empty, kind `project`, qualified name `billing-api`, ordinal `0` | `4df6a64e2a4a7034` |
| Reference id: `from` `f5a0e93cff6ed70a`, name `pydantic.BaseModel`, kind `imports`, site path `src/shared_api/models.py`, line `1`, column `0` (the first reference of `graph.json`) | `e4a4bafef9607dfa` |

Every other Acme Shop id is in `examples/acme-shop/site/graph.json`, computed by `examples/acme-shop/lib/ids.py`.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| N2 | The id equals the hash of the five inputs. A node cannot be built with any other id | Build |
| N5 | Building the same node twice from the same inputs gives the same id | Build |

N2 and N5 need no check: the id is computed in the constructor and there is no other way to set it.

## Behaviour

- **Stable.** Building the same node twice gives the same id (N5). Building the Acme fixture twice gives equal graphs.
- **The scope decides.** The two `api` services of Acme Shop have the same kind and the same name. One is in stack `billing-api` and one in stack `ledger`, so their ids differ. A project named `billing` and a stack named `billing` also differ, because the scope's type is hashed with its name.
- **The containment root is the same everywhere.** The containment root's qualified name is always `workspace`, so its id is `cf04ba99fe901113` on every machine. The folder name is only its display name.
- **The ordinal separates duplicates.** Two `Function`s `f` in one file have ordinals `0` and `1`, and different ids. The ordinal counts per kind, among nodes with the same scope, path and qualified name, in span-start order (line, then column): a `Function` `f` and a `Class` `f` are not duplicates of each other. Line numbers are not hashed, so editing a line above a function keeps its id.
- **Renames change ids.** Renaming a project's id, or moving a file, gives its nodes new ids.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| `NodeId::parse` given text that is not 16 lowercase hex characters | `DomainError::Malformed { value: ValueKind::NodeId, input, reason }` | `n/a` |
| `ReferenceId::parse` given text that is not 16 lowercase hex characters | `DomainError::Malformed { value: ValueKind::ReferenceId, input, reason }` | `n/a` |

## Success criteria

The tests that build a `Node` go through the constructors of [building-nodes](./building-nodes.md), which compute the id with the id writer defined here.

| Test | Level | Asserts |
|---|---|---|
| `node_id_round_trips_through_hex` | Unit | `parse(id.to_string())` gives the same id |
| `node_id_refuses_upper_case_and_wrong_length` | Unit | `9F2C41D07AB35E18` and a 15-character id are `Malformed` |
| `length_prefix_separates_shifted_fields` | Unit | `field("a").field("bc")` and `field("ab").field("c")` give different ids |
| `known_inputs_give_a_known_id` | Unit | The containment root's six fields give `cf04ba99fe901113`, and project `billing-api`'s give `4df6a64e2a4a7034` |
| `known_inputs_give_a_known_reference_id` | Unit | The first reference of `graph.json` (`from` `f5a0e93cff6ed70a`, `pydantic.BaseModel`, `imports`, `src/shared_api/models.py`, line `1`, column `0`) gives `e4a4bafef9607dfa` |
| `rule_n2_id_is_the_hash_of_the_inputs` | Unit | A parsed node's id equals an `IdWriter` fed the six fields by hand |
| `rule_n5_same_inputs_same_id` | Unit | Two builds of billing's `worker.py` file node give equal ids |
| `scope_changes_the_id` | Unit | Service `api` in stack `billing-api` and in stack `ledger` have different ids |
| `scope_type_changes_the_id` | Unit | Project `billing` and stack `billing` have different ids |
| `ordinal_changes_the_id` | Unit | Two `Function`s `f` in one file with ordinals 0 and 1 differ |
| `workspace_id_is_the_same_everywhere` | Unit | `Node::workspace` with folder names `a` and `b` gives one id |

## Out of scope (deferred)

None.

## Open questions

None.
