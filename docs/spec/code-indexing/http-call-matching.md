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
pub fn match_http_calls(graph: &Graph, text: &CarriedText, route_paths: &[RoutePath], hosts: &HostIndex) -> HttpOutput;
```

`HostIndex` and `HostResolution` are defined in [networks](../workspace-indexing/networks.md#rules) (WN8, WN9). `hosts` is built once from the graph before 2d runs.

`Requests { method, path }` is graph-model's edge kind; `UnmatchedHttpCall` and `Candidates` are graph-model's records, with rules M1 to M3 ([analysis-records](../graph-model/analysis-records.md)).

Calls recognised. A client is recognised by its name, read through the file's `Import` nodes: an alias (`import httpx as h`), `from x import y` and a module attribute (`import urllib.request` then `urllib.request.urlopen`) all lead to the same path. The paths are `requests` (module functions and `requests.Session`), `httpx` (module functions, `httpx.Client` and `httpx.AsyncClient`), `aiohttp.ClientSession`, `urllib.request.urlopen`, and `TestClient` of `fastapi.testclient` or `starlette.testclient`. Any other name is not an HTTP client:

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
| HT1 | A call site is an HTTP call when its callee is one of the calls in the table: a module function reached through the file's imports, or a method on a receiver that is a client. A receiver is a client when its class, declared or inferred, is one of the client classes, or it is a name bound once to a call of one of them, in the same scope or at module level, or as a field, as python-parsing.md's `client = httpx.Client(...)` shows; or it is a parameter of a pytest test that names a fixture, when the fixture's inferred return ([pytest-fixtures](./pytest-fixtures.md)) is one of the client classes. A name bound more than once is not followed | Indexer |
| HT2 | The method is the called method's name; for `request(...)` and `stream(...)`, the text of the first argument, when it has text; for `websockets.connect`, `Websocket`; for `Request(url, method=...)`, the text of `method`; for `urlopen(url)` and `Request(url)` with no `method=`, `GET`, or `POST` when `data=` is given. A method is matched case-insensitively and written in uppercase, so `"post"` and `"POST"` are `POST`. A call whose method cannot be worked out is not an HTTP call | Indexer |
| HT3 | The URL is the first positional argument or `url=`, or the second positional argument for `request(...)` and `stream(...)`. Its text comes from 2b, with one copy per caller for a call inside a helper ([FX3](./flow-text.md)) | Indexer |
| HT4 | The path is the URL's text after the scheme and host: `http://billing:8000/v1/invoices` gives `/v1/invoices`, `/v1/invoices` stays. A leading unknown part is taken as the scheme and host. Every other unknown part is `{?}`. A URL with no text at all gives `{?}` | Indexer |
| HT5 | A client created with a `base_url` adds the path part of its text in front, wherever the client was created: in the function, at module level, as a field, or in `__init__` from an argument of the call that created the caller's client object ([FX4](./flow-text.md)) | Indexer |
| HT6 | A call matches a route path when the methods are equal and the paths match segment by segment: equal text matches, a route's `{param}` matches any one segment, the call's `{?}` matches any one segment | Indexer |
| HT7 | A query string and a trailing slash are ignored on both sides | Indexer |
| HT8 | The candidates are narrowed in this order: for `TestClient(app)`, only the route paths of that app; else, when the call's host is known and resolves to services (HT15), only route paths served by binaries that those services run, when that step leaves a match; else, when the `http` links of the caller's project and of every binary of that project are not empty, only route paths served by binaries that the linked services run (2d runs before reach, so the caller's own binary is not known); else every route path in the workspace | Indexer |
| HT9 | A call made inside a helper is matched once for each copy 2b carried to a caller, and the edge or unmatched call starts at the copy's owner, at its call to the helper | Indexer |
| HT10 | When exactly one route path matches, the call gives a `Requests` edge from the node the call is in (or the copy's owner) to the route, at the call's site, or at the copy's site for a carried copy ([FX3](./flow-text.md)), with data `method` and the call's `path`, provenance `TreeSitter` and `resolved_by: RouteMatch` | Indexer |
| HT11 | When none or more than one match, the call gives an `UnmatchedHttpCall` with its method, path and the candidate routes ([M2](../graph-model/analysis-records.md)). A call whose path is `{?}` is still listed | Indexer |
| HT12 | When a matched route path's binary belongs to another project than the caller, and the caller's binary or project declares no `http` link to a service that runs that binary, one `HttpCallWithoutLink` warning is raised, with the calling node as subject. Its message is the `HttpCallWithoutLink` template of [warnings-and-checkouts](../graph-model/warnings-and-checkouts.md#messages) | Indexer |
| HT13 | A match never creates a `ConnectsTo` edge or any other link | Indexer |
| HT14 | The host is the URL's text between the scheme and the first `:` or `/`, when that part is known text. A host made from an unknown part, as in `f"{os.environ['BILLING_URL']}/v1/..."` (an environment value has no text), is unknown. A client's `base_url` (HT5) gives the host the same way. A URL with no scheme (`/v1/invoices`) has no host | Indexer |
| HT15 | When the host is known and `HostIndex::resolve(caller project, host)` gives `Services(s)`, only route paths served by binaries that the services in `s` run are candidates. `NoServices` and `Unknown` skip this step, and HT8's link and workspace steps apply as before. When no route path served by those binaries matches the call (HT6, HT7), the host step is dropped for that call and HT8's later steps apply as if the host were `Unknown`. Narrowing only picks among real matches; it never turns a matchable call into an unmatched one. The step never creates a link ([ADR 0025](../../adrs/0025-hosts-in-code-are-resolved-through-shared-networks.md)) | Indexer |
| HT16 | When HT15 kept the host step (a match was found among the resolved services), HT12's `<links>` lists only the services in `s` that run the binary | Indexer |

## Behaviour

**Acme Shop.**

| Call | Path | Result |
|---|---|---|
| `httpx.get(f"{BILLING_URL}/v1/invoices/{invoice_id}")` in `ledger.clients.fetch_invoice`, `src/ledger/clients.py:9:34` | `/v1/invoices/{?}` | `Requests` to `GET /{invoice_id}`, `path: "/v1/invoices/{?}"`; ledger declares no `http` links; the host `api` narrows the candidates to the routes of billing's and ledger's `api`, and one matches |
| `TestClient(app).get("/v1/invoices/1")` in `tests.test_api.test_get_invoice`, `tests/test_api.py:7:27` | `/v1/invoices/1` | `Requests` to `GET /{invoice_id}`, `path: "/v1/invoices/1"`; only billing's app's routes are candidates |

The route of `fetch_invoice`'s match is served by billing's `api`, another project, and ledger declares no `http` link to service `api` of stack `billing-api`, so the index raises:

```
ledger.clients.fetch_invoice calls GET /v1/invoices/{invoice_id}, served by binary api of billing-api, and ledger-api declares no http link to a service that runs it; add {service: api, stack: billing-api, via: http, binary: api} to the links of ledger-api.
```

There is no unmatched HTTP call in Acme Shop. `fetch_invoice` builds its URL from the module constant `BILLING_URL = "http://api:8000"`, so its host is `api`. From ledger-api, `api` resolves to two services, billing's `api` and ledger's own `api`, both on `acme-backbone`. HT15 narrows the candidates to the routes of the binaries those two services run. Ledger's app serves only `POST /entries`, so `GET /v1/invoices/{?}` still matches one route, billing's `GET /{invoice_id}`: the same `Requests` edge. HT16 lists only billing's `api` in the warning's `<links>`, since it is the only resolved service that runs the matched binary. The result is unchanged, but the host narrows to two services and the path picks one.

**With a literal host.**

| Call | Result |
|---|---|
| `httpx.get("http://api:8000/v1/invoices/1")` from a project whose service shares a network with billing's `api` | The host `api` resolves to billing's `api` service. Only billing's route paths are candidates, and `GET /{invoice_id}` matches. The warning lists only `api` |
| `httpx.get("https://api.stripe.com/v1/charges")` | The host resolves to `Unknown` (no service has it), so HT15 is skipped and every route path is a candidate. None matches: an unmatched call |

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
| `rule_ht1_import_alias` | Unit | `import httpx as h; h.get("/x")` matches `GET /x` |
| `rule_ht1_from_import_name` | Unit | `from requests import get; get("/x")` matches `GET /x` |
| `rule_ht1_unrelated_get_is_not_an_http_call` | Unit | `cache.get("/x")` with `cache` not a client gives no `Requests` edge and no unmatched call |
| `rule_ht1_client_assigned_once_is_followed` | Unit | `c = httpx.AsyncClient(); await c.get("/x")` in one function matches `GET /x` |
| `rule_ht1_module_level_client_is_followed` | Unit | `client = httpx.Client()` at module level and `client.post("/x")` in a function match `POST /x` |
| `rule_ht1_client_rebound_is_not_followed` | Unit | `c = httpx.Client()` then `c = other()` then `c.get("/x")` gives no HTTP call |
| `rule_ht1_fixture_client_is_followed` | Unit | A fixture returning `TestClient(app)` and `def test_x(client): client.get("/x")` matches `GET /x` of that app |
| `rule_ht1_starlette_testclient` | Unit | `from starlette.testclient import TestClient; TestClient(app).get("/x")` is an HTTP call |
| `rule_ht1_testclient_needs_an_app` | Unit | `TestClient(not_an_app).get("/x")` is not an HTTP call |
| `rule_ht2_request_method_from_text` | Unit | `httpx.request("POST", "/x")` matches `POST /x` |
| `rule_ht2_method_text_is_case_insensitive` | Unit | `httpx.request("post", "/x")` has `method == Post` and matches `POST /x` |
| `rule_ht2_urlopen_defaults_to_get` | Unit | `urllib.request.urlopen("http://h/x")` matches `GET /x` |
| `rule_ht2_urlopen_with_data_is_post` | Unit | `urlopen("http://h/x", data=b"")` matches `POST /x` |
| `rule_ht2_request_without_method_defaults_to_get` | Unit | `urllib.request.Request("http://h/x")` matches `GET /x` |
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
| `rule_ht12_cross_project_match_without_link_warns` | Unit | One `HttpCallWithoutLink` whose message is the Acme text of `acme_http_call_without_link_message` in [warnings-and-checkouts](../graph-model/warnings-and-checkouts.md#success-criteria) (HT12) |
| `rule_ht12_same_project_match_does_not_warn` | Unit | A test calling its own project's app raises nothing |
| `rule_ht14_host_is_the_text_before_the_port` | Unit | `"http://api:8000/v1/x"` has host `api`; `"http://api/v1/x"` has host `api` |
| `rule_ht14_unknown_part_makes_the_host_unknown` | Unit | `f"{os.environ['BILLING_URL']}/v1/x"` has no known host |
| `rule_ht14_module_constant_gives_the_host` | Unit | `BILLING_URL = "http://api:8000"` then `f"{BILLING_URL}/v1/x"` has host `api` |
| `rule_ht14_base_url_gives_the_host` | Unit | `httpx.Client(base_url="http://api:8000").get("/x")` has host `api` |
| `rule_ht15_resolved_host_narrows_candidates` | Unit | Two apps serve `/health`; the host names the service that runs one: one `Requests` edge, with no declared link |
| `rule_ht15_no_services_skips_the_step` | Unit | A caller project with no service: the host is ignored and the old steps apply |
| `rule_ht15_unknown_host_skips_the_step` | Unit | `"https://api.stripe.com/v1/charges"` leaves every route path as a candidate and gives an unmatched call |
| `rule_ht15_localhost_is_never_resolved` | Unit | `"http://localhost:8000/x"` does not narrow |
| `rule_ht15_no_match_among_resolved_falls_back` | Unit | The host `api` resolves to a service whose routes do not match the path; another app serves it: the call matches that route through the later steps |
| `rule_ht15_no_link_is_created` | Unit | A resolved host adds no `ConnectsTo` edge |
| `rule_ht16_warning_lists_only_resolved_services` | Unit | Two services run the binary; only the one the host named is in `<links>` |
| `rule_ht13_no_link_is_created` | Unit | The output holds no `ConnectsTo` edge |
| `acme_http_matches` | Unit | The two `Requests` edges and the one warning above, and no unmatched call; `fetch_invoice`'s host `api` narrows to billing's and ledger's `api` (HT15) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| gRPC and GraphQL | Later | They come with the frameworks that serve them |
| Callers in TypeScript | R2 | With TypeScript parsing |
| A helper chain deeper than `analysis.flow_rounds` | Not planned | The copies stop there and `FlowRoundLimit` says so |

## Open questions

| Question | Blocks |
|---|---|
| `HttpCallWithoutLink` is raised once per matched call; is it raised once per caller and route, or per call site, when one function calls the same route twice? | HT12 counts |
| Do `websocket_connect(path)` on a `TestClient` and `ws_connect(url)` on an `aiohttp.ClientSession` have method `Websocket`? python-parsing.md says only that `websockets.connect` is matched to `WEBSOCKET` routes | HT2 for those calls |
