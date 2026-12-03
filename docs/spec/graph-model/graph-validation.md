# Feature: Graph validation

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G1`, `G6`, `G12`
Depends on: [errors-and-rule-ids](./errors-and-rule-ids.md), [node-identity](./node-identity.md), [node-kinds](./node-kinds.md), [scope-and-origin](./scope-and-origin.md), [node-data](./node-data.md), [building-nodes](./building-nodes.md), [edge-kinds](./edge-kinds.md), [provenance-and-resolution](./provenance-and-resolution.md), [building-edges](./building-edges.md), [unresolved-references](./unresolved-references.md), [file-records](./file-records.md), [flow-records](./flow-records.md), [analysis-records](./analysis-records.md), [warnings-and-checkouts](./warnings-and-checkouts.md)

## Objective

A `Graph` holds everything one index produces: nodes, edges and every record. It keeps no rule while it is being assembled. `Graph::validate` checks it once it is finished, against every Graph rule of the module, and reports every violation, not only the first. The graph is one tree rooted at the workspace node, with cross-links a query can walk across projects, and the rules here keep that tree whole. When it is done, every Graph rule is reported by `Graph::validate`, and the Acme Shop graph built through the constructors passes `validate` with the ids of `examples/acme-shop/site/graph.json`.

## Interface

The containment tree's shape is a shared decision: see [The shape: one tree, many cross-links](./README.md#the-shape-one-tree-many-cross-links).

### The graph

```rust
/// Everything one index produces. Public fields: a graph keeps no rule while it is
/// being assembled. `validate` checks it once it is finished.
#[derive(Debug, Clone, PartialEq, Eq, Default)]
pub struct Graph {
    pub nodes: Vec<Node>, pub edges: Vec<Edge>, pub files: Vec<FileRecord>,
    pub references: Vec<UnresolvedReference>,
    pub call_sites: Vec<CallSite>, pub bindings: Vec<Binding>, pub returns: Vec<Return>,
    pub inferred_types: Vec<InferredType>, pub reach: Vec<Reach>, pub route_paths: Vec<RoutePath>,
    pub unmatched_http_calls: Vec<UnmatchedHttpCall>, pub unmatched_messages: Vec<UnmatchedMessage>,
    pub payloads: Vec<MessagePayload>, pub warnings: Vec<Warning>, pub checkouts: Vec<ProjectCheckout>,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct RuleViolation { pub rule: RuleId, pub message: String }

impl Graph {
    /// Every Graph rule. Returns every violation, sorted by rule then message. Empty when valid.
    pub fn validate(&self) -> Vec<RuleViolation>;
}

// fixtures/mod.rs, #[cfg(test)] only
pub fn acme_workspace_layer() -> Result<Graph, DomainError>;   // 27 nodes, 54 edges
pub fn acme() -> Result<Graph, DomainError>;                   // the whole of graph.json: 178 nodes, 287 edges, 112 references
```

`acme()` holds every node, edge, unresolved reference and record of `examples/acme-shop/site/graph.json`, built in code through the domain constructors. `acme_workspace_layer()` holds the nodes that `graph.json` tags `layer: workspace`, which are 22, plus the entry `File` node of each binary (the target of each `EntryPoint` edge, 5 nodes), which makes 27 nodes, and the 54 edges that `graph.json` gives `stage: workspace`.

The order of `RuleId` ([errors-and-rule-ids](./errors-and-rule-ids.md)) is the order `validate` sorts by.

## Rules

### Node rules

| Id | Rule | Enforced |
|---|---|---|
| N6 | No two nodes in a graph share an id | Graph |
| N7 | There is exactly one `Workspace` node | Graph |

### Edge rules

| Id | Rule | Enforced |
|---|---|---|
| E5 | Both ends of every edge are nodes in the graph | Graph |
| E6 | No two edges share source, target, kind and site. Two calls from one function to another on different lines are two edges | Graph |
| E7 | There is at most one `DependsOn` edge from one project to another. When the manifest and the configuration both name the pair, the declared one is kept | Graph |
| E8 | A `Service` has exactly one of `Runs` or `BuiltFrom`. An `ExternalService` has neither | Graph |
| E9 | A `Binary` has exactly one `EntryPoint`, and it leads to a `File` of the same project | Graph |
| E12 | An edge with `resolved_by: Flow` rests on at least one inferred type: of a parameter of its callable, of the return of a function its receiver came from, of a field, or of a name bound more than once | Graph |

E6 compares edges by `EdgeKey`, defined in [building-edges](./building-edges.md). [E11](./edge-kinds.md#rules), owned by edge-kinds, is checked here too. [E10](../workspace-indexing/service-matching.md#rules), that a `Runs` edge leads to a binary of the project the service is built from, is not checked here: `ServiceData` holds no build context, so it is kept by service matching. The inferred types E12 rests on are defined in [analysis-records](./analysis-records.md).

### Containment tree rules

A `Contains` edge is checked whenever one of its ends is a workspace node.

| Child | Its one parent |
|---|---|
| `Workspace` | none; it is the containment root |
| `Project`, `Stack` | `Workspace` |
| `Network` | `Workspace` when its real name is known, else the `Stack` it was read from |
| `Binary`, `File` | The `Project` in the node's scope |
| `Service`, `ExternalService` | The `Stack` in the node's scope |
| `Topic`, `Queue` | The `ExternalService` its qualified name starts with |
| Any other code node | The `File` it was parsed from, or another code node in that file |

| Id | Rule | Enforced |
|---|---|---|
| T1 | The `Workspace` node has no incoming `Contains` edge | Graph |
| T2 | Every other node has exactly one incoming `Contains` edge, from a parent the table allows | Graph |
| T3 | Following `Contains` backwards from any node reaches the `Workspace` node. There are no cycles | Graph |
| T4 | A node's scope agrees with its ancestors: a node in a `Project` scope sits below that project, and a node in a `Stack` scope sits below that stack | Graph |
| T5 | A code node below a `File` comes from that file, and so does its `Contains` parent | Graph |

### Where `validate` checks each Graph rule

`validate` checks every Graph rule of the module. The record rules are owned by their record features.

| Group | Rules |
|---|---|
| Nodes | N6, N7 |
| Edges | E5 to E9, [E11](./edge-kinds.md#rules), E12 |
| Tree | T1 to T5 |
| Records | [F1 to F3](./file-records.md#rules), [R1, R3](./unresolved-references.md#rules), [C1, C3, L1, L3, B1, B2](./flow-records.md#rules), [Y1, Y2, H1, H2, U1, U3, U5, M1, G1, D1, D2](./analysis-records.md#rules), [P1, P2, A2](./warnings-and-checkouts.md#rules) |

## Behaviour

### Validating a graph

`Graph::validate` checks every Graph rule. It returns every violation, not only the first, sorted by `RuleId` order and then by message. A valid graph gives an empty list. An empty graph gives exactly one violation, N7. A graph that breaks N7, E5 and F1 gives all three, in that order.

A rule whose input is missing reports nothing, and leaves that to the rule about the missing part. An edge to an unknown node breaks E5 only, not E1, T2 or E11 as well. T3 walks parents with a visited set, so two nodes that contain each other give T3 once, and `validate` returns. Each violation's message names the node or edge it is about, by id and qualified name.

`index` runs `validate` before it writes.

### The Acme Shop graph

The workspace layer of Acme Shop, built by hand through the constructors, passes `validate` and has exactly these counts:

| Nodes | Count | | Edges | Count |
|---|---|---|---|---|
| `Workspace` | 1 | | `Contains` | 26 |
| `Project` | 4 | | `DependsOn` | 2 |
| `Binary` | 5 | | `Uses` | 4 |
| `File` | 5 | | `EntryPoint` | 5 |
| `Stack` | 3 | | `Runs` | 4 |
| `Service` | 4 | | `BuiltFrom` | 0 |
| `ExternalService` | 2 | | `Joins` | 8 |
| `Network` | 2 | | `ConnectsTo` | 3 |
| `Topic` | 1 | | `Publishes` | 1 |
| `Queue` | 0 | | `Subscribes` | 1 |
| **Total** | **27** | | **Total** | **54** |

The five `File` nodes are the binaries' entry files, each with a file record. `EntryPoint` needs them as targets. There are 26 `Contains` edges because every node but the containment root has one parent. `web-app`'s entry file `projects/admin/src/main.ts` is TypeScript, which is not parsed in Release 1: it still gets a `File` node and a record with `GrammarUnavailable`, so `EntryPoint` has a target.

The walk. "I am renaming a field on `Invoice` in `shared-api`. What breaks?"

1. Start at Class `Invoice`.
2. Follow `Imports` edges backwards. They lead to five files: billing's `outbox.py`, `routes/invoices.py` and `worker.py`, and ledger's `clients.py` and `consumer.py`. Billing's `api.py` is not among them: it imports only `billing.routes.invoices`.
3. `worker.py` and `consumer.py` are entry files. Follow `EntryPoint` backwards from each to Binary `worker` of `billing-api` and Binary `consumer` of `ledger-api`.
4. From Binary `worker`, follow `Publishes` to Topic `kafka/invoice.created`.
5. From the topic, follow `Subscribes` backwards to Binary `consumer` of `ledger-api`.
6. `routes/invoices.py` is not an entry file. Follow `Contains` backwards to Project `billing-api`, then `Contains` forwards to Binary `api` of `billing-api`. From Binary `api`, follow `Runs` backwards to Service `api` of stack `billing-api`, then `ConnectsTo` backwards to Binary `admin` of `web-app`.

The walk crosses all three layers and all four projects. Each edge's provenance tells the reader how far to trust that step: step 2 comes from source code, and the `EntryPoint`, `Publishes`, `Subscribes` and `ConnectsTo` edges of steps 3 to 6 are declared, the `Runs` edge of step 6 comes from the compose file. A file that imports `Invoice` and is not an entry file is reached the way step 6 does: from the file up to its project through `Contains`, then down to that project's binaries.

`acme()` holds the code layer too, and shows that:

- Billing's `api` binary has `framework: Fastapi { app: billing.api.app }`, and `worker` has `framework: NoFramework`.
- The route `GET /{invoice_id}` reaches billing's app through two `Mounts` edges, and has one route path: `GET /v1/invoices/{invoice_id}`, complete, served by `api`.
- `r` in `process` has the inferred type `InvoiceRepo` from 2 call sites, and `r.save()` is a `Calls` edge to `InvoiceRepo.save` with `resolved_by: Flow`, and its reference is kept.
- The file `routes/invoices.py` is reached by billing's `api` and the test `test_api.py`, and not by `worker`. Its handler `get_invoice` is also reached by ledger's `api`. `services.py` is reached by `worker` and the test `test_services.py`, and not by `api`. The package files `billing/__init__.py` and `billing/routes/__init__.py` are reached by billing's `api`.
- The fixture `repo` has the inferred return `InvoiceRepo`, from 1 return.
- Ledger's `fetch_invoice` has a `Requests` edge to `GET /{invoice_id}`, with `resolved_by: RouteMatch`, and the index raises one `HttpCallWithoutLink` warning about it.
- `test_get_invoice` has a `Requests` edge to the same route and an `Injects` edge to the fixture `repo`, and `impact` on the handler `--tests` lists it.
- `send_invoice` has a `Sends` edge, and `run_consume` a `Receives` edge, to `kafka/invoice.created`, each with `Invoice` as payload.
- Ledger's `consumer` binary has the commands `ledger-consumer`, `ledger-consumer run` and `ledger-consumer replay`, and the `consumer` service an `Invokes` edge to `ledger-consumer run`.

How `acme_workspace_layer()` and `acme()` are built is the third level of the [testing strategy](./README.md#testing-strategy).

For every Graph rule there is one small graph that breaks only that rule, and a check that `validate` reports exactly it. The tests for the record rules are listed with the record feature that owns each rule.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A finished graph that breaks a Graph rule | Not an error: `Graph::validate` returns a `RuleViolation { rule, message }` per broken rule | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `empty_graph_breaks_only_n7` | Unit | `Graph::default().validate()` is one violation, N7 |
| `three_broken_rules_give_three_violations` | Unit | A graph that breaks N7, E5 and F1 gives all three, sorted |
| `contains_cycle_is_reported_once` | Unit | Two nodes that contain each other give T3, and `validate` returns |
| `edge_to_unknown_node_is_only_e5` | Unit | No E1, T2 or E11 violation for the same edge |
| `rule_n6_refuses_shared_node_id` | Unit | Exactly one violation, N6 |
| `rule_n7_needs_one_workspace` | Unit | Exactly one violation, N7 |
| `rule_e5_edge_end_not_in_graph` | Unit | Exactly one violation, E5 |
| `rule_e6_refuses_duplicate_edge` | Unit | Exactly one violation, E6 |
| `rule_e7_refuses_second_depends_on` | Unit | Exactly one violation, E7 |
| `rule_e8_service_needs_runs_or_built_from` | Unit | Exactly one violation, E8 |
| `rule_e9_binary_needs_one_entry_point` | Unit | Exactly one violation, E9 |
| `rule_e12_flow_edge_needs_inferred_type` | Unit | Exactly one violation, E12 |
| `rule_t1_refuses_contains_into_workspace` | Unit | Exactly one violation, T1 |
| `rule_t2_refuses_second_parent` | Unit | Exactly one violation, T2 |
| `rule_t3_refuses_cycle_cut_off_from_root` | Unit | Exactly one violation, T3 |
| `rule_t4_refuses_file_below_other_project` | Unit | Exactly one violation, T4 |
| `rule_t5_refuses_code_node_from_other_file` | Unit | Exactly one violation, T5 |
| `acme_workspace_layer_is_valid` | Unit | `validate()` is empty |
| `acme_workspace_layer_ids_match_graph_json` | Unit | Every node and edge of `acme_workspace_layer()` has the id, source and target that `examples/acme-shop/site/graph.json` gives it |
| `acme_workspace_layer_counts` | Unit | Each node and edge count of the Acme Shop table, by `NodeKindName` and `EdgeKindName` |
| `acme_api_services_have_different_ids` | Unit | The two `api` services differ |
| `acme_counts` | Unit | `acme()` has 178 nodes, 287 edges and 112 unresolved references, and each node and edge count by `NodeKindName` and `EdgeKindName` equals `meta.counts` of `graph.json` |
| `acme_ids_match_graph_json` | Unit | The set of node ids of `acme()` equals the set of node ids of `graph.json`, and the set of reference ids equals the set of reference ids of `graph.json` (178 and 112 ids) |
| `acme_workspace_layer_is_a_subset_of_acme` | Unit | Every node and edge of `acme_workspace_layer()` is in `acme()`: 27 nodes, 54 edges |
| `json_encoding_matches_reference_schema` | Unit | `serde_json::to_value` of each node of `acme()`, with nothing removed, equals that node's object in `graph.json` once the keys `ordinal` and `layer` are removed from the latter; the same for each edge, once `stage` is removed. By hand, for `billing.routes.invoices.get_invoice`: `id` `"885ef4b60ff21fa9"`, `kind` `"function"`, `scope` `{"type": "project", "name": "billing-api"}`, `origin` `{"type": "parsed", "path": "src/billing/routes/invoices.py", "span": {"start_line": 14, "start_column": 0, "end_line": 15, "end_column": 65}}`, `data.visibility` `"public"` and `data.role` `null`. For Binary `api` of `billing-api`: `origin` `{"type": "declared"}` and `data` `{"framework": {"type": "fastapi", "app": "billing.api.app"}, "framework_source": "dockerfile"}`. For the `Imports` edge from `src/billing/worker.py` to `Invoice`: `kind` `"imports"`, `data` `{"specifier": "shared_api.models.Invoice", "alias": null, "type_only": false}`, `site` `{"path": "src/billing/worker.py", "line": 9, "column": 0}`, `provenance` `"tree_sitter"`, `note` `null`, `resolved_by` `"cross_project"`. For the `Publishes` edge from Binary `worker` to `kafka/invoice.created`: `data` `null`, `site` `null`, `provenance` `"declared"`, `resolved_by` `null` |
| `acme_is_stable` | Unit | Two calls to `acme()` give equal graphs, and the same 178 node ids and 112 reference ids |
| `acme_walk_reaches_admin` | Unit | Over `acme()`'s edges: `Imports` into Class `Invoice` come from exactly `outbox.py`, `routes/invoices.py`, `worker.py`, `clients.py` and `consumer.py`, and not from `api.py`. `EntryPoint` leads from Binary `worker` to `worker.py`, and from Binary `consumer` to `consumer.py`. `Publishes` leads from Binary `worker` to `kafka/invoice.created`, `Subscribes` from Binary `consumer` to it. `Contains` leads from Project `billing-api` to `routes/invoices.py` and to Binary `api`. `Runs` leads from Service `api` of stack `billing-api` to that binary, and `ConnectsTo` from Binary `admin` to that service |
| `acme_is_valid` | Unit | `acme().validate()` is empty, and `acme().nodes.len()` is 178, `acme().edges.len()` is 287 and `acme().references.len()` is 112 |
| `acme_billing_api_is_fastapi` | Unit | `api` has `Framework::Fastapi { app: Some(billing.api.app) }`, `worker` has `Framework::NoFramework` |
| `acme_flow_edge_rests_on_inferred_type` | Unit | `r.save()` is a `Calls` edge with `resolved_by: Flow`, and `r` has an inferred type with evidence 2 |
| `acme_route_has_one_route_path` | Unit | `GET /{invoice_id}` reaches billing's app through two `Mounts` edges, and has one route path, `GET /v1/invoices/{invoice_id}`, complete, served by `api` |
| `acme_reach_follows_each_root` | Unit | The reach records listed under [The Acme Shop graph](#the-acme-shop-graph) hold, and `worker` does not reach `routes/invoices.py`, and `api` does not reach `services.py` |
| `acme_fixture_repo_has_inferred_return` | Unit | The fixture `repo` has the inferred return `InvoiceRepo`, from 1 return |
| `acme_requests_edges_match_routes` | Unit | `fetch_invoice` and `test_get_invoice` each have a `Requests` edge to `GET /{invoice_id}` with `resolved_by: RouteMatch`. `test_get_invoice` has an `Injects` edge to the fixture `repo` |
| `acme_sends_and_receives_carry_invoice` | Unit | `send_invoice` has a `Sends` edge, and `run_consume` a `Receives` edge, to `kafka/invoice.created`, each with `Invoice` as payload |
| `acme_consumer_service_invokes_run` | Unit | Ledger's `consumer` binary has the commands `ledger-consumer`, `ledger-consumer run` and `ledger-consumer replay`, and the `consumer` service an `Invokes` edge to `ledger-consumer run` |

## Out of scope (deferred)

None.

## Open questions

None.
