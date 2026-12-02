# Feature: API and event contracts

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q13`, `Q14`
Depends on: [impact](./impact.md), [tests-to-run](./tests-to-run.md)

## Objective

A class used by a route, or carried on a topic or queue, is a contract between projects: changing it changes what other projects send and receive. When `impact` is asked about such a class, or a field of one, it adds an API contract section, the routes whose request or response uses the class, their full paths and everything that calls them, and an event contract section, the topics and queues that carry it and the code that sends and handles it. When it is done, `impact` on `Invoice` fills both sections, and a class no route uses and no topic carries has neither.

## Interface

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct ApiContract { pub class: Location, pub routes: Vec<ContractRoute> }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct ContractRoute {
    pub route: Location, pub paths: Vec<RoutePath>, pub side: Side, pub via_fields: Vec<String>,
    pub callers: Vec<Consumer>, pub tests: Vec<TestCase>,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum Side { Request, Response }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum Consumer { Code(Location), DeclaredLink { from: Location } }   // a declared link has no call site

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct EventContract { pub class: Location, pub channels: Vec<ContractChannel> }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct ContractChannel {
    pub topic: Location, pub broker: Location,
    pub senders: Vec<(Location, Location)>,    // the sending node, the class it sends
    pub handlers: Vec<(Location, Location)>,   // the handling node, the class it reads
    pub mismatch: bool,
}
```

They fill `ImpactResult::api_contract` and `ImpactResult::event_contract` ([impact](./impact.md)). Route paths and payloads are read through [reading-analysis](../storage/reading-analysis.md). `TestCase` is [tests-to-run](./tests-to-run.md)'s. The routes, channels, callers and senders and handlers are sorted as [QY3](./query-results.md#rules) says: nodes and locations in location order, `tests` by test id, `paths` by full path.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY42 | `api_contract` is filled when the node is a class, or a field of one, used by a route: in the request, when a handler parameter is typed with it; in the response, through the route's `response_model` (`Returns`) or the handler's return annotation; or nested, as the type of a field of a model a route uses. Nesting through fields is followed up to 5 levels, and `via_fields` is the chain of field names that leads to the class | Command |
| QY43 | Each contract route lists its full paths and binaries, its side, its callers and its tests. Callers are the sources of `Requests` edges into the route, in any project, tests included, and the declared `http` links (`ConnectsTo` with `Protocol::Http`) to the services that run the route's binary, as `Consumer::DeclaredLink`, since their call site is unknown. A test function among the callers is also listed in `tests` as its pytest node id | Command |
| QY44 | `event_contract` is filled when the node is a class, or a field of one, carried as a payload of a topic or queue, directly or nested through fields up to 5 levels. Each channel lists its broker, the `Sends` edges into it with the class each sends, and the `Receives` edges with the class each handler reads. `mismatch` is true when a sender and a handler of the channel use different classes | Command |
| QY45 | A class no route uses and no topic or queue carries has `api_contract == None` and `event_contract == None` | Command |

## Behaviour

**Invoice's API contract.** `impact` on `Invoice` lists `GET /v1/invoices/{invoice_id}`, side `Response`, served by billing's `api`. It is called by ledger's `fetch_invoice` and by `test_get_invoice` as `Consumer::Code`, and by web-app's `admin` as `Consumer::DeclaredLink`, and tested by `tests/test_api.py::test_get_invoice` (QY42, QY43). The usage guide lists tests among the code that calls a route.

**Nested.** With `class InvoiceList` holding `items: list[Invoice]`, added to the test's fixture and used by a route, `Invoice` gives that route with `via_fields == ["items"]`. A class six fields deep is not followed (QY42).

**Invoice's event contract.** `kafka/invoice.created` on broker `kafka`, sent by `send_invoice` with `Invoice`, handled by `run_consume` with `Invoice`, `mismatch == false` (QY44).

**Disagreeing sides.** A handler that reads another class from the same topic, added to the test's fixture, gives `mismatch == true` (QY44).

**No contract.** `InvoiceRepo` gives both sections `None` (QY45).

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `invoice_api_contract` | Unit | `GET /v1/invoices/{invoice_id}`, `Response`, served by `api`. Called by ledger's `fetch_invoice`, by web-app's `admin` as a declared link, tested by `test_get_invoice` (QY42, QY43) |
| `nested_model_is_followed_up_to_five_levels` | Unit | `Invoice` inside `InvoiceList.items` gives the route of `InvoiceList`, with `via_fields == ["items"]`. A sixth level is not followed (QY42) |
| `invoice_event_contract` | Unit | `kafka/invoice.created` on `kafka`, sent by `send_invoice`, handled by `run_consume`, both with `Invoice` (QY44) |
| `sender_and_handler_disagreeing_are_flagged` | Unit | A handler reading another class gives `mismatch == true` (QY44) |
| `class_used_by_no_route_has_no_contract` | Unit | Both sections are `None` (QY45) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| The event contract lists "the declared links that publish and subscribe" to each channel, but `ContractChannel` has no field for them | `ContractChannel`'s final fields |
| What fills `api_contract` when the node is a field: the field's own class, or the class that holds it | QY42 for fields |
| Example-workspace also names `POST /v1/invoices/` with response `Invoice`; whether `acme()` holds that route, and so whether `invoice_api_contract` expects one route or two | `invoice_api_contract` |
