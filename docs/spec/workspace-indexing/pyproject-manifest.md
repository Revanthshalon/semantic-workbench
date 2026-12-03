# Feature: Python manifest

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `W2`, `W15` (scripts)
Depends on: none

## Objective

A Python project's `pyproject.toml` says which other projects it uses through path dependencies, which names it is imported by, and which scripts it installs. This feature reads that file for uv and poetry projects into a `Manifest`. [local-dependencies](./local-dependencies.md) turns its paths into `DependsOn` edges, [service-command-line](./service-command-line.md) uses its scripts to understand a command line such as `ledger-consumer run`, and `code-indexing` uses its import names to resolve imports across projects. When it is done, `read_pyproject` gives the local paths with their scope, the scripts and the import names of any uv or poetry manifest, and refuses text that is not TOML.

## Interface

```rust
// src/adapters/driven/parse/manifest/pyproject.rs

/// What a project's `pyproject.toml` says that the graph uses.
#[derive(Debug, Clone, PartialEq, Eq, Default)]
pub struct Manifest {
    /// Each path dependency, as written, relative to the project folder, with its scope.
    pub local_paths: Vec<(PathBuf, DependencyScope)>,
    /// The names other projects import this one by.
    pub import_names: Vec<String>,
    /// Each installed script: its name, and the `module:function` it runs, as written.
    pub scripts: BTreeMap<String, String>,
}

/// Why a manifest could not be read.
#[derive(Debug, Clone, PartialEq, Eq)]   // and `Display`, `Error`: text under Errors
pub enum ManifestError {
    /// The text is not valid TOML. `message` is the TOML reader's message.
    Syntax { message: String },
}

/// Reads a manifest. `packages_on_disk` are the folders with an `__init__.py` directly
/// under `src/` or the project root, found by the caller.
pub fn read_pyproject(text: &str, manager: DependencyManager, packages_on_disk: &[String])
    -> Result<Manifest, ManifestError>;
```

`DependencyManager` and `DependencyScope` are the domain's ([shared-enums](../graph-model/shared-enums.md), [edge-kinds](../graph-model/edge-kinds.md)). The use case finds `packages_on_disk` through the `Files` port and wraps a `ManifestError` with the file's path ([index-workspace-layer](./index-workspace-layer.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WM1 | The manifest of a project whose `dependency_manager` is `uv` or `poetry` is the `pyproject.toml` in the project's root folder. No other file is read for it. A TypeScript project's manifest is not read in Release 1 | Indexer |
| WM2 | For uv, a local path is each entry of `[tool.uv.sources]` that has a `path` key. Its scope is `Dev` when the dependency is listed in uv's `dev-dependencies`, else `Build` | Indexer |
| WM3 | For poetry, a local path is each dependency with a `path` key under `[tool.poetry.dependencies]`, with scope `Build`, and under `[tool.poetry.group.<group>.dependencies]`, with scope `Dev` for a dev group | Indexer |
| WM4 | A dependency with no `path` key, such as `requests = "^2"`, gives no local path | Indexer |
| WM5 | The scripts are the entries of `[project.scripts]`, and for poetry also of `[tool.poetry.scripts]`: each name with the `module:function` text it points to, as written | Indexer |
| WM6 | The import names come from the first of these sources that gives any: the packages the manifest declares, such as poetry's `packages = [{ include = "shared_api" }]`; then `packages_on_disk`; then the project's name with each `-` turned into `_` | Indexer |
| WM7 | A project's `import_names` in the configuration, when given, replace the manifest's | Indexer |

## Behaviour

**Billing (uv).** A manifest with

```toml
[project]
name = "billing-api"
[tool.uv.sources]
shared-api = { path = "../shared-api" }
```

gives `local_paths == [("../shared-api", Build)]` (WM2). With `src/billing/__init__.py` on disk and no declared packages, `import_names == ["billing"]` (WM6).

**Ledger (poetry).** `[tool.poetry.dependencies]` with `shared-api = { path = "../shared-api" }` gives the same path with `Build` (WM3). `[tool.poetry.scripts]` with `ledger-consumer = "ledger.consumer:main"` gives `scripts["ledger-consumer"] == "ledger.consumer:main"` (WM5).

**Dev scope.** A path dependency under `[tool.poetry.group.dev.dependencies]` has `Dev` (WM3).

**Import names.** `packages = [{ include = "shared_api" }]` gives `shared_api`, whatever is on disk. With no declared packages and `packages_on_disk == ["shared_api"]`, it gives `shared_api`. With neither, a project named `acme-tools` gives `acme_tools` (WM6).

**Broken TOML.** `read_pyproject("[project", ..)` gives `ManifestError::Syntax`. The use case turns it into an error that names the file, and the index stops before anything is written. It is not a warning.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The text is not valid TOML | `ManifestError::Syntax { message }`, text below | `n/a` |

| Error | Text |
|---|---|
| `ManifestError::Syntax { message }` | `not valid TOML: <message>`, with `<message>` the TOML reader's text |
| `IndexError::Manifest { path, error }` | `cannot read "<path>": <error text>`, such as `cannot read "../billing-api/pyproject.toml": not valid TOML: <message>` ([index-workspace-layer](./index-workspace-layer.md#errors)) |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `uv_path_source_is_a_local_dependency` | Unit | `shared-api = { path = "../shared-api" }` under `[tool.uv.sources]` gives one path, `../shared-api`, scope `Build` |
| `uv_dev_dependency_has_dev_scope` | Unit | The same source, listed in `[tool.uv] dev-dependencies`, has scope `Dev` |
| `poetry_path_dependency_is_a_local_dependency` | Unit | The poetry form gives the same path and scope |
| `poetry_dev_group_has_dev_scope` | Unit | A path dependency under `[tool.poetry.group.dev.dependencies]` has scope `Dev` |
| `registry_dependency_is_ignored` | Unit | `requests = "^2"` gives no path |
| `scripts_are_read` | Unit | `[project.scripts]` `ledger-consumer = "ledger.consumer:main"` gives that entry; `[tool.poetry.scripts]` the same |
| `import_name_comes_from_declared_packages` | Unit | `packages = [{ include = "shared_api" }]` gives `shared_api` |
| `import_name_falls_back_to_the_disk_then_the_name` | Unit | With no declared packages, `packages_on_disk` wins; with neither, `acme-tools` gives `acme_tools` |
| `configured_import_names_win` | Unit | A configured `import_names: [shared]` replaces `shared_api` from the manifest |
| `broken_toml_is_an_error` | Unit | `ManifestError::Syntax` |
| `manifest_error_text` | Unit | `ManifestError::Syntax { message: "bad" }` prints exactly `not valid TOML: bad` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| npm, pnpm, yarn and bun manifests (`W10`) | R2 | Release 1 reads Python manifests only |

## Open questions

| Question | Blocks |
|---|---|
| Which poetry groups are dev groups: only `dev`, or every group other than the main dependencies? Is the older `[tool.poetry.dev-dependencies]` read too? | WM3 |
| Does a uv dependency listed under `[dependency-groups]` (PEP 735) have scope `Dev`, as one in `[tool.uv] dev-dependencies` does? | WM2 |
| Which keys count as "the packages the manifest declares" for a uv project, which has no `packages` key of poetry's form? | WM6 |
| Which name is "the project's name": `[project].name`, else `[tool.poetry].name`? | WM6 |
| What happens when a uv or poetry project has no `pyproject.toml`: an empty manifest, a warning, or an error? | WM1 |
| When the same path appears with two scopes, such as in the main dependencies and a dev group, which scope is kept? | WM2, WM3 |
