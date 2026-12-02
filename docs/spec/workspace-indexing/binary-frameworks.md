# Feature: Binary frameworks

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `C14`, `I16` (the decision and its two warnings)
Depends on: [service-matching](./service-matching.md)

## Objective

A binary's framework decides how its code is read: a FastAPI binary has an app, and every route is reached through that app's mounts. The app must therefore be known before any code is parsed, so this feature decides each binary's framework and app first. It takes the first source that gives an answer: the configuration, then the command line of a service that runs the binary, then a probe of the entry file, then none. It also defines the port through which the entry file is probed, and warns when the sources disagree. When it is done, Acme's billing and ledger `api` binaries are FastAPI from their Dockerfiles, `worker` and `consumer` are plain, and `admin` is Angular as declared, with no warning.

## Interface

```rust
// src/ports/outbound/probe.rs

/// Reads a binary's entry file just enough to see whether it builds a framework's app.
/// `code-indexing` implements it for Python ([framework-probe](../code-indexing/framework-probe.md)).
pub trait ProbeFramework {
    /// The language of the files it probes.
    fn language(&self) -> Language;
    /// Reads only the imports and module-level statements of `source`, the entry file whose
    /// module path is `module_path`. `Some(framework)` when the file builds an app, such as
    /// `Fastapi { app: Some(billing.api.app) }`; `None` when it shows no framework.
    fn probe_framework(&self, module_path: &str, source: &[u8]) -> Option<Framework>;
}
```

```rust
// src/use_cases/index/frameworks.rs

/// A binary's framework, and the source it was decided from.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct DecidedFramework { pub framework: Framework, pub source: FrameworkSource }

pub struct FrameworkInput<'a> {
    pub config: &'a Config,
    /// The services, with the binary each runs and its command line and program.
    pub services: &'a [ResolvedService],
    /// The probe of each binary's entry file. Absent for a binary that was not probed.
    pub probes: &'a BTreeMap<(ProjectId, Name), Option<Framework>>,
}

pub fn decide_frameworks(input: FrameworkInput<'_>)
    -> (BTreeMap<(ProjectId, Name), DecidedFramework>, Vec<LayerWarning>);
```

