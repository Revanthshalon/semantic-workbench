# Feature: HTTP call matching

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `W14`
Depends on: [route-paths](./route-paths.md)

## Objective

A Python HTTP client call that names a path can be matched to the route it calls, even when the caller and the route live in different repositories. Stage 2d finds client calls, works out their method and path with the text of 2b, and matches them against the route paths of 2c. Exactly one match is a `Requests` edge; anything else is an unmatched HTTP call with its candidates. A match never creates a runtime link: a cross-project match with no declared link is a warning (ADR 0018). When it is done, ledger's `fetch_invoice` and billing's `test_get_invoice` each have a `Requests` edge to `GET /{invoice_id}`, and the index raises one `HttpCallWithoutLink`.

## Interface

```rust
// src/use_cases/index/http.rs
pub struct HttpOutput { pub edges: Vec<Edge>, pub unmatched: Vec<UnmatchedHttpCall>, pub warnings: Vec<Warning> }
pub fn match_http_calls(graph: &Graph, text: &CarriedText, route_paths: &[RoutePath]) -> HttpOutput;
```

`Requests { method, path }` is graph-model's edge kind; `UnmatchedHttpCall` and `Candidates` are graph-model's records, with rules M1 to M3 ([analysis-records](../graph-model/analysis-records.md)).

Calls recognised:

