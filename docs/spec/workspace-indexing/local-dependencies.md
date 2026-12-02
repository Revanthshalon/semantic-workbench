# Feature: Local dependencies

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `W3`, `W9` (`DependencyPathNotAProject`)
Depends on: [pyproject-manifest](./pyproject-manifest.md)

## Objective

A local dependency is one project using another project's code. Most are found in the manifests; a few, such as code loaded through a plugin, only a person knows and declares under `dependencies.local`. This feature merges the two into one `DependsOn` edge per pair, with the declared one winning, and warns about a manifest path that leads to no listed project. When it is done, Acme Shop gives exactly two `DependsOn` edges, billing and ledger to `shared-api`, both from the manifest, and no warning.

## Interface

```rust
// src/use_cases/index/dependencies.rs

/// One local dependency, before it becomes a `DependsOn` edge.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ResolvedDependency {
    pub from: ProjectId,
    pub to: ProjectId,
    pub scope: DependencyScope,
    /// `Manifest`, or `Declared { note }` with the configuration's note.
    pub provenance: Provenance,
}

/// `manifests` holds the manifest of each project that has one. `project_dirs` holds each
/// project's folder, as the configuration resolves it.
pub fn resolve_dependencies(
    config: &Config,
    project_dirs: &BTreeMap<ProjectId, PathBuf>,
    manifests: &BTreeMap<ProjectId, Manifest>,
) -> (Vec<ResolvedDependency>, Vec<LayerWarning>);
```

`Config` is the validated configuration of [validated-model](../configuration/validated-model.md). Its local dependencies, with `project`, `scope` (default `build`) and `note`, and the `discover` flag (default `true`), are defined in [local-dependencies of configuration](../configuration/local-dependencies.md).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WD1 | When `discover` is true, a manifest local path that names the folder of a listed project gives a dependency to that project, with the manifest's scope and provenance `Manifest`. The path is resolved from the folder of the project whose manifest holds it | Indexer |
| WD2 | Each entry of `dependencies.local` gives a dependency to its `project`, with its `scope` and provenance `Declared { note }` | Indexer |
| WD3 | When the manifest and the configuration both name a pair, there is one dependency: the declared one, with its scope and note. This keeps [E7](../graph-model/graph-validation.md#edge-rules) | Indexer |
| WD4 | A manifest local path that names no listed project's folder gives no dependency and a `DependencyPathNotAProject` warning whose subject is the project whose manifest names it | Indexer |
| WD5 | When `discover` is false, the manifest's local paths are not read: they give no dependency and no warning. Only `dependencies.local` counts | Indexer |

Each `ResolvedDependency` becomes one `DependsOn { scope }` edge from the `from` project to the `to` project, with its provenance. That mapping is built by [workspace-layer](./workspace-layer.md), and the tests below run through it.

## Behaviour

**Acme Shop.** Billing's uv manifest and ledger's poetry manifest each name `../shared-api`. From `../billing-api` and `../ledger-api`, that is the folder of `shared-api`. The result is two dependencies, `billing-api` to `shared-api` and `ledger-api` to `shared-api`, both `Build` with `Manifest`. No project declares one. No warning.

**Declared wins.** Billing also declares `{project: shared-api, scope: dev, note: "plugins"}`. There is still one dependency from billing to `shared-api`, with `Dev` and `Declared { note: Some("plugins") }` (WD3).

**A path that is no project.** A manifest path `../vendored-lib` with no listed project there gives no dependency and one `DependencyPathNotAProject` with `Subject::Project(billing-api)` (WD4).

**Discovery off.** With `discover: false` on billing, billing's manifest path gives nothing, and billing has a dependency only if it declares one (WD5).

**A TypeScript project.** No manifest is read in Release 1 ([WM1](./pyproject-manifest.md#rules)), so `web-app` has a dependency only if it declares one.

## Errors

None. A declared dependency on an unknown project, or on the project itself, is refused by `configuration` before this feature runs.

| Warning | Subject | Message |
|---|---|---|
| `DependencyPathNotAProject` (WD4) | the project whose manifest names the path | `local path "<path>" in the manifest of project "<project>" is not a listed project: add it to "projects"` |

`<path>` is the path as the manifest writes it. For example: `local path "../vendored-lib" in the manifest of project "billing-api" is not a listed project: add it to "projects"`. A warning prints as `warning: <message>` plus ` (<subject location>)`.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `acme_gives_two_manifest_dependencies` | Unit | `billing-api` and `ledger-api` to `shared-api`, `Build`, `Manifest`; no warning |
| `rule_wd2_declared_dependency_is_declared` | Unit | A declared dependency gives provenance `Declared` with its note and scope |
| `rule_wd3_declared_dependency_wins_over_discovered` | Unit | One dependency for the pair, `Declared`, with the declared scope and note |
| `rule_wd4_dependency_path_that_is_no_project_warns` | Unit | No dependency, one `DependencyPathNotAProject` whose subject is the project and whose message is exactly `local path "../vendored-lib" in the manifest of project "billing-api" is not a listed project: add it to "projects"` |
| `rule_wd5_discover_false_uses_only_declared` | Unit | No `Manifest` dependency and no warning |
| `acme_depends_on_edges` | Unit | Through `build_workspace_layer`: two `DependsOn` edges with `scope: Build` and `Manifest` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| A runtime scope for local dependencies (`C11`) | Later | Not designed |

## Open questions

| Question | Blocks |
|---|---|
| How a manifest path is compared with a project's folder: lexically after removing `.` and `..`, or after following symlinks | WD1, WD4 |
| What a manifest path that leads to the project's own folder gives: nothing, or `DependencyPathNotAProject` | WD1 |
