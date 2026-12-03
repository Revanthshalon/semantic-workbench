# Feature: Building nodes

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G1`, `G2`, `G3`, `G4`, `G11`
Depends on: [node-identity](./node-identity.md), [node-kinds](./node-kinds.md), [scope-and-origin](./scope-and-origin.md), [node-data](./node-data.md)

## Objective

This feature defines `Node` and the only ways to build one: from a parsed file, from the configuration, as a binary of a project, or as the containment root. Each constructor computes the id and checks every node rule that a single node can break, so a node that exists is a valid node. A node has no public field and no setter: a changed node is a new node, since its id depends on its fields. When it is done, `Node::parsed`, `Node::declared`, `Node::binary` and `Node::workspace` exist, each checks the rules listed below, and a `Binary` cannot be given to `Node::declared`, because its input type has no such kind.

## Interface

| Field | Type | Required | Meaning |
|---|---|---|---|
| `id` | `NodeId` | yes | Computed from the fields below |
| `kind` | `NodeKind` | yes | One of the 33 node kinds, holding the kind's own data, which may be nothing |
| `name` | `Name` | yes | The short name, such as `Invoice` |
| `qualified_name` | `QualifiedName` | yes | The full name within the scope, such as `shared_api.models.Invoice` |
| `scope` | `Scope` | yes | What the node belongs to |
| `origin` | `Origin` | yes | Parsed or declared |

A node holds no timestamp and no copy of the source code. Source is read from the file through the node's span when a query needs it. A code node holds no language. Its language is its file's, held by the file record. A project's main language is held by the `Project` node.

```rust
// node/mod.rs
#[derive(Debug, Clone, PartialEq, Eq)]   // `serde::Serialize` by hand: {"id", "kind", "name", "qualified_name", "scope", "origin", "data"}, `kind` the `NodeKindName` and `data` the kind's data, `null` for a kind with none
pub struct Node { id: NodeId, kind: NodeKind, name: Name, qualified_name: QualifiedName, scope: Scope, origin: Origin }

pub struct ParsedNode {
    pub scope: Scope, pub path: RelPath, pub span: Span, pub kind: NodeKind,
    /// The count of earlier nodes of the same file that share scope, path, kind and
    /// qualified name. A node is earlier when its span starts earlier (line, then column).
    pub name: Name, pub qualified_name: QualifiedName, pub ordinal: u32,
}
pub struct DeclaredNode { pub scope: Scope, pub kind: DeclaredKind, pub name: Name, pub qualified_name: QualifiedName }

/// The kinds the configuration can declare: every workspace kind except `Workspace`
/// and `Binary`. `Workspace` is built only by `Node::workspace`, which fixes its
/// qualified name and so its id. `Binary` is built by `Node::binary`, so that N9
/// checks its framework.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum DeclaredKind {
    Project(ProjectData), Stack,
    Service(ServiceData), ExternalService(ServiceData), Network, Topic, Queue,
}
impl From<DeclaredKind> for NodeKind { /* the variant of the same name */ }
pub struct BinaryNode { pub project: ProjectId, pub name: Name, pub data: BinaryData }

impl Node {
    /// N2 to N5, N9, N10. A code kind needs `ParsedFrom::Source`; only Stack, Service,
    /// ExternalService and Network may come from `Compose`.
    pub fn parsed(input: ParsedNode, from: ParsedFrom) -> Result<Self, DomainError>;
    /// N3 only. `DeclaredKind` has no code kind, no role, no `Workspace` and no `Binary`,
    /// so N4 (code kind), N9 and N10 cannot be broken. A workspace is built by
    /// `Node::workspace`, a binary by `Node::binary`.
    pub fn declared(input: DeclaredNode) -> Result<Self, DomainError>;
    /// A binary needs its project's language to check its framework (N9).
    /// Scope is `Project(project)` and the qualified name is the binary's name.
    pub fn binary(input: BinaryNode, project_language: Language) -> Result<Self, DomainError>;
    /// The containment root: qualified name `workspace`, display name `folder`.
    pub fn workspace(folder: Name) -> Self;
    /// For stores reading rows back. Keeps the stored id (skips N2 and N5) and skips N9
    /// (no language is stored). Still checks N3, N4 and N10.
    pub fn restore(id: NodeId, kind: NodeKind, name: Name, qualified_name: QualifiedName, scope: Scope, origin: Origin) -> Result<Self, DomainError>;

