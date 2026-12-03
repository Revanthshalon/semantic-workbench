# Feature: Reach

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I21`
Depends on: [http-call-matching](./http-call-matching.md), [stub-files](./stub-files.md)

## Objective

Reach says which reach roots may run each code node: which binaries, which modules named in a command, and which test files. Stage 2e walks from each reach root over the resolved edges that mean "may run", and records each node it meets. `node` shows `reached by`, `files --unreached` lists files no reach root reaches, and `impact` says which binaries run each step. "Unreached" means not reached through resolved edges, so it is a hint, never proof that code is dead (ADR 0013). When it is done, Acme Shop has exactly 197 reach records, and billing's handler `get_invoice` is reached by ledger's `api` through its `Requests` edge.

## Interface

```rust
// src/use_cases/index/reach.rs
pub struct RootStart { pub root: Root, pub starts: Vec<NodeId> }
pub fn roots(graph: &Graph, services: &[ServiceProgram]) -> Vec<RootStart>;
pub fn reach(graph: &Graph, roots: &[RootStart]) -> Vec<Reach>;
```

`Root` and `Reach` are graph-model's, with rules H1 to H3 ([analysis-records](../graph-model/analysis-records.md)). `ServiceProgram` is defined in [command-matching](./command-matching.md), from `workspace-indexing`'s `CommandLine` and `Program` ([service-command-line](../workspace-indexing/service-command-line.md)).

Roots:

| Root | Starts at |
|---|---|
| `Binary(b)` | The target of `b`'s `EntryPoint` edge |
| `Module(f)` | The `File` `f` of a module named in a string: a service's command line (`uvicorn billing.api:app`, `python -m ledger.consumer`), a FastAPI binary's `app`, a `uvicorn.run("billing.api:app")` call |
| `Test(f)` | A test file `f` ([PT1](./pytest-fixtures.md)), and each test function ([PT2](./pytest-fixtures.md)) and fixture in it |

Edges followed, from a reach root outwards:

| Edge | Why it means "may run" |
|---|---|
| `Imports`, unless `type_only` | Importing a module runs its module-level code |
| `Calls`, `Instantiates` | The callee runs; `Instantiates` also reaches the class's `__init__` |
| `References` | A function passed as a value is assumed to be called |
| `Overrides`, followed backwards | A call to a base method may run any override of it |
| `Decorates` | The decorator runs when the decorated node is defined |
| `Mounts` downwards, then `Handles` from a `Route` | An app serves its routers' routes, and each route runs its handler |
| `Injects` | A route or provider runs its providers; a test or fixture runs its fixtures |
| `Requests`, then `Handles` | A call to a route runs its handler |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| RC1 | There is one `Binary` root per binary, starting at its entry `File`, including a binary whose entry is not parsed, such as web-app's `admin` | Indexer |
| RC2 | There is one `Module` root per distinct `File` of a module named by a service's `Program` (`ProgramCall::App { module, .. }` for `uvicorn <module>:<attr>`, `ProgramCall::Module(module)` for `python -m <module>`, [WE9](../workspace-indexing/service-command-line.md)), by a FastAPI binary's `app` (the module part of the qualified name), or by the text of the first argument of a `uvicorn.run(...)` call. A module root is made even when its `File` is also a binary's entry. A named module with no `File` in the workspace gives no root | Indexer |
| RC3 | There is one `Test` root per test file, starting at the file, at each test function and fixture in it, and at each test method of each `Test*` class in it | Indexer |
| RC4 | Reach follows exactly the edges of the second table, in their direction, except `Overrides`, which it follows from the base method to the override. `Handles` is followed only from a `Route`, so a command's `Handles` is not followed. `Sends`, `Receives` and `Invokes` are never followed | Indexer |
| RC5 | An `Imports` edge reaches the `File` of the module it names, not the imported name: `from billing.services import process` reaches `File` `src/billing/services.py`. It also reaches the `__init__.py` of each package on the way. An `Imports` edge with `type_only` is not followed | Indexer |
| RC6 | An `Instantiates` edge also reaches the class's method named `__init__`, when there is one | Indexer |
| RC7 | A reached `File` reaches its module-level `Variable` and `Constant` nodes, and reach follows their edges. A reached class does not reach its methods by itself | Indexer |
| RC8 | Reach is recorded per node: one `Reach` record for each code node and each `File` a root reaches. A node can be reached by more roots than its file | Indexer |
| RC9 | A `File` is unreached when no root reaches its `File` node. Unreached means not reached through resolved edges | Indexer |

## Behaviour

**Acme Shop.** Twelve roots: five `Binary` roots (billing's `api` and `worker`, ledger's `api` and `consumer`, web-app's `admin`); four `Module` roots, `src/billing/api.py` (billing's app and the `api` service's `uvicorn billing.api:app`), `src/billing/worker.py` (`python -m billing.worker`), `src/ledger/api.py` (ledger's app and `uvicorn ledger.api:app`) and `src/ledger/consumer.py` (`python -m ledger.consumer run`); and three `Test` roots, `tests/conftest.py`, `tests/test_api.py` and `tests/test_services.py`. They give 197 reach records: 77 for binaries, 76 for modules, 44 for tests.

Files and their roots (module roots named by file):

| File | Reached by |
|---|---|
| `billing-api:src/billing/routes/invoices.py` | billing's `api`, module `billing/api.py`, test `test_api.py` |
| `billing-api:src/billing/services.py` | billing's `worker`, module `billing/worker.py`, test `test_services.py` |
| `billing-api:src/billing/db.py`, `outbox.py`, `settings.py` | billing's `api` and `worker`, both their modules, test `test_api.py` |
| `billing-api:src/billing/repo.py` | billing's `worker`, module `billing/worker.py`, tests `conftest.py` and `test_services.py` |
| `billing-api:src/billing/__init__.py` | both billing binaries, both modules, all three tests |
| `ledger-api:src/ledger/clients.py` | ledger's `api`, module `ledger/api.py` |
| `shared-api:src/shared_api/models.py`, `__init__.py` | all four Python binaries, all four modules, test `test_api.py` |
| `web-app:projects/admin/src/main.ts` | web-app's `admin` |

The function `billing.routes.invoices.get_invoice` is reached by billing's `api`, ledger's `api`, both their module roots and `test_api.py`: ledger's `api` reaches it through `fetch_invoice`'s `Requests` edge and the route's `Handles`, without reaching the file `routes/invoices.py`. No Acme file is unreached. `test_api.py` reaches the fixture `repo` and the class `InvoiceRepo`, but not the file `repo.py`: reach is per node, and `Instantiates` reaches the class, not its file (python-parsing.md, Stage 2e). A module root is made even for a `File` that is also a binary's entry: `graph.json` holds 76 module records, which counts those duplicates.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_rc1_binary_root_starts_at_its_entry` | Unit | The worker's root reaches `File` `worker.py` and `send_invoice` |
| `rule_rc2_module_named_in_a_compose_command_is_a_root` | Unit | `python -m ledger.consumer run` gives `Module(consumer.py)` |
| `rule_rc2_uvicorn_run_names_a_root` | Unit | `uvicorn.run("billing.api:app")` gives `Module(billing/api.py)` |
| `rule_rc3_test_file_is_a_root` | Unit | `test_services.py` reaches `services.py` through its import of `process` |
| `rule_rc3_test_function_is_a_start` | Unit | A test function nothing calls is reached by its file's root |
| `rule_rc4_command_handles_is_not_followed` | Unit | `run_replay`, reached only through a command's `Handles`, is not reached through it |
| `rule_rc4_override_is_reached_through_its_base` | Unit | A call to `A.save` reaches `B.save`, which overrides it |
| `rule_rc5_type_only_import_is_not_followed` | Unit | A module imported only under `if TYPE_CHECKING:` is not reached |
| `rule_rc5_import_reaches_package_inits` | Unit | `from a.b.c import x` reaches `a/__init__.py` and `a/b/__init__.py` |
| `rule_rc6_instantiates_reaches_init` | Unit | `Repo()` reaches `Repo.__init__` |
| `rule_rc7_module_variable_and_its_mounts` | Unit | Reaching `api.py` reaches `app` and, through `Mounts` and `Handles`, `get_invoice` |
| `rule_rc8_node_reached_by_more_roots_than_its_file` | Unit | `get_invoice` is reached by ledger's `api`; `routes/invoices.py` is not |
| `rule_rc9_file_behind_an_unresolved_call_is_unreached` | Unit | A file called only through an unresolved call has no reach record |
| `acme_reach` | Unit | The 197 records and the table above |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| `node`'s `reached by`, `files --unreached`, reach in `impact` | `queries` | Presentation |
| Code loaded by name in ways not listed as roots (`importlib`, plugin entry points) | Not planned | Add the module as a binary |

## Open questions

| Question | Blocks |
|---|---|
| Do the module roots of a command line include those of services that run a binary whose framework or entry already gave the same module, once or per service? RC2 makes one per distinct `File` | RC2 |
