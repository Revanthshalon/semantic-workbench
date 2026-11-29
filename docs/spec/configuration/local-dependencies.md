# Feature: Local dependencies

Status: draft
Module: [`configuration`](./README.md)
Capabilities: `C6`
Depends on: [project-list](./project-list.md)

## Objective

A local dependency is one project using another project's code. Most are read from the dependency manager's files, so the configuration usually says nothing about them. This feature defines the `dependencies` block of a project: whether discovery is on, and the dependencies declared by hand when no manifest shows them, such as code loaded through a plugin mechanism. When it is done, `Dependencies` and `LocalDependency` exist, with discovery on and scope `build` by default.

## Interface

**YAML fields** of `projects[].dependencies`.

| Field | Default | Meaning |
|---|---|---|
| `discover` | `true` | Read local dependencies from the dependency manager's files |
| `local` | none | Extra local dependencies, written by hand |
| `local[].project` | | Required. The id of another project, never this one ([CF6](./cross-references.md#rules)) |
| `local[].scope` | `build` | `build` or `dev` |
| `local[].note` | none | Free text |

```rust
// raw.rs
#[derive(Debug, Clone, PartialEq, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RawDependencies {
    pub discover: Option<bool>,
    #[serde(default)] pub local: Vec<RawLocalDependency>,
}
#[derive(Debug, Clone, PartialEq, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RawLocalDependency {
    pub project: String,
    pub scope: Option<String>,
    pub note: Option<String>,
}

// model.rs
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Dependencies {
    pub discover: bool,                  // true by default
    pub local: Vec<LocalDependency>,
}
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct LocalDependency {
    pub project: ProjectId,
    pub scope: DependencyScope,          // DependencyScope::Build by default
    pub note: Option<String>,
}
```

`DependencyScope` is the domain enum of [edge-kinds](../graph-model/edge-kinds.md): `Build` or `Dev`. A project with no `dependencies` block has `Dependencies { discover: true, local: vec![] }`.

## Rules

None. That every `local[].project` exists and is not the project itself is [CF6](./cross-references.md#rules).

## Behaviour

**Acme Shop writes none.** Both APIs depend on `shared-api`, and the indexer reads that from each project's `pyproject.toml`. Every Acme project has `discover: true` and no `local`.

**Declared by hand.** The sample's `billing-api` declares `{project: shared-api, scope: build, note: imported only through a plugin loader}`.

**Discovery off.** The sample's `web-app` writes `discover: false`: only what is under `local` is used.

**Defaults.** A `local` entry with no `scope` has `DependencyScope::Build`. `scope: dev` gives `Dev`.

**When both sources name the same pair.** There is one dependency, and the configuration's `scope` and `note` win. A discovered path that is not a listed project gives a warning and no dependency. Both are kept by [`workspace-indexing`](../workspace-indexing/local-dependencies.md) and rule [E7](../graph-model/graph-validation.md#rules).

## Errors

None. The errors of a dependency's project are those of [CF6](./cross-references.md#errors).

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `dependencies_default_to_discovery_and_nothing_declared` | Unit | A project with no `dependencies` block has `discover: true` and `local` empty |
| `local_dependency_scope_defaults_to_build` | Unit | `{project: shared-api}` gives `scope: DependencyScope::Build` and `note: None` |
| `dev_scope_is_read` | Unit | `{project: shared-api, scope: dev}` gives `DependencyScope::Dev` |
| `discover_false_is_kept` | Unit | The sample's `web-app` has `discover: false` |
| `declared_dependency_keeps_its_note` | Unit | The sample's `billing-api` has one local dependency on `shared-api`, scope `Build`, note `imported only through a plugin loader` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| `scope: runtime` (`C11`) | Later | Decided, not designed |
| Reading dependencies from the manifests, and merging them with the declared ones | `workspace-indexing` | [local-dependencies](../workspace-indexing/local-dependencies.md) |

## Open questions

| Question | Blocks |
|---|---|
| An out-of-list value or a malformed path in `scope`, such as `runtime` before `C11`: the owner decision in [validated-model](./validated-model.md#open-questions) | validated-model |
| Two `local` entries naming the same project in one project: is that a problem, and of which rule? | local-dependencies |
