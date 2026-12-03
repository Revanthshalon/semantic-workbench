# Feature: Node kinds

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G2`, `G3`, `G11`
Depends on: [node-data](./node-data.md)

## Objective

This feature defines the 33 node kinds, the data each kind holds, and the frozen storage name of each kind. The data is part of the kind, as an edge's is, so a kind can never carry another kind's fields. The storage name is hashed into every node id, so it never changes. When it is done, `NodeKind` holds each kind with its own data, `NodeKindName` names the 33 kinds with their frozen `as_str` values, and 24 kinds are code kinds and 9 workspace kinds.

## Interface

Node kinds:

| Group | Kinds |
|---|---|
| Code (24) | `File`, `Module`, `Class`, `Struct`, `Interface`, `Trait`, `Protocol`, `Function`, `Method`, `Property`, `Field`, `Variable`, `Constant`, `Enum`, `EnumMember`, `TypeAlias`, `Namespace`, `Parameter`, `Import`, `Export`, `Route`, `Component`, `Union`, `Command` |
| Workspace (9) | `Workspace`, `Project`, `Binary`, `Stack`, `Service`, `ExternalService`, `Network`, `Topic`, `Queue` |

`NodeKindName::as_str` is the storage name of the kind. It is hashed into every node id, so it never changes. Nineteen of these values appear in `graph.json`. The other fourteen (`module`, `struct`, `interface`, `trait`, `protocol`, `property`, `enum`, `enum_member`, `type_alias`, `namespace`, `export`, `component`, `union`, `queue`) follow the same snake-case rule (storage-model.md, "How a value is written"; SCHEMA.md) and are fixed here:

| Variant | `as_str` | Variant | `as_str` | Variant | `as_str` |
|---|---|---|---|---|---|
| `File` | `file` | `Property` | `property` | `Route` | `route` |
| `Module` | `module` | `Field` | `field` | `Component` | `component` |
| `Class` | `class` | `Variable` | `variable` | `Union` | `union` |
| `Struct` | `struct` | `Constant` | `constant` | `Command` | `command` |
| `Interface` | `interface` | `Enum` | `enum` | `Workspace` | `workspace` |
| `Trait` | `trait` | `EnumMember` | `enum_member` | `Project` | `project` |
| `Protocol` | `protocol` | `TypeAlias` | `type_alias` | `Binary` | `binary` |
| `Function` | `function` | `Namespace` | `namespace` | `Stack` | `stack` |
| `Method` | `method` | `Parameter` | `parameter` | `Service` | `service` |
| | | `Import` | `import` | `ExternalService` | `external_service` |
| | | `Export` | `export` | `Network` | `network` |
| | | | | `Topic` | `topic` |
| | | | | `Queue` | `queue` |

How the node id hashes this name is defined in [node-identity](./node-identity.md).

### The data of each kind

The data is part of the kind, as an edge's is, so a kind can never carry another kind's fields. Each `NodeKind` variant holds its data, such as `NodeKind::Function(Callable)`, and a kind without data is a variant with nothing in it, such as `NodeKind::Network`.

| Kinds | Data |
|---|---|
| `Project` | `ProjectData { language }`: the project's main language, from the configuration |
| `Binary` | `BinaryData { framework, framework_source }` |
| `Service`, `ExternalService` | `ServiceData`, built by `ServiceData::new(hosts, aliases)`: the `container_name`, and the aliases per network (N11) |
| `Workspace`, `Stack`, `Network`, `Topic`, `Queue` | none |
| `Function`, `Method`, `Property` | `Callable { doc, signature, visibility, is_async, is_static, is_abstract, is_exported, decorators, type_parameters, return_type, role }` |
| `Class`, `Struct`, `Interface`, `Trait`, `Protocol`, `Enum`, `Union`, `TypeAlias`, `Component` | `TypeDecl { doc, signature, visibility, is_abstract, is_exported, decorators, type_parameters, role }` |
| `Field`, `Variable`, `Constant` | `Member { visibility, is_static, is_exported, declared_type, default, role }` |
| `Parameter` | A `Member`, and `source` beside it |
| `Route` | `RouteData { method, path, status_code, tags }` |
| `Command` | `CommandData { program, path, help, options }` |
| `File`, `Module`, `Namespace` | `Doc { doc }` |
| `EnumMember`, `Import`, `Export` | none |

The data types and their fields are defined in [node-data](./node-data.md).

```rust
// node/kind.rs
/// A node's kind, holding the kind's own data (rule N8 by type).
#[derive(Debug, Clone, PartialEq, Eq)]   // not serialised itself: `Node` writes `kind` (the `NodeKindName`) and `data` (the variant's data)
pub enum NodeKind {
    // code
    File(Doc), Module(Doc), Namespace(Doc),
    Class(TypeDecl), Struct(TypeDecl), Interface(TypeDecl), Trait(TypeDecl), Protocol(TypeDecl),
    Enum(TypeDecl), Union(TypeDecl), TypeAlias(TypeDecl), Component(TypeDecl),
    Function(Callable), Method(Callable), Property(Callable),
    Field(Member), Variable(Member), Constant(Member),
    Parameter { member: Member, source: Option<ParamSource> },
    Route(RouteData), Command(CommandData),
    EnumMember, Import, Export,
    // workspace
    Workspace, Project(ProjectData), Binary(BinaryData), Stack,
    Service(ServiceData), ExternalService(ServiceData), Network, Topic, Queue,
}
impl NodeKind {
    pub fn name(&self) -> NodeKindName;   // one exhaustive match
}

