# Feature: Impact

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q4`
Depends on: [node-ref](./node-ref.md), [walk](./walk.md)

## Objective

`impact` answers "what is affected if this changes": the blast radius of a node, across every project. It works in two parts. Through the code, it walks backwards over calls, imports, inheritance, references and the framework edges, to a depth. Through what runs, it finds the binaries that may run each affected node, the services that run those binaries, and then follows topics and the declared links. Each entry carries the chain of steps that led to it, with each edge's provenance and `resolved_by`, so a reader can tell a fact read from source from a hand-written link. When it is done, `impact` on `Invoice` gives the six steps of the graph-model walk, and `impact` on billing's `get_invoice` names Service `api` of stack `billing-api` and not `worker`.

## Interface

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct ImpactResult {
    pub by_scope: Vec<ScopeImpact>,
    pub tests: Vec<Location>,
    pub api_contract: Option<ApiContract>,       // contracts.md
    pub event_contract: Option<EventContract>,   // contracts.md
}

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
/// The entries whose node is in `scope`.
pub struct ScopeImpact { pub scope: Scope, pub entries: Vec<ImpactEntry> }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct ImpactEntry { pub node: Location, pub chain: Vec<ImpactStep>, pub fallback: bool }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum ImpactStep {
    Edge { edge: Edge, type_only: bool },
    CrossesTopic { send: Edge, topic: Location, receive: Edge },
    ReachedBy { root: Root },
}

pub fn impact<S: GraphStore, F: Files>(
    ctx: &QueryContext<S, F>, node: &NodeRef, depth: Option<u32>,
) -> Result<Answer<ImpactResult>, QueryError>;
```

