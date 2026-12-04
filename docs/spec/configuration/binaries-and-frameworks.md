# Feature: Binaries and frameworks

Status: draft
Module: [`configuration`](./README.md)
Capabilities: `C5`, `C14`
Depends on: [project-list](./project-list.md)

## Objective

A binary is one runnable entry point inside a project. Binaries are always written by hand, never detected, so that a service or a link can name the exact one, such as billing's `api` and `worker`. A binary may also name its framework and its app, for the cases where neither the compose command nor the entry file can tell. When it is done, `Binary` and `AppRef` exist, and `validate` refuses a dependency manager or a framework that does not suit the project's language, and an `app` that is misplaced or not of the form `module:attribute`.

## Interface

**YAML fields** of each entry of `projects[].binaries`.

| Field | Required | Meaning |
|---|---|---|
| `name` | yes | Unique within the project ([CF7](./cross-references.md#rules)) |
| `entry` | yes | The file the binary starts at, relative to the project. The file must exist ([CF19](./README.md#rule-ids), checked by `workspace-indexing`) |
| `framework` | no | What the binary is built on. For `python`: `fastapi` or `vanilla`. For `typescript`: `angular` or `vanilla`. Absent: read from the files |
| `app` | no | With `fastapi` only. The app, written `module:attribute` as uvicorn writes it, such as `billing.app:create_app`. It names an app object, or a function that returns one |

```rust
// raw.rs
#[derive(Debug, Clone, PartialEq, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RawBinary {
    pub name: String,
    pub entry: String,
    pub framework: Option<String>,
    pub app: Option<String>,
}

// model.rs
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Binary {
    pub name: String,
    pub entry: RelPath,                      // relative to the project; a leading `..` is refused by [N3](../graph-model/scope-and-origin.md#rules) when its `File` node is built
    pub framework: Option<FrameworkName>,    // None: read from the files. `vanilla` in YAML is FrameworkName::Vanilla
    pub app: Option<AppRef>,                 // only with FrameworkName::Fastapi
}

/// An app as uvicorn names it: `module:attribute`, such as `billing.app:create_app`.
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct AppRef { module: String, attribute: String }
impl AppRef {
    pub fn parse(input: &str) -> Result<Self, &'static str>;   // the reason, reported under CF5
    pub fn module(&self) -> &str;       // "billing.app"
    pub fn attribute(&self) -> &str;    // "create_app"
}
impl fmt::Display for AppRef { /* module:attribute */ }
```

`FrameworkName` is the domain enum of [node-data](../graph-model/node-data.md): `Vanilla`, `Fastapi`, `Angular`, with the storage names `vanilla`, `fastapi` and `angular`. `RelPath` is from [names-and-paths](../graph-model/names-and-paths.md).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CF5 | `dependency_manager` suits `language`: `poetry` or `uv` with `python`; `npm`, `pnpm`, `yarn` or `bun` with `typescript`. A binary's `framework` suits its project's `language`: `fastapi` with `python`, `angular` with `typescript`, `vanilla` with either. `app` appears only on a binary whose `framework` is `fastapi`, and has the form `module:attribute` | Build |

## Behaviour

**Acme Shop.** Five binaries. `billing-api` has `api` (entry `src/billing/api.py`) and `worker` (entry `src/billing/worker.py`). `ledger-api` has `api` (entry `src/ledger/api.py`) and `consumer` (entry `src/ledger/consumer.py`). `web-app` has `admin` (entry `projects/admin/src/main.ts`, `framework: angular`). No Python binary names a framework: billing's and ledger's `api` are found to be FastAPI from their Dockerfiles, and the worker and the consumer are plain binaries. So their `framework` is `None`.

**An app factory.** The sample's billing `api` writes `framework: fastapi` and `app: billing.app:create_app`: `framework` is `Some(Fastapi)`, and `app` has module `billing.app` and attribute `create_app`.

**`vanilla`.** `framework: vanilla` gives `Some(FrameworkName::Vanilla)`: decided, with no framework. That differs from an absent `framework`, which leaves the decision to the files.

**What decides an absent framework.** The configuration's `framework` and `app` come first; then the command line of a service that runs the binary; then the entry file; otherwise `vanilla`. That order, and the warnings when sources disagree, are owned by [binary-frameworks](../workspace-indexing/binary-frameworks.md) in `workspace-indexing` (ADR 0015).

**Broken binaries.**

- `language: python` with `dependency_manager: pnpm` gives CF5 at `projects[0].dependency_manager`.
- A binary of a `python` project with `framework: angular` gives CF5 at `projects[0].binaries[0].framework`.
- `app: billing.app:create_app` with no `framework`, or with `framework: vanilla`, gives CF5 at `projects[0].binaries[0].app`.
- `app: billing.app.create_app` with `framework: fastapi` gives CF5: it has no `:`.

## Errors

Messages are exact templates ([config-errors](./config-errors.md#messages)). `<language>` is `python` or `typescript`, and `<managers>` is `"poetry" or "uv"` for `python`, and `"npm", "pnpm", "yarn" or "bun"` for `typescript`.

| Condition | Error or code | Field and message | Exit code |
|---|---|---|---|
| A dependency manager that does not suit the language | `ConfigProblem { rule: Cf5, .. }` | `projects[<i>].dependency_manager`: `"<manager>" does not suit language "<language>": use <managers>` | `1` |
| A framework that does not suit the project's language | `ConfigProblem { rule: Cf5, .. }` | `projects[<i>].binaries[<j>].framework`: `framework "<framework>" does not suit language "<language>"` | `1` |
| `app` without `framework: fastapi` | `ConfigProblem { rule: Cf5, .. }` | `projects[<i>].binaries[<j>].app`: `"app" needs framework "fastapi"` | `1` |
| `app` not of the form `module:attribute` | `ConfigProblem { rule: Cf5, .. }` | `projects[<i>].binaries[<j>].app`: `"<app>" is not of the form "module:attribute"` | `1` |

## Success criteria

The rule tests run through `validate` ([validated-model](./validated-model.md)).

| Test | Level | Asserts |
|---|---|---|
| `rule_cf5_dependency_manager_suits_language` | Unit | `python` with `pnpm` gives exactly one problem, `Cf5` at `projects[0].dependency_manager` |
| `rule_cf5_framework_suits_language` | Unit | A `python` project's binary with `framework: angular` gives exactly one problem, `Cf5` at `projects[0].binaries[0].framework` |
| `rule_cf5_app_needs_fastapi` | Unit | `app: billing.app:create_app` with no `framework` gives exactly one problem, `Cf5` at `projects[0].binaries[0].app` |
| `rule_cf5_app_needs_module_and_attribute` | Unit | `app: billing.app.create_app` with `framework: fastapi` gives exactly one problem, `Cf5` |
| `vanilla_framework_is_decided` | Unit | `framework: vanilla` gives `Some(FrameworkName::Vanilla)` |
| `absent_framework_is_none` | Unit | Billing's `worker` in the Acme configuration has `framework: None` |
| `app_keeps_module_and_attribute` | Unit | `billing.app:create_app` gives module `billing.app` and attribute `create_app`, and prints back as written |
| `acme_has_five_binaries` | Unit | The Acme configuration gives binaries `api`, `worker`, `api`, `consumer`, `admin`, and `admin` has `Some(Angular)` |
| `rule_cf5_message_text` | Unit | `python` with `pnpm` prints `projects[0].dependency_manager: "pnpm" does not suit language "python": use "poetry" or "uv" (CF5)`; `framework: angular` on a python binary prints `projects[0].binaries[0].framework: framework "angular" does not suit language "python" (CF5)`; `app` with no framework prints `projects[0].binaries[0].app: "app" needs framework "fastapi" (CF5)`; `app: billing.app.create_app` prints `projects[0].binaries[0].app: "billing.app.create_app" is not of the form "module:attribute" (CF5)` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Deciding the framework when the configuration does not name it, and `FrameworkMismatch`, `EntryCommandMismatch` | `workspace-indexing` | [binary-frameworks](../workspace-indexing/binary-frameworks.md), ADR 0015 |
| Finding the app in the entry file, and `FrameworkAppNotFound` | `code-indexing` | [framework-probe](../code-indexing/framework-probe.md) |
| Turning `module:attribute` into the binary's `app`, a dotted `QualifiedName` such as `billing.app.create_app` | `workspace-indexing` | The `Binary` node is built there ([projects-and-binaries](../workspace-indexing/projects-and-binaries.md)) |
| That the entry file exists, and that no `exclude` pattern matches it (`CF19`, `CF17`) | `workspace-indexing` | They need the files on disk |

## Open questions

| Question | Blocks |
|---|---|
| The exact form `module:attribute` must have: which characters each side may hold, and whether `module` must be a dotted Python name | binaries-and-frameworks |
| Is an empty binary `name` refused, and under which rule? | binaries-and-frameworks |