/// The same 33 kinds without data: for ids, filters, storage and rule tables.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord, serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum NodeKindName { File, Module, /* ... one per NodeKind variant ... */ Queue }
impl NodeKindName {
    pub const ALL: [NodeKindName; 33];
    pub fn as_str(self) -> &'static str;  // "function", "external_service". Hashed into ids: never change one
    pub fn is_code(self) -> bool;
    pub fn is_workspace(self) -> bool;
}
```

`Parameter` holds `source` beside its `Member`, so a field or a variable can never have one. clippy's `large_enum_variant` decides which variants hold a `Box`. A variant that is boxed is boxed in `NodeKind` only. The data types stay unboxed.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| N8 | The data suits the kind, as in the node data table | Type |

How the type keeps it:

| Rule | How the type keeps it |
|---|---|
| N8 | The data is inside the `NodeKind` variant, so no other data can be there. `source` is held by `Parameter` beside its `Member`, so no other member kind can have one |

## Behaviour

`NodeKind::name` maps a kind with its data to its `NodeKindName` in one exhaustive match. `NodeKindName::ALL` holds the 33 names. `is_code` is true for the 24 code kinds and `is_workspace` for the 9 workspace kinds, and never both. N8 has no check and no test, since a kind with another kind's data cannot be written.

## Errors

None.

## Success criteria

`kind_names_are_frozen` also checks the 29 `EdgeKindName` values of [edge-kinds](./edge-kinds.md), so it is complete once that feature exists.

| Test | Level | Asserts |
|---|---|---|
| `every_kind_has_one_name` | Unit | Mapping `NodeKindName::ALL` back through `as_str` gives 33 distinct names |
| `kind_names_are_frozen` | Unit | `as_str` of every one of the 33 `NodeKindName` values and the 29 `EdgeKindName` values equals the tables under [node-kinds](#interface) and [edge-kinds](./edge-kinds.md#interface), among them `function`, `external_service`, `type_alias` and `depends_on`. A change breaks every stored id |
| `code_and_workspace_split_24_9` | Unit | `is_code` is true for 24 names and `is_workspace` for 9, and never both |

## Out of scope (deferred)

None.

## Open questions

None.
