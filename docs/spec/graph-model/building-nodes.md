# Feature: Building nodes

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G1`, `G2`, `G3`, `G4`, `G11`
Depends on: [node-identity](./node-identity.md), [node-kinds](./node-kinds.md), [scope-and-origin](./scope-and-origin.md), [node-data](./node-data.md)

## Objective

This feature defines `Node` and the only ways to build one: from a parsed file, from the configuration, as a binary of a project, or as the workspace root. Each constructor computes the id and checks every node rule that a single node can break, so a node that exists is a valid node. A node has no public field and no setter: a changed node is a new node, since its id depends on its fields. When it is done, `Node::parsed`, `Node::declared`, `Node::binary` and `Node::workspace` exist, each checks the rules listed below, and `Node::declared` refuses a `Binary`.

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
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Node { id: NodeId, kind: NodeKind, name: Name, qualified_name: QualifiedName, scope: Scope, origin: Origin }

pub struct ParsedNode {
    pub scope: Scope, pub path: RelPath, pub span: Span, pub kind: NodeKind,
    pub name: Name, pub qualified_name: QualifiedName, pub ordinal: u32,
}
pub struct DeclaredNode { pub scope: Scope, pub kind: NodeKind, pub name: Name, pub qualified_name: QualifiedName }
pub struct BinaryNode { pub project: ProjectId, pub name: Name, pub data: BinaryData }

impl Node {
    /// N2 to N5, N9, N10. A code kind needs `ParsedFrom::Source`; only Stack, Service,
    /// ExternalService and Network may come from `Compose`.
    pub fn parsed(input: ParsedNode, from: ParsedFrom) -> Result<Self, DomainError>;
    /// N3, N4, N10. Refuses `NodeKind::Binary`: a binary is built by `Node::binary`.
    pub fn declared(input: DeclaredNode) -> Result<Self, DomainError>;
    /// A binary needs its project's language to check its framework (N9).
    /// Scope is `Project(project)` and the qualified name is the binary's name.
    pub fn binary(input: BinaryNode, project_language: Language) -> Result<Self, DomainError>;
    /// The root node: qualified name `workspace`, display name `folder`.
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

The constructors check rules owned by other features:

| Rule | Owned by | Checked by |
|---|---|---|
| [N1](./names-and-paths.md#rules) | names-and-paths | The types of `name` and `qualified_name` |
| [N2](./node-identity.md#rules), [N5](./node-identity.md#rules) | node-identity | Every constructor but `Node::restore`, which computes the id |
| [N3](./scope-and-origin.md#rules), [N4](./scope-and-origin.md#rules) | scope-and-origin | `Node::parsed`, `Node::declared`, `Node::restore` |
| [N8](./node-kinds.md#rules) | node-kinds | The type of `kind` |
| [N9](./node-data.md#rules) | node-data | `Node::parsed`, from `ParsedFrom::Source`, and `Node::binary`, from `project_language` |
| [N10](./node-data.md#rules) | node-data | `Node::parsed`, `Node::declared`, `Node::restore` |

## Behaviour

- `Node::parsed` builds a node read from a file: a code node from a source file in a `Language`, or a `Stack`, `Service`, `ExternalService` or `Network` from a compose file. Its origin is `Parsed { path, span }`, and its ordinal is hashed into its id.
- `Node::declared` builds a node that exists because the configuration says so. Its origin is `Declared` and its ordinal is `0`. It refuses `NodeKind::Binary`, whose framework could then not be checked against its project's language.
- `Node::binary` builds a `Binary` node. Its scope is `Project(project)`, its qualified name is the binary's name, and its origin is `Declared`. It checks the framework in `data` against `project_language`, and does not store the language.
- `Node::workspace` builds the root. Its qualified name is always `workspace` and its display name is the folder name, so its id is `cf04ba99fe901113` whatever the folder is called. It cannot fail.
- `Node::restore` is for stores only. It keeps the `id` it is given, and does not compute or check it against the fields (N2, N5 skipped). It does not check a `Binary`'s framework or a code kind's language (N9 skipped), since a store holds no language. It still checks N3, N4 and N10, and it accepts a `Binary`. A store keeps no ordinal column.
- A rule broken by the input gives `DomainError::Rule` naming that rule. For example, `Node::declared` with a `Service` in a `Project` scope gives `Rule { rule: N3, .. }`.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| `Node::declared` given `NodeKind::Binary` | `DomainError::Rule`, whose message names `Node::binary` | `n/a` |
| An input that breaks N3, N4, N9 or N10 (`Node::restore` checks N3, N4 and N10 only) | `DomainError::Rule { rule, message }` with that rule, as listed in the owning feature | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `declared_refuses_binary` | Unit | `Node::declared` with `NodeKind::Binary` is refused, naming `Node::binary` in the message |
| `restore_keeps_the_stored_id` | Unit | `Node::restore` with an `id` that differs from the one `Node::parsed` computes for the same fields returns a node whose `id()` is the id given |
| `restore_still_checks_n3` | Unit | `Node::restore` of a `Service` in a `Project` scope is refused with `Rule { rule: N3, .. }` |

The tests of the rules these constructors check are in the features that own the rules: [node-identity](./node-identity.md#success-criteria), [scope-and-origin](./scope-and-origin.md#success-criteria) and [node-data](./node-data.md#success-criteria).

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Timestamps on nodes and a copy of the source | Never | A node stores where its source is. The file record says whether a file changed |

## Open questions

| Question | Blocks |
|---|---|
| How is `Node::declared` stopped from building a `NodeKind::Binary`, which would skip N9's check of the framework against the project's language? Options: (1) a runtime `Err` naming N9; (2) a runtime `Err` with a new rule N12; (3) a `DeclaredKind` enum without `Binary`, so the mistake cannot compile. To be decided with the code in front of the owner | `declared_refuses_binary` |
