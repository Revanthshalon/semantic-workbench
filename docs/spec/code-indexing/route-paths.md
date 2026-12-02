# Feature: Route paths

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I18`
Depends on: [fastapi-providers](./fastapi-providers.md), [flow-text](./flow-text.md), [framework-probe](./framework-probe.md)

## Objective

A route's full path joins prefixes from other files: `/v1` from `api.py`, `/invoices` from the router, `/{invoice_id}` from the route. Stage 2c computes every full path of every route over the graph, with the binaries that serve it, the providers that run for it and its tags, and stores each as a `RoutePath` record. No route node changes, so a change to a prefix rewrites no node in another file, and `search` can find a route by its full path. When it is done, Acme Shop has exactly three route paths, `GET /v1/invoices/{invoice_id}` among them, served by billing's `api`.

## Interface

```rust
// src/use_cases/index/routes.rs
pub fn route_paths(graph: &Graph, text: &CarriedText) -> Vec<RoutePath>;
```

`RoutePath` is graph-model's ([analysis-records](../graph-model/analysis-records.md)); its rules U1 to U5 hold. `CarriedText` is [flow-text](./flow-text.md)'s. A binary's `app` is set by `workspace-indexing` before parsing ([binary-frameworks](../workspace-indexing/binary-frameworks.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| RP1 | From each `Route`, `Mounts` edges are followed upwards, through routers, to every node with role `App` they reach, and on past an app that another app mounts. Each distinct chain from the route to an app gives full paths, so a route of a nested app gives paths for that app and for each outer app. A chain that ends at a node that is not an `App` gives none | Indexer |
| RP2 | A full path is joined outermost first: for each `Mounts` edge from the app down, the edge's `prefix`, then, when the edge's target is a router, that router's `prefix`; then the route's local path. A missing prefix adds nothing | Indexer |
| RP3 | A prefix or path given as a name takes its text from 2b ([FX1](./flow-text.md)). A part with no text is written `{?}`, which makes the path incomplete ([U2](../graph-model/analysis-records.md)). A part taken from a settings default sets `uses_defaults` | Indexer |
| RP4 | A binary's `app`, a qualified name such as `billing.api.app` (`module:attr` written with a `.`), names the node with that qualified name. When that node is a `Variable` with role `App`, it is the app; when it is a factory `Function`, such as `billing.main.create_app`, the app is the one local `Variable` with role `App` inside it ([FA2](./fastapi-routes.md)); a factory with none or several gives the binary no app. A factory named by a service's command line with `--factory` is found the same way ([service-command-line](../workspace-indexing/service-command-line.md)); the routes declared on that local name ([FA4](./fastapi-routes.md), case c) are the ones the binary serves. A chain gives one route path for each FastAPI binary whose `app` is the chain's app, with that binary; when no binary names the app, it gives one route path with no binary | Indexer |
| RP5 | A router mounted in two places gives two chains, and so two full paths | Indexer |
| RP6 | A cycle of `Mounts` is cut at the first node seen twice on the chain | Indexer |
| RP7 | A route path's `providers` are, in this order and without repeats: the targets of `Injects` from the route, then from its handler, then, for each node on the chain from the route up, the targets of its `Injects` given when it was created and of its `Injects` given at the mount the chain passes through. An `Injects` whose site is a mount's site ([FA12](./fastapi-providers.md)) applies only to chains through that mount | Indexer |
| RP8 | A route path's `tags` are, in this order and without repeats: the route's tags, then for each step up the chain the mount's tags and the router's tags | Indexer |
| RP9 | `method` is the route's method. Every index writes the route paths again ([U4](../graph-model/analysis-records.md)) | Indexer |

## Behaviour

```
Route  GET /{invoice_id}         local path  "/{invoice_id}"
  ↑ Mounts (no prefix)
router (role Router)             router prefix "/invoices"
  ↑ Mounts (prefix "/v1")
app (role App)                   ← billing's api binary has app billing.api.app