| Client | Calls |
|---|---|
| `httpx` | `httpx.get`, `post`, `put`, `patch`, `delete`, `head`, `options`, `httpx.request(method, url)`, `httpx.stream(method, url)`, and the same methods on an `httpx.Client` or `httpx.AsyncClient` |
| `requests` | `requests.get` and the same methods, `requests.request(method, url)`, and the same methods on a `requests.Session` |
| `aiohttp` | The same methods on an `aiohttp.ClientSession`, and `ws_connect(url)` |
| FastAPI's `TestClient` | The same methods on `TestClient(app)`, `app` resolving to a node with role `App`, and `websocket_connect(path)` |
| `websockets` | `websockets.connect(url)`, matched to `Websocket` routes |
| The standard library | `urllib.request.urlopen(url)`, and `urllib.request.Request(url, method=...)` |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| HT1 | A call site is an HTTP call when its callee is one of the calls in the table: a module function reached through the file's imports, or a method on a receiver that is a client. A receiver is a client when its class, declared or inferred, is one of the client classes, or it is a name bound to a call of one of them, in the function, at module level or as a field, as python-parsing.md's `client = httpx.Client(...)` shows | Indexer |
| HT2 | The method is the called method's name; for `request(...)` and `stream(...)`, the text of the first argument, when it has text; for `websockets.connect`, `Websocket`; for `Request(url, method=...)`, the text of `method`. A call whose method cannot be worked out is not an HTTP call | Indexer |
| HT3 | The URL is the first positional argument or `url=`, or the second positional argument for `request(...)` and `stream(...)`. Its text comes from 2b, with one copy per caller for a call inside a helper ([FX3](./flow-text.md)) | Indexer |
| HT4 | The path is the URL's text after the scheme and host: `http://billing:8000/v1/invoices` gives `/v1/invoices`, `/v1/invoices` stays. A leading unknown part is taken as the scheme and host. Every other unknown part is `{?}`. A URL with no text at all gives `{?}` | Indexer |
| HT5 | A client created with a `base_url` adds the path part of its text in front, wherever the client was created: in the function, at module level, as a field, or in `__init__` from an argument of the call that created the caller's client object ([FX4](./flow-text.md)) | Indexer |
| HT6 | A call matches a route path when the methods are equal and the paths match segment by segment: equal text matches, a route's `{param}` matches any one segment, the call's `{?}` matches any one segment | Indexer |
| HT7 | A query string and a trailing slash are ignored on both sides | Indexer |
| HT8 | The candidates are narrowed in this order: for `TestClient(app)`, only the route paths of that app; else, when the `http` links of the caller's project and of every binary of that project are not empty, only route paths served by binaries that the linked services run (2d runs before reach, so the caller's own binary is not known); else every route path in the workspace | Indexer |
| HT9 | A call made inside a helper is matched once for each copy 2b carried to a caller, and the edge or unmatched call starts at the copy's owner, at its call to the helper | Indexer |
| HT10 | When exactly one route path matches, the call gives a `Requests` edge from the node the call is in (or the copy's owner) to the route, at the call's site, or at the copy's site for a carried copy ([FX3](./flow-text.md)), with data `method` and the call's `path`, provenance `TreeSitter` and `resolved_by: RouteMatch` | Indexer |
| HT11 | When none or more than one match, the call gives an `UnmatchedHttpCall` with its method, path and the candidate routes ([M2](../graph-model/analysis-records.md)). A call whose path is `{?}` is still listed | Indexer |
| HT12 | When a matched route path's binary belongs to another project than the caller, and the caller's binary or project declares no `http` link to a service that runs that binary, one `HttpCallWithoutLink` warning is raised, with the calling node as subject. Its message is `<caller qualified name> calls <METHOD> <full path>, served by binary <binary> of <project>, and <caller project> declares no http link to a service that runs it; add <links> to the links of <caller project>.`, where `<links>` lists `{service: <service>, stack: <stack>, via: http, binary: <binary>}` for each service that runs the binary, joined by `, ` | Indexer |
| HT13 | A match never creates a `ConnectsTo` edge or any other link | Indexer |

## Behaviour

**Acme Shop.**

| Call | Path | Result |
|---|---|---|
| `httpx.get(f"{BILLING_URL}/v1/invoices/{invoice_id}")` in `ledger.clients.fetch_invoice`, `src/ledger/clients.py:9:34` | `/v1/invoices/{?}` | `Requests` to `GET /{invoice_id}`, `path: "/v1/invoices/{?}"`; ledger declares no `http` links, so all three route paths are candidates and one matches |
| `TestClient(app).get("/v1/invoices/1")` in `tests.test_api.test_get_invoice`, `tests/test_api.py:7:27` | `/v1/invoices/1` | `Requests` to `GET /{invoice_id}`, `path: "/v1/invoices/1"`; only billing's app's routes are candidates |

The route of `fetch_invoice`'s match is served by billing's `api`, another project, and ledger declares no `http` link to service `api` of stack `billing-api`, so the index raises:

```
ledger.clients.fetch_invoice calls GET /v1/invoices/{invoice_id}, served by binary api of billing-api, and ledger-api declares no http link to a service that runs it; add {service: api, stack: billing-api, via: http, binary: api} to the links of ledger-api.
```

There is no unmatched HTTP call in Acme Shop.

**Elsewhere.**

- `httpx.get(os.environ["BILLING_URL"])` gives an unmatched call with path `{?}`.
- A helper `get(path)` called from two functions gives two edges, each from its caller.
- `BillingClient("http://billing/v1").invoice(7)`, where `invoice` calls `self.http.get(f"/invoices/{invoice_id}")` on a client built with `base_url=base_url`, matches `/v1/invoices/{?}`.
- Two apps serving `GET /health` and a call to `/health` with no link: an unmatched call with both candidates. With an `http` link to one of them: a `Requests` edge to it.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_ht1_httpx_function` | Unit | `httpx.get("/x")` matching `GET /x` gives a `Requests` edge |
| `rule_ht1_requests_session_method` | Unit | `s = requests.Session(); s.post("/x")` matches `POST /x` |
| `rule_ht1_aiohttp_session` | Unit | `aiohttp.ClientSession().get("/x")` bound once matches |
| `rule_ht1_websockets_connect` | Unit | `websockets.connect("ws://h/ws")` matches a `Websocket` route `/ws` |
| `rule_ht1_urllib_request` | Unit | `urllib.request.Request("http://h/x", method="PUT")` matches `PUT /x` |
| `rule_ht1_testclient_needs_an_app` | Unit | `TestClient(not_an_app).get("/x")` is not an HTTP call |
| `rule_ht2_request_method_from_text` | Unit | `httpx.request("POST", "/x")` matches `POST /x` |
| `rule_ht4_host_is_dropped` | Unit | `"http://billing:8000/v1/invoices"` gives `/v1/invoices` |
| `rule_ht4_leading_unknown_is_the_host` | Unit | `f"{URL}/v1/x"` with `URL` unknown gives `/v1/x` |
| `rule_ht5_base_url_is_prefixed` | Unit | `httpx.Client(base_url="http://h/v1").get("/x")` gives `/v1/x` |
| `rule_ht6_template_matches_a_param` | Unit | `/v1/invoices/{?}` matches `/v1/invoices/{invoice_id}` |
| `rule_ht7_query_string_is_ignored` | Unit | `/v1/invoices?x=1` matches `/v1/invoices` |
| `rule_ht7_trailing_slash_is_ignored` | Unit | `/v1/invoices` matches `/v1/invoices/` |
| `rule_ht8_declared_link_narrows_two_candidates_to_one` | Unit | Two apps serve `/health`; an `http` link to one gives one `Requests` edge |
| `rule_ht9_helper_called_from_two_places` | Unit | Two edges, each from its caller at its call to the helper |
| `rule_ht9_client_class` | Unit | The `BillingClient` example matches `/v1/invoices/{?}` |
| `rule_ht10_requests_edge_data` | Unit | Data `method == Get`, `path == "/v1/invoices/1"`, `RouteMatch`, `TreeSitter` |
| `rule_ht11_two_candidates_with_no_link_are_unmatched` | Unit | An `UnmatchedHttpCall` with both routes as candidates |
| `rule_ht11_environment_url_is_unmatched` | Unit | With routes `GET /a` and `GET /b`, `httpx.get(os.environ["URL"])` gives an `UnmatchedHttpCall` with `method == Get`, `path == "{?}"` and candidates `[GET /a, GET /b]` |
| `rule_ht12_cross_project_match_without_link_warns` | Unit | One `HttpCallWithoutLink` with the message above |
| `rule_ht12_same_project_match_does_not_warn` | Unit | A test calling its own project's app raises nothing |
| `rule_ht13_no_link_is_created` | Unit | The output holds no `ConnectsTo` edge |
| `acme_http_matches` | Unit | The two `Requests` edges and the one warning above, and no unmatched call |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| gRPC and GraphQL | Later | They come with the frameworks that serve them |
| Callers in TypeScript | R2 | With TypeScript parsing |
| A helper chain deeper than `analysis.flow_rounds` | Not planned | The copies stop there and `FlowRoundLimit` says so |

## Open questions

| Question | Blocks |
|---|---|
| `fetch_invoice`'s path holds its own parameter `invoice_id`. Whether its `Requests` edge starts at `fetch_invoice` (as python-parsing.md's Acme answer says) or at its caller `add_entry` depends on [flow-text](./flow-text.md)'s open question on when text is carried | `acme_http_matches` |
| `HttpCallWithoutLink` is raised once per matched call; is it raised once per caller and route, or per call site, when one function calls the same route twice? | HT12 counts |
| How is a method's text turned into an `HttpMethod`: is `"post"` the same as `"POST"`? python-parsing.md says only "the first argument of `request(...)` when that is text" | HT2 |
| Do `websocket_connect(path)` on a `TestClient` and `ws_connect(url)` on an `aiohttp.ClientSession` have method `Websocket`? python-parsing.md says only that `websockets.connect` is matched to `WEBSOCKET` routes | HT2 for those calls |
| Which method do `urlopen(url)` and `Request(url)` with no `method=` have? python-parsing.md does not say | HT2 for those calls |
