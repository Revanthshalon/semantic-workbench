# Feature: Scope and origin

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G1`, `G4`
Depends on: [names-and-paths](./names-and-paths.md), [positions-and-templates](./positions-and-templates.md), [shared-enums](./shared-enums.md), [node-kinds](./node-kinds.md)

## Objective

This feature defines what a node belongs to, its scope, and where it came from, its origin. The scope is part of the node's id, so two nodes that differ only in scope have different ids. The origin says whether a node was read from a file or exists because the configuration says so. When it is done, `Scope`, `Origin` and `ParsedFrom` exist, and this feature defines N3, a scope that suits the kind, and N4, an origin that suits the kind; [building-nodes](./building-nodes.md) checks them.

## Interface

### Scope

What a node belongs to. The scope is part of the node's id.

| Scope | Carries | Nodes that have it |
|---|---|---|
| `Workspace` | nothing | The `Workspace` node, every `Project`, every `Stack`, a `Network` whose real name is known |
| `Project` | a `ProjectId` | The project's `Binary` nodes, its `File` nodes and all code nodes |
| `Stack` | a `ComposeName` | The stack's `Service` and `ExternalService` nodes, their `Topic` and `Queue` nodes, a `Network` whose real name is unknown |

A `RelPath` on a node or an edge starts from the scope's folder: the project's root for a `Project` scope, the workspace root for the other two. Only a path that starts from the workspace root may begin with `..`.

| Enum | Storage names, in variant order |
|---|---|
| `Scope` type | `workspace`, `project`, `stack` |

### Origin

Where a node came from. It is one of two things.

| Origin | Carries | Used for |
|---|---|---|
| `Parsed` | A `RelPath` and a `Span` | A node read from a file: code, and whatever a compose file states |
| `Declared` | nothing | A node that exists because the configuration says so |

A `Stack` is `Parsed` from its first compose file when its Compose name is read from that file or from the file's folder, and `Declared` when the configuration gives the name. A network that no file entry states, such as `billing-api_default`, is `Declared`.

```rust
// node/mod.rs
#[derive(Debug, Clone, PartialEq, Eq, Hash)]   // `serde::Serialize` by hand: {"type": "workspace", "name": null}, {"type": "project", "name": "billing-api"}, {"type": "stack", "name": "ledger"}
pub enum Scope { Workspace, Project(ProjectId), Stack(ComposeName) }
#[derive(Debug, Clone, PartialEq, Eq)]   // `serde::Serialize` by hand: {"type": "parsed", "path": .., "span": ..} or {"type": "declared"}
pub enum Origin { Parsed { path: RelPath, span: Span }, Declared }

/// What read a parsed node: a source file in a language, or a compose file.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ParsedFrom { Source(Language), Compose }
```

N3 is checked by `Node::parsed`, `Node::declared` and `Node::restore`, and N4 by `Node::parsed` and `Node::restore`, defined in [building-nodes](./building-nodes.md). `Node::declared` takes a `DeclaredKind` that has no code kind, so the type keeps the code-kind part of N4.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| N3 | The scope suits the kind, as in the Scope table | Build |
| N4 | A code node is always `Parsed`. `Workspace`, `Project`, `Binary`, `Topic` and `Queue` are always `Declared`. The other workspace kinds may be either | Build |

How the node constructors check them:

| Rule | Refuses |
|---|---|
| N3 | Any scope the Scope table does not give the kind. A `..` path under a `Project` scope too |
| N4 | A declared code node (`Node::declared` cannot be given one; `Node::restore` can). A parsed `Workspace`, `Project`, `Binary`, `Topic` or `Queue`. A code kind from `ParsedFrom::Compose`, a workspace kind from `ParsedFrom::Source`. Only `Stack`, `Service`, `ExternalService` and `Network` may come from `Compose` |

## Behaviour

- `Node::declared` with a `Service` in a `Project` scope gives `Rule { rule: N3, .. }`, whose text starts with `rule N3:`.
- A `File` node at `../x.py` in a `Project` scope is refused with N3, since `RelPath::leaves_root` is true and only a path from the workspace root may begin with `..`.
- A `Service` in a `Stack` scope is accepted.
- A declared `Function` is refused with N4. A parsed `Topic` is refused with N4. A `Class` with `ParsedFrom::Compose` is refused with N4.
- A parsed `Service` with `ParsedFrom::Compose` is accepted, and so is a declared `Topic`.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A scope that does not suit the kind, or a `..` path under a `Project` scope | `DomainError::Rule { rule: RuleId::N3, message }`, printed as `rule N3: <message>` | `n/a` |
| An origin, or a `ParsedFrom`, that does not suit the kind | `DomainError::Rule { rule: RuleId::N4, message }`, printed as `rule N4: <message>` | `n/a` |

## Success criteria

These tests build nodes through the constructors of [building-nodes](./building-nodes.md), which check N3 and N4.

| Test | Level | Asserts |
|---|---|---|
| `rule_n3_refuses_service_in_project_scope` | Unit | `DomainError::Rule { rule: N3, .. }` |
| `rule_n3_refuses_parent_path_in_project_scope` | Unit | A file node at `../x.py` in a project scope is refused with N3 |
| `rule_n3_accepts_service_in_stack_scope` | Unit | A `Service` in a `Stack` scope is accepted |
| `rule_n4_refuses_declared_code_node` | Unit | `Node::restore` of a `Function` with origin `Declared` is refused with N4. `Node::declared` cannot be given a code kind, because `DeclaredKind` has none |
| `rule_n4_refuses_parsed_topic` | Unit | A parsed `Topic` is refused with N4 |
| `rule_n4_refuses_code_kind_from_compose` | Unit | A `Class` with `ParsedFrom::Compose` is refused with N4 |
| `rule_n4_accepts_parsed_service_from_compose` | Unit | A parsed `Service` with `ParsedFrom::Compose` is accepted, and so is a declared `Topic` |

## Out of scope (deferred)

None.

## Open questions

None.
