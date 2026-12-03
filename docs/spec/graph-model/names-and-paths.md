# Feature: Names and paths

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G1`, `G10`
Depends on: [errors-and-rule-ids](./errors-and-rule-ids.md)

## Objective

This feature defines the text newtypes of the domain: a project's id, a stack's Compose name, a node's short and qualified names, a git commit and a path to a file. Each checks its own content when it is parsed, so a malformed value cannot be held anywhere else in the graph. When it is done, each of these types is built only through `parse`, refuses text of the wrong form with `DomainError::Malformed`, and `Name` and `QualifiedName` can never be empty.

## Interface

Small types that check their own content. Each is refused at build time when its content breaks the rule.

| Type | Holds | Rule |
|---|---|---|
| `ProjectId` | A project's id | Kebab-case: lowercase letters and digits, in groups joined by single hyphens |
| `ComposeName` | A stack's Compose name | Lowercase letters, digits, `-` and `_`; starts with a letter or digit |
| `RelPath` | A path to a file | Relative, uses `/`, not empty, no `.` segments. `..` segments are allowed only at the start |
| `Name` | A node's short name | Not empty |
| `QualifiedName` | A node's full name within its scope, or a FastAPI app's | Not empty |
| `CommitId` | A git commit | 40 lowercase hex characters |

```rust
// name.rs. Each: parse(&str) -> Result<Self, DomainError>, as_str(&self) -> &str, Display,
// and #[serde(try_from = "String", into = "String")], which also serialises it as a plain JSON string. No Deref, no From<String>.
pub struct ProjectId(String);       // kebab-case: [a-z0-9]+(-[a-z0-9]+)*
pub struct ComposeName(String);     // [a-z0-9][a-z0-9_-]*
pub struct Name(String);            // not empty (N1, L2)
pub struct QualifiedName(String);   // not empty (N1)
pub struct CommitId(String);        // 40 lowercase hex

// path.rs
#[derive(Debug, Clone, PartialEq, Eq, Hash, PartialOrd, Ord, serde::Serialize)]
#[serde(into = "String")]   // the `/`-separated text
pub struct RelPath(String);         // relative, '/', not empty, no '.' segments, '..' only at the start
impl RelPath {
    pub fn parse(s: &str) -> Result<Self, DomainError>;
    pub fn as_str(&self) -> &str;
    pub fn leaves_root(&self) -> bool;   // starts with '..'; refused under a Project scope (N3)
}
```

Where a `RelPath` starts from, and when a leading `..` is allowed, is set by the scope: see [scope-and-origin](./scope-and-origin.md). Refusing a `..` path under a `Project` scope is rule [N3](./scope-and-origin.md#rules).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| N1 | `name` and `qualified_name` are not empty | Type |

How the type keeps it:

| Rule | How the type keeps it |
|---|---|
| N1, L2 | `Name` and `QualifiedName` cannot be empty |

[L2](./flow-records.md#rules) is owned by flow-records. It holds because a binding's `name` is a `Name`.

## Behaviour

Each type is built by `parse`. Text of the wrong form gives `DomainError::Malformed`, naming the type's `ValueKind`. For example:

- `ProjectId::parse("Billing")` gives `Malformed { value: ProjectId, .. }`.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Text that is not kebab-case, given as a `ProjectId` | `DomainError::Malformed { value: ValueKind::ProjectId, input, reason }` | `n/a` |
| Text that is not a Compose name | `DomainError::Malformed { value: ValueKind::ComposeName, input, reason }` | `n/a` |
| An empty `Name` or `QualifiedName` | `DomainError::Malformed { value: ValueKind::Name, .. }` or `ValueKind::QualifiedName` | `n/a` |
| Text that is not 40 lowercase hex characters, given as a `CommitId` | `DomainError::Malformed { value: ValueKind::CommitId, input, reason }` | `n/a` |
| A path that is absolute, empty, uses `\`, has a `.` segment, or has `..` after the start | `DomainError::Malformed { value: ValueKind::RelPath, input, reason }` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `project_id_accepts_kebab_case` | Unit | `billing-api`, `a1`, `web-app-2` are accepted |
| `project_id_refuses_bad_hyphens_and_case` | Unit | `-a`, `a-`, `a--b`, `Billing` are `Malformed { value: ProjectId, .. }` |
| `compose_name_accepts_underscore` | Unit | `billing_api` and `0infra` are accepted. `_x` and `Infra` are refused |
| `name_refuses_empty` | Unit | `Name::parse("")` is `Malformed { value: Name, .. }` |
| `commit_id_needs_40_lower_hex` | Unit | 39 characters and upper case are refused |
| `rel_path_refuses_absolute_dot_backslash_empty` | Unit | `/a`, `a/./b`, `a\b` and the empty string are refused |
| `rel_path_allows_leading_parent_only` | Unit | `../shared/x.py` is accepted. `a/../b` is refused |

## Out of scope (deferred)

None.

## Open questions

None.
