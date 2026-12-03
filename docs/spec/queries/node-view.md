# Feature: Node and file views

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q2`
Depends on: [node-ref](./node-ref.md), [source-blocks](./source-blocks.md), [callers-callees](./callers-callees.md)

## Objective

`node` shows one node: its kind, scope, origin and data, its source, what it directly calls and is called by, and what stage 2 worked out about it, by kind. `file` (the command `node --file`) shows one file: its lines with numbers, and the nodes it holds. These are how a reader, or an AI tool, reads one thing in full after `search` or `explore` pointed at it. When it is done, `node` returns a `NodeView` with `details` for every kind in the table below, and `file` returns the lines it was asked for.

## Interface

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct NodeView {
    pub node: Node, pub location: Location, pub source: Option<SourceBlock>,
    pub callers: Vec<Call>, pub callees: Vec<Call>, pub details: NodeDetails,
}

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct FileView { pub file: FileRef, pub start_line: u32, pub lines: Vec<String>, pub state: SourceState, pub nodes: Vec<Location> }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum NodeDetails {
    Code { reached_by: Vec<Root>, inferred: Option<InferredType> },
    Function { reached_by: Vec<Root>, inferred_return: Option<InferredType>, http_calls: Vec<HttpCall>, messages: Vec<MessageUse> },
    Route { reached_by: Vec<Root>, paths: Vec<RoutePath>, callers: Vec<Location> },
    Binary { framework: Framework, framework_source: FrameworkSource, app: Option<String>, commands: Vec<Location>, reaches: ReachCount },
    Command { options: Vec<String>, handler: Option<Location>, services: Vec<Location> },
    Topic { senders: Vec<MessageUse>, handlers: Vec<MessageUse>, payloads: Vec<Location> },
    Project { language: Language },
    Plain,
}

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum HttpCall {
    Matched { route: Location, path: String, site: Site },
    Unmatched { path: String, site: Site, candidates: Vec<Location> },
}

pub fn node_details<S: GraphStore>(store: &S, node: &Node) -> Result<NodeDetails, QueryError>;

pub fn node<S: GraphStore, F: Files>(
    ctx: &QueryContext<S, F>, node: &NodeRef, with_source: bool,
) -> Result<Answer<NodeView>, QueryError>;

pub fn file<S: GraphStore, F: Files>(
    ctx: &QueryContext<S, F>, file: &FileRef, offset: Option<u32>, limit: Option<u32>,
) -> Result<Answer<FileView>, QueryError>;
```