`Framework`, `FrameworkSource` and `BinaryData` are defined in [node-data](../graph-model/node-data.md). A binary's `framework` and `app` in the configuration are defined in [binaries-and-frameworks](../configuration/binaries-and-frameworks.md), which also checks that a framework suits the project's language and that `app` has the form `module:attribute`.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WB1 | A binary's framework comes from the first of these that gives an answer: its `framework` in the configuration, with source `Declared`; the command line of a service that runs it, with source `Compose` or `Dockerfile` as the command line's `source` says; the probe of its entry file, with source `Entry`; otherwise `NoFramework` with source `Entry`. `framework: none` in the configuration gives `NoFramework` with `Declared` | Indexer |
| WB2 | A command line gives an answer only when its program is `App { module, attr }`, with `factory` either way, which gives `Fastapi` with the app `module.attr`, or `AppFile`, which gives `Fastapi` ([WE9](./service-command-line.md#rules)) | Indexer |
| WB3 | An app written `module:attr`, in the configuration or a command line, is held as the qualified name `module.attr`: `billing.app:create_app` gives `billing.app.create_app` | Indexer |
| WB4 | When the winning source gives `Fastapi` with no app, the app is taken from the next source down that gives `Fastapi` with an app. The source stays the winning one | Indexer |
| WB5 | Whenever a lower source disagrees with a higher one, the higher source wins and the index raises one `FrameworkMismatch` whose subject is the binary. The pairs are the configuration against a compose command line, the compose command line against a Dockerfile command line, and any of them against the entry file's probe. A source disagrees when it gives another framework, or when the higher one gives `NoFramework` and a lower one gives a framework | Indexer |
| WB6 | When a service runs a binary named by the mapping or the build target, and its program is `Module(m)` where `m` is neither the module path of the binary's entry nor that path without its last `.__main__`, the index raises one `EntryCommandMismatch` whose subject is the binary. The configuration's `entry` stays the authority | Indexer |
| WB7 | The probe runs on the entry file of every binary whose project's language has a `ProbeFramework`, which in Release 1 is Python only, and runs again whenever that file's content hash changes. A TypeScript binary is not probed | Indexer |
| WB8 | The decided framework and source are held by the binary's node, as `BinaryData { framework, framework_source }` | Indexer |

The test of WB8 runs through `build_workspace_layer` ([workspace-layer](./workspace-layer.md)).

## Behaviour

**Acme Shop.**

| Binary | Configuration | Command line | Probe | Framework | Source |
|---|---|---|---|---|---|
| `api` of `billing-api` | none | `uvicorn billing.api:app ...`, `Dockerfile` | `Fastapi { app: billing.api.app }` | `Fastapi { app: Some(billing.api.app) }` | `Dockerfile` |
| `worker` of `billing-api` | none | `python -m billing.worker`: no answer | `None` | `NoFramework` | `Entry` |
| `api` of `ledger-api` | none | `uvicorn ledger.api:app ...`, `Dockerfile` | `Fastapi { app: ledger.api.app }` | `Fastapi { app: Some(ledger.api.app) }` | `Dockerfile` |
| `consumer` of `ledger-api` | none | `python -m ledger.consumer run`: no answer | `None` | `NoFramework` | `Entry` |
| `admin` of `web-app` | `framework: angular` | none: no service runs it | not probed (WB7) | `Angular` | `Declared` |

No warning: each probe agrees with the higher source.

**A factory.** `{name: api, entry: src/billing/main.py, framework: fastapi, app: billing.app:create_app}` gives `Fastapi { app: Some(billing.app.create_app) }` with `Declared` (WB1, WB3).

**Framework only.** `framework: fastapi` with no `app`, and a service running `uvicorn billing.api:app`, gives `Fastapi { app: Some(billing.api.app) }` with `Declared` (WB4).

**Disagreement.** `framework: none` on a binary whose entry builds `app = FastAPI()` gives `NoFramework` with `Declared`, and one `FrameworkMismatch` (WB5). `framework: angular` on a binary that a compose command line runs as `uvicorn billing.api:app` gives `Angular` with `Declared`, and one `FrameworkMismatch` too (WB5).

**Wrong module.** A service mapped to `consumer`, whose entry is `src/ledger/worker.py`, running `python -m ledger.consumer`, gives one `EntryCommandMismatch` about `consumer` (WB6). When the command line chose the binary ([WV4](./service-matching.md#rules)), it matches the entry by definition and cannot raise this.

## Errors

None. Disagreements are the warnings of WB5 and WB6. A warning prints as `warning: <message>` plus ` (<subject location>)`.

| Warning | Subject | Message |
|---|---|---|
| `FrameworkMismatch` (WB5) | the binary | `framework of binary "<binary>" in project "<project>" is "<framework>" from <source>, but <other source> says "<other>": <source> wins` |
| `EntryCommandMismatch` (WB6) | the binary | `service "<service>" runs module "<module>", but the entry of binary "<binary>" in project "<project>" is "<entry>": fix the command or the entry` |

`<framework>` and `<other>` are `fastapi`, `angular` or `none`. `<source>` and `<other source>` are `the configuration`, `the compose command`, `the Dockerfile command` or `the entry file`; `<other source>` is the first lower source, in that order, that disagrees. `<entry>` is the configured entry, from the project. For example: `framework of binary "api" in project "billing-api" is "none" from the configuration, but the entry file says "fastapi": the configuration wins`, and `service "consumer" runs module "ledger.consumer", but the entry of binary "consumer" in project "ledger-api" is "src/ledger/worker.py": fix the command or the entry`.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_wb1_configuration_wins` | Unit | `framework: fastapi` with `app` in the configuration, and no probe, gives `Fastapi` with `Declared` |
| `rule_wb1_entry_probe_gives_fastapi` | Unit | A probe with an app and no other source gives `Entry` |
| `rule_wb1_nothing_gives_none` | Unit | `NoFramework`, `Entry` |
| `rule_wb1_configured_none_is_declared` | Unit | `framework: none` gives `NoFramework`, `Declared` |
| `rule_wb2_uvicorn_command_gives_fastapi_and_the_app` | Unit | `uvicorn billing.api:app` from compose gives `app == billing.api.app`, `Compose` |
| `rule_wb2_gunicorn_with_uvicorn_worker_gives_fastapi` | Unit | `gunicorn -k uvicorn.workers.UvicornWorker billing.api:app` gives `Fastapi`, `Compose` |
| `rule_wb3_app_is_held_as_a_qualified_name` | Unit | `billing.app:create_app` gives `billing.app.create_app` |
| `rule_wb4_app_comes_from_a_lower_source` | Unit | `framework: fastapi` with no `app`, and a uvicorn command line, gives the command line's app with `Declared` |
| `rule_wb5_configuration_none_with_an_app_in_the_entry_warns` | Unit | `NoFramework` and one `FrameworkMismatch` about the binary `api` of `billing-api`, with the message `framework of binary "api" in project "billing-api" is "none" from the configuration, but the entry file says "fastapi": the configuration wins` |
| `rule_wb5_configuration_against_a_compose_command_warns` | Unit | `framework: angular` with a compose command `uvicorn billing.api:app` on binary `api` of `billing-api` gives `Angular`, `Declared`, and one `FrameworkMismatch` with the message `framework of binary "api" in project "billing-api" is "angular" from the configuration, but the compose command says "fastapi": the configuration wins` |
| `rule_wb5_compose_against_a_dockerfile_warns` | Unit | A compose command that gives no framework answer beside a Dockerfile command that gives `Fastapi`, and a compose command that gives `Fastapi` beside a Dockerfile command that gives none, raise no warning; a compose command and a Dockerfile command that give different frameworks give one `FrameworkMismatch`, and the compose one wins |
| `rule_wb6_module_command_against_another_entry_warns` | Unit | `python -m ledger.consumer` with entry `src/ledger/worker.py`, for service `consumer` and binary `consumer` of `ledger-api`, gives one `EntryCommandMismatch` with the message `service "consumer" runs module "ledger.consumer", but the entry of binary "consumer" in project "ledger-api" is "src/ledger/worker.py": fix the command or the entry` |
| `rule_wb7_typescript_binary_is_not_probed` | Unit | With a stub `ProbeFramework` for Python that records its calls, `admin` is never probed |
| `acme_binaries` | Unit | The five rows of the Acme table, with a stub probe that returns the apps shown; no warning |
| `rule_wb8_binary_nodes_hold_their_framework` | Unit | Through `build_workspace_layer`: the five binary nodes hold the Acme frameworks and sources, with ids `9ccbae6bcaf80f61`, `f95e91baefbd140d`, `c1db7341d642dd86`, `a879c4ad18c6a0d8`, `1db29a0688a9828f` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The Python probe of an entry file | [framework-probe](../code-indexing/framework-probe.md) | It reads Python |
| `FrameworkAppNotFound`: an app that names no app node | `code-indexing` | The app can be looked up only once the code is indexed |
| Detecting Angular from a TypeScript entry file | R2 | TypeScript is not parsed in Release 1 |

## Open questions

| Question | Blocks |
|---|---|
| When several services run one binary and their command lines give different answers, which wins, and is that a warning? | WB1 |
| When an entry file's content hash is unchanged and the probe does not run again, where does its last result come from: the stored binary node, or a probe record? | WB7 |
| What app does `fastapi run <path>` give: none, or `app` in that file's module? | WB2 |
| Does `EntryCommandMismatch` also cover `File` and `Script` programs, or only `python -m`? | WB6 |