`impact` takes exactly one node. Several nodes, or a file, are taken only by `tests_to_run` ([tests-to-run](./tests-to-run.md)); the command line refuses them without `--tests` ([command-line/command-tree](../command-line/command-tree.md), CL5). `depth` limits the code part only: 2 by default, 1 to 10 ([budgets](./budgets.md)). Reach records are read through [reading-analysis](../storage/reading-analysis.md); what reach follows is [reach](../code-indexing/reach.md)'s. `api_contract` and `event_contract` are filled by [contracts](./contracts.md); `tests` is filled here ([QY38](#rules)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY30 | Through the code: walk inwards from the node, to `depth`, over `Calls`, `Imports`, `Extends`, `Implements`, `References`, `Instantiates`, `Overrides`, `Decorates`, `TypeOf`, `Returns`, `Handles` (a handler to its routes and commands), `Mounts` (a route or router to what mounts it), `Injects` (a provider to the routes, providers, tests and fixtures that use it) and `Requests` (a route to the code that calls it over HTTP, in any project) | Command |
| QY31 | `depth` limits only the code part. The steps through what runs are always followed in full | Command |
| QY32 | The binaries that run a node, for the start node and every node the code part reached, are its reach records with a binary root. The step from a file to a binary that runs it is `ImpactStep::ReachedBy { root }`, built from that reach record; it holds for any file the binary runs, an entry file or not. A node with no reach record falls back to every binary of its project, and its entry has `fallback == true` | Command |
| QY33 | A binary's services are those that `Runs` it. When the walk reached the binary through a `Command`, only the services that `Invokes` that command, and those that run the binary with no command words | Command |
| QY34 | A node with a `Sends` edge to a topic or queue reaches every node with a `Receives` edge from the same topic or queue, in any project. The step is a `CrossesTopic` step | Command |
| QY35 | From each binary, the declared links are followed: the topics and queues it `Publishes`, and from each the binaries and projects that `Subscribes`; and the binaries and projects that `ConnectsTo` one of its services or its project | Command |
| QY36 | Each entry holds the chain of steps that led to it from the node. Each `Edge` step keeps its edge, so its provenance and `resolved_by` can be shown. A step over an `Imports` edge with `type_only` has `type_only == true` | Command |
| QY37 | Entries are grouped by the `Scope` of their node, in a `ScopeImpact`, and a scope holds each node once. Groups are ordered: `Project` scopes by project id, then `Stack` scopes by stack name, then the `Workspace` scope. The entries of one group are in the location order of the node ([QY3](./query-results.md#rules)). The `Location` of an entry is built after the sort | Command |
| QY38 | `tests` lists the test files whose test root reaches an affected node, by file | Command |

## Behaviour

**The six steps.** `impact shared-api:shared_api.models.Invoice` gives entries in the project scopes `billing-api`, `ledger-api`, `shared-api` and `web-app`, then in the stack scope `billing-api`, whose group holds Service `api` (QY37). The walk of the graph model is in it ([graph-validation](../graph-model/graph-validation.md#the-acme-shop-graph)):

1. Class `Invoice` is the start.
2. `Imports` edges, inwards, reach files of `billing-api` and `ledger-api`, among them billing's `worker.py` and `api.py` (QY30). Each step's provenance is `TreeSitter`.
3. Their reach records give Binary `worker` and Binary `api` (QY32). The step shows as `ReachedBy { root }`, not as the `EntryPoint` edge, so it is the same for an entry file and for any other file a binary runs (QY32).
4. Binary `worker` `Publishes` Topic `kafka/invoice.created` (QY35). Its provenance is `Declared`.
5. Binary `consumer` of `ledger-api` `Subscribes` to the topic (QY35).
6. Binary `api` is run by Service `api` of stack `billing-api` (QY33), which Binary `admin` of `web-app` `ConnectsTo` (QY35).

**Depth.** With `depth = 1`, a caller of a caller is absent, and `consumer` is still present (QY31).

**A handler.** `impact billing-api:billing.routes.invoices.get_invoice` gives the route `GET /{invoice_id}` (over `Handles`), Binary `api` and Service `api` of stack `billing-api`, and not `worker`, because `worker` does not reach `routes/invoices.py` (QY30, QY32, QY33).

**Across HTTP.** `get_invoice` reaches ledger's `fetch_invoice` through `Handles` and then `Requests`, with `resolved_by: RouteMatch` and provenance `TreeSitter` (QY30, QY36).

**A provider.** `get_db` reaches `GET /{invoice_id}` over `Injects` (QY30).

**Reach narrows.** `services.py` reaches `worker` and not `api`, with `fallback == false` (QY32).

**Fallback.** A function no root reaches, added to `billing-api` in the test's fixture, lists both billing binaries, `api` and `worker`, with `fallback == true` (QY32).

**Commands.** `run_replay` reaches the command `ledger-consumer replay`, which no service invokes, so no service is named. `run_consume` reaches `ledger-consumer run` and Service `consumer` (QY33).

**Across a topic.** `send_invoice` reaches ledger's `run_consume` through a `CrossesTopic` step on `kafka/invoice.created` (QY34).

**Type-only.** An import under `if TYPE_CHECKING:`, added to the test's fixture, gives a step with `type_only == true` (QY36). It breaks type checking, not the running program.

**Tests.** `impact` on `services.py`'s `process` lists `tests/test_services.py` under `tests` (QY38).

**No dependents.** A node nothing depends on gives one project, its own, and no error ([QY4](./query-results.md#rules)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The node is not found or is ambiguous | `QueryError::NotFound`, `QueryError::Ambiguous` ([QY9](./node-ref.md#rules)) | `n/a` |
| Never indexed | `QueryError::Store(StoreError::NotIndexed)` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `invoice_reaches_all_four_projects` | Unit | `by_scope` holds a `Project` group for each of `shared-api`, `billing-api`, `ledger-api` and `web-app`, and the `Stack(billing-api)` group holds Service `api` (QY37) |
| `the_six_steps_of_the_graph_model_walk_are_present` | Unit | The chain to Binary `consumer` is `Imports`, `ReachedBy(worker)`, `Publishes`, `Subscribes`; the chain to Binary `admin` ends in `Runs`, `ConnectsTo` (QY32, QY35, QY36) |
| `each_step_carries_its_provenance` | Unit | The `Imports` step's edge is `TreeSitter`; the `Publishes` step's edge is `Declared` (QY36) |
| `depth_limits_only_the_code_part` | Unit | With `depth = 1`, a caller of a caller is absent, and `consumer` is still present (QY31) |
| `handler_change_names_its_route_and_only_the_api_service` | Unit | `get_invoice`: the route, Binary `api`, Service `api` of stack `billing-api`; not `worker` (QY30, QY33) |
| `route_reaches_http_callers_in_other_projects` | Unit | `get_invoice` reaches ledger's `fetch_invoice` through `Handles` and `Requests`, `resolved_by: RouteMatch` (QY30) |
| `provider_reaches_the_routes_that_inject_it` | Unit | `get_db` reaches `GET /{invoice_id}` (QY30) |
| `reach_narrows_the_binaries` | Unit | `services.py` reaches `worker` and not `api`; `fallback == false` (QY32) |
| `unreached_node_falls_back_to_its_project_and_says_so` | Unit | A function no root reaches lists both billing binaries, with `fallback == true` (QY32) |
| `command_handler_names_only_the_services_that_invoke_it` | Unit | `run_replay`: command `ledger-consumer replay`, no service. `run_consume`: Service `consumer` (QY33) |
| `send_crosses_the_topic_to_its_handlers` | Unit | `send_invoice` reaches ledger's `run_consume`, through a `CrossesTopic` step on `kafka/invoice.created` (QY34) |
| `type_only_step_is_labelled` | Unit | An import under `if TYPE_CHECKING:` added to the fixture gives a step with `type_only == true` (QY36) |
| `each_step_shows_provenance_and_resolved_by` | Unit | The `Requests` step shows `TreeSitter` and `RouteMatch` (QY36) |
| `impact_orders_projects_by_id_and_entries_by_location` | Unit | `impact` of `shared_api.models.Invoice` with `depth = 1`: `by_scope` begins with the `Project` groups `billing-api`, `ledger-api`, `shared-api`, `web-app`, in that order, and every `Stack` group comes after the last `Project` group and before any `Workspace` group. In `billing-api`, the entries reached by the code walk come in this order: File `src/billing/outbox.py`, Parameter `billing.outbox.record.invoice`, File `src/billing/routes/invoices.py`, Route `get_invoice@GET /{invoice_id}`, Function `get_invoice`, Route `create_invoice@POST /`, Function `create_invoice`, File `src/billing/worker.py`, Parameter `billing.worker.send_invoice.invoice`. In `ledger-api`: File `src/ledger/clients.py`, Function `ledger.clients.fetch_invoice`, File `src/ledger/consumer.py`, Parameter `ledger.consumer.record_entry.invoice` (QY37) |
| `affected_tests_are_listed_by_file` | Unit | `impact` on `process` lists `tests/test_services.py` under `tests` (QY38) |
| `node_with_no_dependents_gives_only_its_own_project` | Unit | One project, and no error (QY4) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The pytest node ids to run (`impact --tests`) | [tests-to-run](./tests-to-run.md) | A use case of its own |
| The API and event contract sections | [contracts](./contracts.md) | Testable on their own |
| The text layout, with arrows from the changed node | `command-line` | Rendering |

## Open questions

| Question | Blocks |
|---|---|
| Which chain an entry keeps when a node is reached several ways (shortest, first found) | QY37, QY3 |
| What a `Module` root means for QY32: which binaries run a node reached only from a named module | QY32 for named modules |
| How "services that run the binary with no command words" is read from the graph (a `Runs` with no `Invokes`, or the service's command line) | QY33 |
| Whether the receivers reached across a topic are walked on through the code part, and whether that walk counts against `depth` | QY34 with QY31 |
| The text of `truncated` when the walk budget cuts `impact` short | QY2 for `impact` |