    pub fn id(&self) -> NodeId;
    pub fn kind(&self) -> &NodeKind;
    pub fn kind_name(&self) -> NodeKindName;
    pub fn name(&self) -> &Name;
    pub fn qualified_name(&self) -> &QualifiedName;
    pub fn scope(&self) -> &Scope;
    pub fn origin(&self) -> &Origin;
}
```

A declared node has ordinal `0`.

## Rules

None.

`Node::declared` taking a `DeclaredKind` with no `Binary` is how the type protects [N9](./node-data.md#rules) (Type): the binary's framework is always checked against its project's language, because the only constructor that builds a `Binary` is `Node::binary`. `DeclaredKind` has no `Workspace` either, so the root is built only by `Node::workspace`: its qualified name is fixed at `workspace`, so a second root with another id cannot be built. No test is written for it, since the mistake cannot compile.

The constructors check rules owned by other features:

| Rule | Owned by | Checked by |
|---|---|---|
| [N1](./names-and-paths.md#rules) | names-and-paths | The types of `name` and `qualified_name` |
| [N2](./node-identity.md#rules), [N5](./node-identity.md#rules) | node-identity | Every constructor but `Node::restore`, which computes the id |
| [N3](./scope-and-origin.md#rules) | scope-and-origin | `Node::parsed`, `Node::declared`, `Node::restore` |
| [N4](./scope-and-origin.md#rules) | scope-and-origin | `Node::parsed` and `Node::restore`. For `Node::declared`, the type of `DeclaredKind` keeps the code-kind part of N4 |
| [N8](./node-kinds.md#rules) | node-kinds | The type of `kind` |
| [N9](./node-data.md#rules) | node-data | `Node::parsed`, from `ParsedFrom::Source`, and `Node::binary`, from `project_language` |
| [N10](./node-data.md#rules) | node-data | `Node::parsed` and `Node::restore`. `Node::declared` has no role to check: `DeclaredKind` holds no `Member` data |

## Behaviour

- `Node::parsed` builds a node read from a file: a code node from a source file in a `Language`, or a `Stack`, `Service`, `ExternalService` or `Network` from a compose file. Its origin is `Parsed { path, span }`, and its ordinal is hashed into its id.
- `Node::declared` builds a node that exists because the configuration says so. Its origin is `Declared` and its ordinal is `0`. Its `kind` is a `DeclaredKind`, which has no `Binary`: a binary built here could skip the check of its framework against its project's language (N9), so the mistake does not compile. It has no code kind either, so a declared code node (N4) does not compile, and no role, so N10 cannot be broken. It has no `Workspace`: the root comes only from `Node::workspace`. The one rule `Node::declared` checks at runtime is N3.
- `Node::binary` builds a `Binary` node. Its scope is `Project(project)`, its qualified name is the binary's name, and its origin is `Declared`. It checks the framework in `data` against `project_language`, and does not store the language.
- `Node::workspace` builds the containment root. Its qualified name is always `workspace` and its display name is the folder name, so its id is `cf04ba99fe901113` whatever the folder is called. It cannot fail.
- `Node::restore` is for stores only. It keeps the `id` it is given, and does not compute or check it against the fields (N2, N5 skipped). It does not check a `Binary`'s framework or a code kind's language (N9 skipped), since a store holds no language. It still checks N3, N4 and N10, and it accepts a `Binary`. A store keeps no ordinal column.
- A rule broken by the input gives `DomainError::Rule` naming that rule. For example, `Node::declared` with a `Service` in a `Project` scope gives `Rule { rule: N3, .. }`.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| An input that breaks N3, N4, N9 or N10 (`Node::restore` checks N3, N4 and N10 only) | `DomainError::Rule { rule, message }` with that rule, as listed in the owning feature | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `restore_keeps_the_stored_id` | Unit | `Node::restore` with an `id` that differs from the one `Node::parsed` computes for the same fields returns a node whose `id()` is the id given |
| `restore_still_checks_n3` | Unit | `Node::restore` of a `Service` in a `Project` scope is refused with `Rule { rule: N3, .. }` |

The tests of the rules these constructors check are in the features that own the rules: [node-identity](./node-identity.md#success-criteria), [scope-and-origin](./scope-and-origin.md#success-criteria) and [node-data](./node-data.md#success-criteria).

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Timestamps on nodes and a copy of the source | Never | A node stores where its source is. The file record says whether a file changed |

## Open questions

None.
