# Feature: Reading analysis

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S2`
Depends on: [store-port](./store-port.md), [memory-store](./memory-store.md)

## Objective

These reads give what stage 2 computed about a node: its inferred type, the reach roots that reach it or that it reaches, a route's full paths, the HTTP calls and messages that matched no single target, and the payloads of a topic or a class. `node` and `impact` show them. When this feature is done, each read below answers as described on both stores.

## Interface

```rust
fn inferred_type(&self, node: &NodeId) -> Result<Option<InferredType>, StoreError>;
fn reached_by(&self, node: &NodeId) -> Result<Vec<Root>, StoreError>;
fn reached_from(&self, root: &Root) -> Result<Vec<NodeId>, StoreError>;
fn route_paths(&self, route: &NodeId) -> Result<Vec<RoutePath>, StoreError>;
fn route_paths_provided_by(&self, provider: &NodeId) -> Result<Vec<RoutePath>, StoreError>;
fn unmatched_http_calls(&self, node: &NodeId) -> Result<Vec<UnmatchedHttpCall>, StoreError>;
fn unmatched_messages(&self, node: &NodeId) -> Result<Vec<UnmatchedMessage>, StoreError>;
fn payloads(&self, of: &NodeId) -> Result<Vec<MessagePayload>, StoreError>;
```

| Operation | Returns | Served by |
|---|---|---|
| `inferred_type(node)` | The inferred type of a parameter, a function's return, a field or a name, or `None` | The primary key of `inferred_types` |
| `reached_by(node)` | Every reach root that reaches the node | The primary key of `reach` |
| `reached_from(root)` | Every node the reach root reaches | `reach_root` |
| `route_paths(route)` | Every route path of the route, each with its binary, method, full path, `uses_defaults`, tags and providers | `route_paths_identity`, `route_path_providers` |
| `route_paths_provided_by(provider)` | Every route path that lists `provider` among its providers: the route paths a provider runs for, each whole, with all its providers | `route_path_providers_provider` |
| `unmatched_http_calls(node)` | Every unmatched HTTP call whose `from` is the node | `unmatched_http_calls` |
| `unmatched_messages(node)` | Every unmatched message whose `from` is the node | `unmatched_messages` |
| `payloads(of)` | Every payload whose `topic` is `of`, or whose `class` is `of` | The primary key of `message_payloads`, `message_payloads_class` |

Every `Vec` is a set: no order is promised, and a store test compares as sets ([store-port](./store-port.md#behaviour)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST28 | `payloads(of)` returns every payload whose topic is `of`, for a topic or a queue, and every payload whose class is `of`, for a class, each once | Indexer |

## Behaviour

On the seeded `acme()`:

- **Inferred type.** `inferred_type(r)`, for `r` in `process`, is `InferredType { node: r, class: InvoiceRepo, evidence: 2 }`. The fixture `repo` has the inferred return `InvoiceRepo`, evidence `1`. A node with no inferred type gives `None`.
- **Reach.** `reached_by` of the file `routes/invoices.py` is billing's `api` binary and the test `test_api.py`, and not `worker`. `reached_by` of the handler `get_invoice` also holds ledger's `api`. `reached_from(Root::Binary(worker))` holds `services.py` and not `routes/invoices.py`.
- **Route paths.** `route_paths` of `GET /{invoice_id}` is one route path: `GET /v1/invoices/{invoice_id}`, complete, binary `api`.
- **Unmatched calls.** A node with no unmatched HTTP call or message gives an empty `Vec`.
- **Payloads.** `payloads(kafka/invoice.created)` gives the payload of `send_invoice` (direction `Send`) and of `run_consume` (direction `Receive`), each with class `Invoice`. `payloads(Invoice)` gives the same two.

## Errors

None beyond the reads' common errors in [store-port](./store-port.md#errors).

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `inferred_type_of_r` | Store | On `acme()`, `inferred_type(r)` has class `InvoiceRepo` and evidence `2` |
| `inferred_type_of_untyped_node_is_none` | Store | `inferred_type` of Class `Invoice` is `None` |
| `reached_by_of_routes_file` | Store | On `acme()`, `reached_by` of `routes/invoices.py` holds `Binary(api)` of `billing-api` and `Test(test_api.py)`, and not `Binary(worker)` |
| `reached_by_of_handler_crosses_projects` | Store | `reached_by` of `get_invoice` holds `Binary(api)` of `ledger-api` |
| `reached_from_worker` | Store | `reached_from(Binary(worker))` holds `services.py` and not `routes/invoices.py` |
| `route_paths_of_get_invoice` | Store | One route path, `GET /v1/invoices/{invoice_id}`, `is_complete()`, binary `api` |
| `route_paths_provided_by_a_provider` | Store | On `acme()`, for one provider of the route path `GET /v1/invoices/{invoice_id}`, `route_paths_provided_by` holds that route path with every provider it lists; for Class `Invoice`, which provides no route, it is empty |
| `unmatched_http_calls_of_a_node` | Store | A seeded `UnmatchedHttpCall` from a node, with candidates empty, is returned for that node and for no other |
| `unmatched_messages_of_a_node` | Store | A seeded `UnmatchedMessage` with a broker is returned for its node, broker included |
| `payloads_of_topic_and_class` | Store | `payloads(kafka/invoice.created)` and `payloads(Invoice)` each give the `Send` payload of `send_invoice` and the `Receive` payload of `run_consume` (ST28) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| How `node` and `impact` show these | `queries` ([node-view](../queries/node-view.md), [impact](../queries/impact.md), [contracts](../queries/contracts.md)) | The store returns records |

## Open questions

| Question | Blocks |
|---|---|
| Does `payloads(of)` also match `node`, the sender or receiver, so that `payloads(send_invoice)` works? storage-model.md says only "of a topic or of a class" | ST28 |