full path: GET /v1/invoices/{invoice_id}, served by api
```

- A prefix `prefix=API_PREFIX` with `API_PREFIX = "/api"` in another file gives `/api`.
- `prefix=settings.API_PREFIX` gives the default and `uses_defaults: true`.
- `prefix=os.environ["PREFIX"]` gives `{?}`, and the path is incomplete.
- A router in `shared-api`, which has no binary, mounted by billing's app, gives paths served by billing's `api`.
- An app that no binary names gives paths with no binary.

**Acme Shop.** Three route paths, each complete, `uses_defaults: false`, `tags: []`:

| Route | Binary | Full path | Providers |
|---|---|---|---|
| `billing.routes.invoices.get_invoice@GET /{invoice_id}` | billing's `api` | `/v1/invoices/{invoice_id}` | `billing.db.get_db` |
| `billing.routes.invoices.create_invoice@POST /` | billing's `api` | `/v1/invoices/` | `billing.db.get_db` |
| `ledger.api.add_entry@POST /entries` | ledger's `api` | `/entries` | none |

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_rp1_acme_get_invoice_path` | Unit | `GET /v1/invoices/{invoice_id}`, complete, served by billing's `api` |
| `rule_rp1_chain_without_an_app_gives_nothing` | Unit | A router mounted by nothing gives no route path |
| `rule_rp2_prefixes_join_outermost_first` | Unit | Mount `/v1`, router `/invoices`, route `/{id}` give `/v1/invoices/{id}` |
| `rule_rp2_router_on_router_prefixes_compose` | Unit | `app` mounts `parent` at `/v1`, `parent` (prefix `/p`) mounts `child` at `/c`, `child` has prefix `/r` and a route `/x`: the path is `/v1/p/c/r/x` |
| `rule_rp3_prefix_from_a_constant_in_another_file` | Unit | `/api` from `API_PREFIX` |
| `rule_rp3_settings_default_sets_uses_defaults` | Unit | `uses_defaults == true` |
| `rule_rp3_environment_prefix_is_unknown` | Unit | `{?}/invoices/{id}` and `is_complete() == false` |
| `rule_rp4_library_router_served_by_the_mounting_binary` | Unit | A `shared-api` router mounted by billing's app has binary billing's `api` |
| `rule_rp4_factory_app_is_its_local_variable` | Unit | A binary with app `billing.main.create_app`, whose body holds `app = FastAPI()` and a nested `@app.get("/x") def h()`, serves `GET /x`: one route path with that binary |
| `rule_rp4_factory_with_two_local_apps_gives_no_app` | Unit | A factory holding two `FastAPI()` variables: the binary names no app, and its routes get paths with no binary |
| `rule_rp4_route_on_an_imported_router` | Unit | A route declared on `router` imported from another file, which `app` mounts at `/v1`, gives `/v1/...` served by the binary of `app` |
| `rule_rp4_app_without_binary` | Unit | One route path with `binary == None` |
| `rule_rp5_router_mounted_twice_gives_two_paths` | Unit | Mounted at `/v1` and `/v2`: two route paths |
| `rule_rp6_mount_cycle_ends` | Unit | `a` mounts `b`, `b` mounts `a`: the computation ends |
| `rule_rp7_provider_given_at_one_mount` | Unit | A router mounted at `/v1` with `dependencies=[Depends(rate_limit)]` and at `/v2` without: only the `/v1` path lists `rate_limit` |
| `rule_rp7_router_and_app_providers` | Unit | `APIRouter(dependencies=[Depends(auth)])` puts `auth` on every path of its routes |
| `rule_rp8_tags_from_route_router_and_mount` | Unit | Route `a`, router `b`, mount `c` give `["a", "c", "b"]` |
| `acme_route_paths` | Unit | Exactly the three route paths above |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| `search` by full path and `node`'s list of a route's paths | `queries` | Presentation |

## Open questions

| Question | Blocks |
|---|---|
| RP8's order (mount tags before router tags) and RP7's order follow the reference output; python-parsing.md lists the sources without an order | `rule_rp7_*`, `rule_rp8_tags_from_route_router_and_mount` |
| Is a trailing slash kept in the full path? The reference output gives `/v1/invoices/` for `POST /`; matching ignores it ([HT7](./http-call-matching.md)), but `search` may not | `acme_route_paths` if it changes |