Every list in `NodeDetails` is sorted as [QY3](./query-results.md#rules) says: nodes, locations and roots in location order, `paths` by full path, `options` in byte order, `http_calls` by site. `NodeDetails` has no `None` variant ([graph-model's enum rules](../graph-model/README.md#how-the-types-are-written)); a kind with nothing more to show gets `Plain`. `Root`, `InferredType` and `RoutePath` are [analysis-records](../graph-model/analysis-records.md)'; `Framework` and `FrameworkSource` are [node-data](../graph-model/node-data.md)'s. The stage 2 reads are [reading-analysis](../storage/reading-analysis.md)'s. `file`'s `offset` is a 1-based line number, default 1, minimum 1 ([QY56](./budgets.md#rules)); its `limit` is 2,000 lines by default, 1 to 2,000 ([budgets](./budgets.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY24 | `node` returns the node, its location, its source unless `with_source` is false, its direct callers and callees (as [QY27](./callers-callees.md#rules) at depth 1), and its `details` | Command |
| QY25 | `details` holds, by kind: for any code node, `reached_by`, the binaries, named modules and tests that may run it; for a parameter, field or variable, `inferred`, the class worked out and its evidence, when all evidence agrees; for a function, `inferred_return`, its HTTP calls (each matched route, or the candidates of a call matched to none or several) and the topics and queues it sends to or handles; for a route, its full paths with the binaries that serve them, and its callers over HTTP (`Requests`); for a binary, its framework, where that came from, its app, its commands and how many files and nodes it reaches; for a command, its options, its handler and the services that `Invokes` it; for a topic or queue, the code that sends to it and handles it, and the classes they carry; for a project, its language | Command |
| QY26 | `file` returns the file's lines from `offset`, at most `limit` of them, with their state as [QY15](./source-blocks.md#rules) defines, and every node the file holds | Command |

## Behaviour

**A function.** `node` on `billing-api:billing.worker.send_invoice` gives its lines, one callee, `Invoice`, and `details: Function` whose `messages` show that it sends to `kafka/invoice.created` (QY24, QY25).

**Without source.** `with_source == false` leaves `source` as `None` (QY24).

**A route.** `GET /{invoice_id}` gives one path, `GET /v1/invoices/{invoice_id}`, complete, served by billing's `api`, and the callers ledger's `fetch_invoice` and `test_get_invoice` (QY25). A path part the code computes is `{?}` and that path is not complete.

**A parameter.** `r` of `process` gives `inferred: InvoiceRepo`, evidence 2 (QY25).

**Reach.** `services.py` is reached by `worker` and the test file `test_services.py` (QY25).

**HTTP calls.** `fetch_invoice` has one matched call. A call with two candidate routes, added to the test's fixture, shows both as `Unmatched` candidates (QY25).

**A binary.** Billing's `api` shows `Fastapi`, app `billing.api.app`, source `Dockerfile`. Ledger's `consumer` shows three commands (QY25).

**A command.** `ledger-consumer run` shows handler `run_consume` and service `consumer`. `ledger-consumer replay` shows option `--from` and no service (QY25).

**A topic.** `kafka/invoice.created` shows sender `send_invoice`, handler `run_consume` and payload `Invoice` (QY25).

**A file.** `file` on `billing-api:src/billing/worker.py` lists `send_invoice` among its nodes. With `offset 2, limit 2` it gives lines 2 and 3 (QY26). A file longer than `limit` lines is cut, with a `truncated` note ([QY2](./query-results.md#rules)).

**A file gone from disk.** `node` still gives the node's details, with a `Missing` source block, and no error ([QY15](./source-blocks.md#rules)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The node is not found or is ambiguous | `QueryError::NotFound`, `QueryError::Ambiguous` ([QY9](./node-ref.md#rules)) | `n/a` |
| `file` names a file with no record | `QueryError::NotFound { asked }` | `n/a` |
| Never indexed | `QueryError::Store(StoreError::NotIndexed)` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `node_view_has_source_and_direct_calls` | Unit | `send_invoice` has its lines and one callee, `Invoice` (QY24) |
| `node_view_without_source` | Unit | `with_source == false` gives `source == None` (QY24) |
| `route_shows_full_paths_and_binaries` | Unit | `GET /{invoice_id}`: one path, `GET /v1/invoices/{invoice_id}`, complete, served by billing's `api` (QY25) |
| `route_shows_its_http_callers` | Unit | Ledger's `fetch_invoice` and `test_get_invoice` (QY25) |
| `parameter_shows_its_inferred_type` | Unit | `r` of `process`: `InvoiceRepo`, evidence 2 (QY25) |
| `code_node_shows_reached_by` | Unit | `services.py`: `worker` and the test file `test_services.py` (QY25) |
| `function_shows_http_calls_and_messages` | Unit | `fetch_invoice` has one matched call; `send_invoice` sends to `kafka/invoice.created` (QY25) |
| `unmatched_http_call_lists_its_candidates` | Unit | A call with two candidate routes, added to the test's fixture, shows both (QY25) |
| `binary_shows_framework_commands_and_reach` | Unit | Billing's `api`: `Fastapi`, `billing.api.app`, source `Dockerfile`. Ledger's `consumer`: three commands (QY25) |
| `command_shows_options_handler_and_services` | Unit | `ledger-consumer run`: handler `run_consume`, service `consumer`. `ledger-consumer replay`: option `--from`, no service (QY25) |
| `topic_shows_senders_handlers_and_payloads` | Unit | `send_invoice`, `run_consume`, payload `Invoice` (QY25) |
| `project_shows_its_language` | Unit | `billing-api` gives `Project { language: Python }` (QY25) |
| `node_with_missing_file_gives_details_and_no_error` | Unit | A node whose file was deleted gives its details and a `Missing` block (QY24) |
| `file_view_lists_its_nodes` | Unit | `worker.py` holds `send_invoice` (QY26) |
| `file_view_respects_offset_and_limit` | Unit | Lines 2 and 3 of the file for `offset 2, limit 2` (QY26) |
| `file_view_with_no_offset_starts_at_line_one` | Unit | `offset = None` gives the same lines as `offset = Some(1)`, starting at line 1 ([QY56](./budgets.md#rules)) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The text layout of a node or file view | `command-line` | Rendering |

## Open questions

| Question | Blocks |
|---|---|
| The fields of `MessageUse` and `ReachCount`. The sources name them without fields | `NodeDetails::Function`, `Topic` and `Binary` |
| Whether a node view's direct callers and callees have a limit, and which | QY24 on a node with many callers |
| Which variant a `Method` gets (`Function` or `Code`), and which a `Class` gets | `details` for methods and classes |
| Whether `file`'s view is cut by `explore`'s per-file character budget as well as by lines | `file` on long lines |
