# Feature: Analysis records

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G12`
Depends on: [errors-and-rule-ids](./errors-and-rule-ids.md), [positions-and-templates](./positions-and-templates.md), [shared-enums](./shared-enums.md), [node-identity](./node-identity.md)

## Objective

Stage 2 analyses the finished graph and writes what it worked out as records beside the nodes and edges: the class of a node when all its evidence agrees, which roots may run each code node, the full paths of each route, the HTTP calls and messages it could not match to exactly one target, and the classes carried on topics and queues. Every index removes these records and writes the ones it computed. When it is done, the record types exist, a call can never be recorded as unmatched with exactly one candidate, and `Graph::validate` checks what each record points at. Route paths of `Mounts` chains serve `G12`; the other records have no capability row of their own.

## Interface

### Inferred type

A node's class, worked out by stage 2b. It exists only when all of the node's evidence agrees.

| Field | Type | Meaning |
|---|---|---|
| `node` | `NodeId` | A `Parameter` (evidence: its call sites), a `Function` or `Method` (its returns), a `Field` (its bindings), or a `Variable` or `Constant` bound more than once (its bindings) |
| `class` | `NodeId` | The class all of the evidence gives |
| `evidence` | non-zero number | How many call sites, returns or bindings agreed |

### Reach

That a root may run a code node, found by stage 2e over resolved edges. A record is per node: a file is reached when its `File` node is, and a node inside the file may be reached by more roots than the file is.

| Field | Type | Meaning |
|---|---|---|
| `node` | `NodeId` | A code node |
| `root` | `Root` | `Binary(NodeId)`: a binary. `Module(NodeId)`: the `File` of a module named in a command or a binary's `app`. `Test(NodeId)`: a test `File` |

### Route path

One full path of a route, and the binary that serves it, found by stage 2c. A route has one for each way its mounts lead to an app.

| Field | Type | Meaning |
|---|---|---|
| `route` | `NodeId` | The `Route` |
| `binary` | `NodeId`, optional | The FastAPI binary whose `app` the mounts lead to. Empty when no binary names that app |
| `method` | `HttpMethod` | The route's method |
| `full_path` | text | The prefixes and the local path, joined, with names filled in by stage 2b. A part whose value exists only at run time is written `{?}` |
| `complete` | flag, computed | True when no part is unknown. Worked out from `full_path` when asked, not stored on the value |
| `uses_defaults` | flag | True when a part was filled from a settings default, which the environment may change |
| `providers` | list of `NodeId` | The providers that run for this path: from the route, its handler, each router and app on the chain, and each mount on the chain |
| `tags` | list of text | The tags of the route, its routers and its mounts |

### Unmatched HTTP call

An HTTP client call that stage 2d found, and could not match to exactly one route path. It is kept so that `node` can show it with its candidates.

| Field | Type | Meaning |
|---|---|---|
| `from` | `NodeId` | The node the call is in |
| `site` | `Site` | Where the call is |
| `method` | `HttpMethod` | The method of the call |
| `path` | text | The path as written, with unknown parts as `{?}` |
| `candidates` | list of `NodeId` | The routes whose paths matched. Empty when none did |

### Unmatched message

A producer or consumer call that stage 2f found, and could not match to exactly one declared topic or queue.

| Field | Type | Meaning |
|---|---|---|
| `from` | `NodeId` | The node that sends, or the function or callback that receives |
| `site` | `Site` | Where the call is |
| `direction` | `Send` or `Receive` | |
| `name` | text | The name, with unknown parts as `{?}` |
| `broker` | `NodeId`, optional | The external service the connection names, when known |
| `candidates` | list of `NodeId` | The topics and queues whose names matched. Empty when none did |

### Message payload

A project class carried on a topic or queue, as the code that sends or receives builds or reads it.

| Field | Type | Meaning |
|---|---|---|
| `topic` | `NodeId` | The `Topic` or `Queue` |
| `node` | `NodeId` | The node at the start of the `Sends` or `Receives` edge |
| `direction` | `Send` or `Receive` | |
| `class` | `NodeId` | The class sent or read |

### Rust

```rust
// record/analysis.rs
#[derive(serde::Serialize)]
pub struct InferredType { pub node: NodeId, pub class: NodeId, pub evidence: NonZeroU32 }   // Y3 by type
// `serde::Serialize` by hand: {"type": "binary" | "module" | "test", "node": id}
pub enum Root { Binary(NodeId), Module(NodeId), Test(NodeId) }
pub struct Reach { pub node: NodeId, pub root: Root }
#[derive(serde::Serialize)]
pub struct RoutePath {
    pub route: NodeId, pub binary: Option<NodeId>, pub method: HttpMethod, pub full_path: String,
    pub uses_defaults: bool, pub providers: Vec<NodeId>, pub tags: Vec<String>,
}
impl RoutePath { pub fn is_complete(&self) -> bool; }   // U2 by type: no `{?}` in full_path

