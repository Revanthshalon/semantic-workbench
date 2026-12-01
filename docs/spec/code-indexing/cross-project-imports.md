# Feature: Cross-project imports

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I6`
Depends on: [name-lookup](./name-lookup.md)

## Objective

One project imports another by its import name: billing's `from shared_api.models import Invoice` names a class in `shared-api`. This feature maps import names to projects and resolves a reference in another project when the lookup inside the project finds nothing. It is the fifth step of [RS2](./name-lookup.md). When it is done, an import of another project's module or definition, and every call through it, ends at that project's node, marked `CrossProject` or `Import`.

## Interface

```rust
// src/use_cases/index/resolve_imports.rs
pub struct ImportNames { /* import name -> ProjectId */ }
impl ImportNames {
    pub fn new(names: Vec<(String, ProjectId)>) -> Self;
    pub fn project_for(&self, dotted: &str) -> Option<&ProjectId>;
}

pub fn resolve_across(reference: &UnresolvedReference, from: &Node, names: &ImportNames, table: &SymbolTable)
    -> Option<Edge>;
```

The import names come from each project's `import_names` in the configuration, else from its manifest ([project-list](../configuration/project-list.md), [pyproject-manifest](../workspace-indexing/pyproject-manifest.md)). They are unique across the workspace, which the configuration checks.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| RS12 | `project_for` takes the first part of a dotted name and returns the project whose import name it is: `shared_api.models.Invoice` gives the project whose import name is `shared_api` | Indexer |
| RS13 | `resolve_across` is tried only after the lookup inside the project returns nothing. It looks the whole name up in the project `project_for` names. When the name is a module and not a definition, the edge ends at the module's `File`. An `Imports` edge so made has `resolved_by: CrossProject` | Indexer |
| RS14 | A name whose first part is no import name, and a name of a known project with no such node (because the file is excluded, or the name is wrong), stay unresolved | Indexer |
| RS15 | A call or other reference through a name the file imported from another project resolves through the import, with `resolved_by: Import` | Indexer |

## Behaviour

**Acme Shop.** The import names are `shared_api` for `shared-api`, `billing` for `billing-api` and `ledger` for `ledger-api`. `fastapi`, `sqlalchemy`, `pydantic`, `pydantic_settings`, `kafka`, `httpx`, `pytest`, `datetime`, `time` and `argparse` belong to no project and stay unresolved.

| Reference | Result |
|---|---|
| `from shared_api.models import Invoice` in billing's `worker.py` | `Imports` from `File` `src/billing/worker.py` to Class `Invoice` of `shared-api`, `specifier: "shared_api.models.Invoice"`, `CrossProject` |
| `import shared_api.models` | `Imports` to `File` `src/shared_api/models.py` of `shared-api` |
| `Invoice.model_validate_json(...)` after that import | unresolved: `model_validate_json` is a pydantic method, not a node |
| `send_invoice(Invoice.model_validate_json(...))` | `Calls` to `send_invoice`, `SameFile` |
| `import requests` | unresolved |

The Acme graph has 5 `Imports` edges with `CrossProject`.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_rs12_project_for_takes_the_first_part` | Unit | `shared_api.models.Invoice` gives `shared-api`; `requests.get` gives `None` |
| `rule_rs13_import_of_a_class_in_another_project` | Unit | From `billing-api`, `shared_api.models.Invoice` gives an `Imports` edge to Class `Invoice` of `shared-api`, `specifier == "shared_api.models.Invoice"`, `CrossProject` |
| `rule_rs13_import_of_a_module_ends_at_its_file` | Unit | `import shared_api.models` ends at `File` `src/shared_api/models.py` |
| `rule_rs14_unknown_import_name_stays_unresolved` | Unit | `import requests` gives `None` |
| `rule_rs14_import_into_an_excluded_file_stays_unresolved` | Unit | The project is known and the node is absent: `None` |
| `rule_rs15_call_through_a_cross_project_import` | Unit | `Invoice()` after the import gives `Instantiates` to the class in `shared-api`, `Import` |

## Out of scope (deferred)

None.

## Open questions

None.
