# Feature: Framework probe

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I16` (the Python probe and the app check)
Depends on: [python-parser](./python-parser.md)

## Objective

`workspace-indexing` decides each binary's framework and app before any code is parsed, from the configuration, then a service's command line, then the entry file ([binary-frameworks](../workspace-indexing/binary-frameworks.md)). The third source is a probe of the entry file, and only a parser can read it. This feature is that probe for Python: it reads only the imports and module-level statements of an entry file and says whether it builds a FastAPI app. It also checks, once the code is indexed, that a FastAPI binary's app names an app the index found. When it is done, the probe answers for billing's `api` entry and is silent for its `worker`, and an app that names nothing raises `FrameworkAppNotFound`.

## Interface

The port `ProbeFramework` belongs to `workspace-indexing` ([binary-frameworks](../workspace-indexing/binary-frameworks.md)). This feature implements it in `PythonParser`.

```rust
// the port, for reference (src/ports/outbound/probe.rs)
pub trait ProbeFramework {
    fn language(&self) -> Language;
    fn probe_framework(&self, module_path: &str, source: &[u8]) -> Option<Framework>;
}

// src/adapters/driven/parse/languages/python/probe.rs
impl ProbeFramework for PythonParser { /* language() is Language::Python */ }

// src/use_cases/index/analysis.rs
pub fn check_apps(graph: &Graph) -> Vec<Warning>;   // FrameworkAppNotFound
```

## Rules

| Id | Rule | Enforced |
|---|---|---|
| FW1 | The probe reads the entry file with the same tree-sitter grammar, and only its imports and module-level statements. It never reads another file | Indexer |
| FW2 | `language()` is `Language::Python`. The probe returns `Some(Framework::Fastapi { app: Some(<app>) })` when the file imports from `fastapi` and either binds `FastAPI(...)` to a name at module level (the app is `<module>.<name>`) or defines a module-level function that returns `FastAPI(...)` or a local name bound to it (the app is `<module>.<function>`) | Indexer |
| FW3 | The probe returns `None` when the file builds no FastAPI app, or cannot be parsed. `workspace-indexing` then goes on to its next source | Indexer |
| FW4 | After 2a, every binary whose framework is `Fastapi` with an `app` is checked: when the app's qualified name names no node, or names a node that is neither a `Variable` with role `App` nor a `Function` that returns one, one `FrameworkAppNotFound` warning is raised with the binary as subject. A FastAPI binary with no `app` raises it too. The messages are those of `FrameworkAppNotFound` in [warnings-and-checkouts](../graph-model/warnings-and-checkouts.md#messages) | Indexer |

## Behaviour

| Entry | Probe |
|---|---|
| `src/billing/api.py`: `from fastapi import FastAPI` and `app = FastAPI()` | `Fastapi`, app `billing.api.app` |
| `src/billing/worker.py` | `None` |
| `src/ledger/consumer.py` | `None` |
| `src/billing/main.py`: `from fastapi import FastAPI` and `def create_app(): app = FastAPI(); return app` | `Fastapi`, app `billing.main.create_app` |
| A file that binds `FastAPI()` with no import from `fastapi` | `None` |

The probe runs again whenever the entry file's content hash changes; `workspace-indexing` decides when to call it.

**`FrameworkAppNotFound`.** A configuration with `{name: api, entry: src/billing/api.py, framework: fastapi, app: billing.api.application}` gives one warning about binary `api`, because no node is named `billing.api.application`. On Acme Shop no warning is raised: billing's `api` names `billing.api.app` and ledger's `api` names `ledger.api.app`, both `Variable` nodes with role `App`.

## Errors

None. The probe's failure to parse is `None`.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_fw1_probe_ignores_function_bodies` | Unit | `from fastapi import FastAPI\ndef f():\n    x = FastAPI()` with no return gives `None` |
| `rule_fw2_module_level_app` | Unit | `billing/api.py`'s source gives `Fastapi` with app `billing.api.app` |
| `rule_fw2_factory_app` | Unit | The `create_app` source gives app `billing.main.create_app` |
| `rule_fw3_plain_entry_gives_none` | Unit | `worker.py`'s source gives `None` |
| `rule_fw3_unparseable_entry_gives_none` | Unit | `def f(:` gives `None` |
| `rule_fw4_missing_app_warns` | Unit | App `billing.api.application`: one `FrameworkAppNotFound` with the binary as subject, whose message is `no node named "billing.api.application" for binary "api" of "billing-api"` |
| `rule_fw4_app_that_is_not_an_app_warns` | Unit | App naming a `Constant`: one warning |
| `acme_apps_are_found` | Unit | No `FrameworkAppNotFound` on the Acme graph |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The decision order, `FrameworkMismatch`, `EntryCommandMismatch` | `workspace-indexing` ([binary-frameworks](../workspace-indexing/binary-frameworks.md)) | Owner decision 2 |
| Probes for Angular and other frameworks | R2 and Later | One language at a time |

## Open questions

| Question | Blocks |
|---|---|
| How "a function that returns one" is decided for FW4: by a `Return` of a name bound to `FastAPI(...)`, by an inferred return, or by a local `Variable` with role `App` in the function? | `rule_fw4_*` for factory apps |
| Does the probe also recognise `fastapi.FastAPI(...)` after `import fastapi`? | FW2 for that form |