/// Route or topic candidates of a call that matched none or several: never exactly one (M2, G2).
#[derive(serde::Serialize)]
#[serde(transparent)]   // a list of ids
pub struct Candidates(Vec<NodeId>);
impl Candidates {
    pub fn new(ids: Vec<NodeId>, rule: RuleId) -> Result<Self, DomainError>;   // any RuleId, used only in the error; M2 or G2 in practice
    pub fn none() -> Self;
    pub fn as_slice(&self) -> &[NodeId];
}
#[derive(serde::Serialize)]
pub struct UnmatchedHttpCall { pub from: NodeId, pub site: Site, pub method: HttpMethod, pub path: String, pub candidates: Candidates }
#[derive(serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum MessageDirection { Send, Receive }   // not `Direction`: that name is the store's Out | In | Both
#[derive(serde::Serialize)]
pub struct UnmatchedMessage {
    pub from: NodeId, pub site: Site, pub direction: MessageDirection, pub name: String,
    pub broker: Option<NodeId>, pub candidates: Candidates,
}
#[derive(serde::Serialize)]
pub struct MessagePayload { pub topic: NodeId, pub node: NodeId, pub direction: MessageDirection, pub class: NodeId }
```

The fieldless enum here, `MessageDirection`, also derives `Copy` and `Hash`, and has `as_str` with its snake-case storage names.

| Enum | Storage names, in variant order |
|---|---|
| `Root` | `binary`, `module`, `test` |
| `MessageDirection` | `send`, `receive` |

## Rules

### Inferred type rules

| Id | Rule | Enforced |
|---|---|---|
| Y1 | `node` is a `Parameter`, `Function`, `Method`, `Field`, `Variable` or `Constant` node, and `class` is a `Class`, `Protocol` or `Enum` node | Graph |
| Y2 | At most one inferred type per node | Graph |
| Y3 | `evidence` is at least 1 | Type |
| Y4 | Every index removes all inferred types and every edge with `resolved_by: Flow`, and writes the ones it computed | Indexer |

### Reach rules

| Id | Rule | Enforced |
|---|---|---|
| H1 | `node` is a code node in the graph. A `Binary` root is a `Binary` node; a `Module` or `Test` root is a `File` node | Graph |
| H2 | No two reach records share `node` and `root` | Graph |
| H3 | Every index removes all reach records and writes the ones it computed | Indexer |

### Route path rules

| Id | Rule | Enforced |
|---|---|---|
| U1 | `route` is a `Route` node. `binary`, when given, is a `Binary` node whose framework is `Fastapi` | Graph |
| U2 | `complete` is true exactly when `full_path` holds no `{?}` | Type |
| U3 | No two route paths share `route`, `binary` and `full_path` | Graph |
| U4 | Every index removes all route paths and writes the ones it computed | Indexer |
| U5 | Every provider is a `Function`, `Method` or `Class` node | Graph |

### Unmatched HTTP call rules

| Id | Rule | Enforced |
|---|---|---|
| M1 | `from` is a node in the graph, and every candidate is a `Route` node | Graph |
| M2 | There is never exactly one candidate: one candidate is a `Requests` edge instead | Build |
| M3 | Every index removes all unmatched HTTP calls and every `Requests` edge, and writes the ones it computed | Indexer |

### Unmatched message rules

| Id | Rule | Enforced |
|---|---|---|
| G1 | `from` is a node in the graph, `broker` is an `ExternalService`, and every candidate is a `Topic` or `Queue` | Graph |
| G2 | There is never exactly one candidate | Build |
| G3 | Every index removes all unmatched messages and every `Sends` and `Receives` edge, and writes the ones it computed | Indexer |

The rule ids `G1` to `G3` name rules. The capability ids `G1` to `G12` in the module's header name capabilities. They are two different lists.

### Message payload rules

| Id | Rule | Enforced |
|---|---|---|
| D1 | `topic` is a `Topic` or `Queue`, `class` is a `Class`, and a `Sends` or `Receives` edge of that direction joins `node` to `topic` | Graph |
| D2 | No two payloads share `topic`, `node`, `direction` and `class` | Graph |
| D3 | Every index removes all payloads and writes the ones it computed | Indexer |

## Behaviour

- `Candidates::new(vec![id], M2)` gives `Rule { rule: M2, .. }`. With `G2` it names `G2`. Zero candidates and two candidates are accepted. `Candidates::none()` gives an empty list.
- `RoutePath::is_complete()` is true for `/v1/invoices/{invoice_id}` and false for `{?}/invoices`.
- An edge with `resolved_by: Flow` must rest on an inferred type. That is rule [E12](./graph-validation.md#rules).

The types keep two of the rules:

| Rule | How the type keeps it |
|---|---|
| U2 | `complete` is not stored. `RoutePath::is_complete()` works it out from `full_path` |
| Y3 | `evidence` is a `NonZeroU32` |

Y1, Y2, H1, H2, U1, U3, U5, M1, G1, D1 and D2 are checked by `Graph::validate` ([graph-validation](./graph-validation.md)). Y4, H3, U4, M3, G3 and D3 are kept by the indexer, which tests them.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| `Candidates::new` given exactly one id | `DomainError::Rule { rule, message }`, where `rule` is the `RuleId` passed in (`M2` or `G2`), printed as `rule <Id>: <message>` | `n/a` |
| A finished graph that breaks a Graph rule of these records | Not an error: `Graph::validate` returns a `RuleViolation` naming the rule | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_m2_refuses_one_candidate` | Unit | `Candidates::new(vec![id], M2)` is refused with M2. Zero and two are accepted |
| `rule_g2_names_its_rule` | Unit | The same with `G2` names G2 |
| `route_path_completeness_follows_the_text` | Unit | `/v1/invoices/{invoice_id}` is complete. `{?}/invoices` is not |
| `rule_y1_refuses_inferred_function_class` | Unit | `validate` returns exactly one violation, Y1 |
| `rule_y2_refuses_second_inferred_type` | Unit | `validate` returns exactly one violation, Y2 |
| `rule_h1_refuses_reach_of_workspace_node` | Unit | `validate` returns exactly one violation, H1 |
| `rule_h2_refuses_duplicate_reach` | Unit | `validate` returns exactly one violation, H2 |
| `rule_u1_refuses_route_path_of_plain_binary` | Unit | `validate` returns exactly one violation, U1 |
| `rule_u3_refuses_duplicate_route_path` | Unit | `validate` returns exactly one violation, U3 |
| `rule_u5_refuses_variable_provider` | Unit | `validate` returns exactly one violation, U5 |
| `rule_m1_refuses_non_route_candidate` | Unit | `validate` returns exactly one violation, M1 |
| `rule_g1_refuses_broker_that_is_a_service` | Unit | `validate` returns exactly one violation, G1 |
| `rule_d1_payload_needs_its_edge` | Unit | `validate` returns exactly one violation, D1 |
| `rule_d2_refuses_duplicate_payload` | Unit | `validate` returns exactly one violation, D2 |

## Out of scope (deferred)

None. Keeping the Indexer rules is deferred at module level: see [README](./README.md#out-of-scope-deferred).

## Open questions

None.
