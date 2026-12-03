# Feature: FastAPI routes

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I18`
Depends on: [python-references](./python-references.md)

## Objective

The FastAPI profile reads what a FastAPI file builds: apps, routers, routes and how they are mounted. Each route is a node, child of its file, with a `Mounts` edge from the app or router it is declared on and a `Handles` edge to its handler. Routers are mounted on apps with a prefix. Full paths are computed later by [route-paths](./route-paths.md), from these edges. When it is done, billing's `routes/invoices.py` gives two `Route` nodes mounted on `router`, and `api.py` gives `app` mounting `router` with prefix `/v1`.

## Interface

`RouteData`, `FrameworkRole::App` and `FrameworkRole::Router { prefix, tags }` are graph-model's ([node-data](../graph-model/node-data.md)). `Mounts { prefix, tags }`, `Handles` and `Returns` are graph-model's edge kinds ([edge-kinds](../graph-model/edge-kinds.md)); [E11](../graph-model/edge-kinds.md) limits their ends and [E13](../graph-model/provenance-and-resolution.md) gives `Mounts` and `Handles` `resolved_by: Framework`.

| Construct | Nodes | References | Node data |
|---|---|---|---|
| `app = FastAPI(...)`, at module level or inside a factory function | A `Variable` for `app`; a local one for a factory | `References` to a `lifespan=` function | Role `App` |
| `router = APIRouter(prefix="/invoices", tags=["invoices"])` | A `Variable` for `router` | | Role `Router`, with `prefix` as a `Template` and `tags` |
| `@router.get("/{invoice_id}", response_model=Invoice, status_code=200, tags=[...])` on `async def get_invoice(...)` | A `Route`, child of the `File` | `Mounts` from `router` to the route. `Handles` from the route to `get_invoice`. `Returns` from the route to `Invoice` | `method: Get`, `path: "/{invoice_id}"`, `status_code: Some(200)`, `tags` |
| `.post`, `.put`, `.patch`, `.delete`, `.head`, `.options`, `.trace` | as above | as above | The method |
| `@router.api_route("/x", methods=["GET", "POST"])` | One `Route` per method | as above | |
| `@router.websocket("/ws")` | A `Route` | as above | `method: Websocket` |
| `router.add_api_route("/x", handler, methods=[...])` | One `Route` per method | `Mounts` and `Handles` to `handler` | |
| `app.include_router(invoices.router, prefix="/v1", tags=["v1"])` | | `Mounts` from `app` to the router, data `prefix: "/v1"`, `tags: ["v1"]` | |
| `app.mount("/admin", admin_app)`, `admin_app` a FastAPI app | | `Mounts` from `app` to `admin_app` with the prefix | |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| FA1 | The profile runs on every file that imports from `fastapi` (`import fastapi...` or `from fastapi... import ...`), in any project, whether or not a FastAPI binary reaches it. A file that does not is read by the core alone | Indexer |
| FA2 | A name bound to `FastAPI(...)` gets role `App`, and one bound to `APIRouter(...)` role `Router`, when the callee resolves within the file to `fastapi.FastAPI`, or `fastapi.APIRouter` or `fastapi.routing.APIRouter`. At module level the node is the `Variable` of [PD8](./python-definitions.md). Inside a function, the name gets a local `Variable`, child of the function, the one exception to [PD14](./python-definitions.md) | Indexer |
| FA3 | A router's `prefix` is a `Template`: the text of a string literal, `[Hole(name)]` for a name whose text 2b fills in ([flow-text](./flow-text.md)), or `[Unknown]`. `tags` holds the string literals of the `tags=` list | Indexer |
| FA4 | A decorator `@<recv>.<method>(path, ...)`, with `<method>` one of `get`, `post`, `put`, `patch`, `delete`, `head`, `options`, `trace`, `websocket` or `api_route`, gives a `Route` when `<recv>` is one of: (a) a module-level `App` or `Router` of the same file, on a module-level function; (b) a name imported from another file; the `Route` is made in stage 1, and a receiver that never resolves to an `App` or `Router` gives no `Mounts` edge (FA5); (c) a local `App` or `Router` `Variable` of the enclosing factory function (FA2), on a function nested in that factory, as in `def create_app(): app = FastAPI(); @app.get("/x") def h(): ...`. Its span is the decorator's; its parent is the `File`; for (c) its qualified name starts with the nested handler's, `m.create_app.h@GET /x`; `path` is the first argument or `path=`, as a `Template`; `status_code` is an integer literal or none; `tags` the literals of `tags=`. `api_route` gives one `Route` per method in `methods=` | Indexer |
| FA5 | Each route gives a `Mounts` reference from `<recv>`'s node to the route, named the route's qualified name, with no prefix and no tags; a `Handles` reference from the route to the handler; and a `Returns` reference from the route to each class named in `response_model=`. For receiver (b) of FA4 the `Mounts` reference is held by the route and names the receiver as written; it resolves by [RS28](./name-lookup.md) in 2a, and its edge runs from the `App` or `Router` it finds to the route. `Mounts` and `Handles` resolve by RS28 | Indexer |
| FA6 | `<recv>.add_api_route(path, handler, methods=[...])` gives one `Route` per method, with the same references as FA5, the handler being the second argument | Indexer |
| FA7 | `<recv>.include_router(<router>, prefix=..., tags=[...])` gives a `Mounts` reference from `<recv>`'s node to `<router>`, at the site of the first argument, with `prefix` as in FA3 and `tags`. `<recv>` is an `App` or a `Router`, so a router mounts on a router (`parent.include_router(child, prefix="/c")`) as on an app; [route-paths](./route-paths.md) composes the prefixes along the chain. `<app>.mount(prefix, <other>)` gives a `Mounts` reference to `<other>` with that prefix; it resolves only when `<other>` is a `Variable` with role `App`. Both resolve by [RS28](./name-lookup.md) | Indexer |
| FA8 | Two decorators on one handler with the same method and path give two `Route` nodes with ordinals 0 and 1 ([PD12](./python-definitions.md)) | Indexer |
| FA9 | `lifespan=f` given to `FastAPI(...)` gives a `References` reference from the app to `f` | Indexer |

## Behaviour

**Acme Shop.**

```python
# billing-api/src/billing/api.py
app = FastAPI()
app.include_router(invoices.router, prefix="/v1")

# billing-api/src/billing/routes/invoices.py
router = APIRouter(prefix="/invoices")
@router.get("/{invoice_id}", response_model=Invoice)
async def get_invoice(invoice_id: int, db: Session = Depends(get_db)) -> Invoice: ...
@router.post("/", response_model=Invoice, status_code=201)
async def create_invoice(body: InvoiceIn, db: Session = Depends(get_db)) -> Invoice: ...

# ledger-api/src/ledger/api.py
app = FastAPI()
@app.post("/entries")
def add_entry(entry: EntryIn): ...
```

| Node | Kind and data |
|---|---|
| `billing.api.app` | `Variable`, role `App` |
| `billing.routes.invoices.router` | `Variable`, role `Router { prefix: "/invoices", tags: [] }` |
| `billing.routes.invoices.get_invoice@GET /{invoice_id}` | `Route`, name `GET /{invoice_id}`, `method: Get`, `status_code: None` |
| `billing.routes.invoices.create_invoice@POST /` | `Route`, `method: Post`, `status_code: Some(201)` |
| `ledger.api.app` | `Variable`, role `App` |
| `ledger.api.add_entry@POST /entries` | `Route` |

The four `Mounts` edges: `billing.api.app` → `router` with prefix `/v1`; `router` → each of its two routes; `ledger.api.app` → `POST /entries`. Three `Handles` edges from the routes to their handlers. Both billing routes have `Returns` to `shared_api.models.Invoice`.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_fa1_profile_needs_the_import` | Unit | `app = FastAPI()` with no fastapi import gives no role |
| `rule_fa1_library_router_is_read` | Unit | A router in a project with no binary gives its routes |
| `rule_fa2_module_app_and_router` | Unit | `app = FastAPI()` gives role `App`; `router = APIRouter()` role `Router` |
| `rule_fa2_factory_app_is_a_local_variable` | Unit | `def create_app():\n    app = FastAPI()\n    return app` gives a `Variable` `m.create_app.app`, child of `create_app`, role `App` |
| `rule_fa3_prefix_from_a_name` | Unit | `APIRouter(prefix=API_PREFIX)` gives `prefix == [Hole("API_PREFIX")]` |
| `rule_fa4_get_route` | Unit | The `get_invoice` decorator gives `Route` `billing.routes.invoices.get_invoice@GET /{invoice_id}` with its data |
| `rule_fa4_receiver_imported_from_another_file` | Unit | `from app_core import router` then `@router.get("/x")` gives a `Route` whose `Mounts` reference is held by the route and names `router`; once `app_core.router` is a `Router` the edge runs from it to the route |
| `rule_fa4_imported_receiver_that_is_no_router_gives_no_mount` | Unit | `from util import thing` with `thing` not an `App` or `Router`: the `Route` exists and has no `Mounts` edge |
| `rule_fa4_factory_local_app_receiver` | Unit | `def create_app():\n    app = FastAPI()\n    @app.get("/x")\n    def h(): ...` gives `Route` `m.create_app.h@GET /x` with a `Mounts` edge from `m.create_app.app` and a `Handles` edge to `m.create_app.h` |
| `rule_fa4_websocket_route` | Unit | `@router.websocket("/ws")` gives `method: Websocket` |
| `rule_fa4_api_route_gives_one_route_per_method` | Unit | `methods=["GET", "POST"]` gives two routes |
| `rule_fa5_route_references` | Unit | `Mounts` from `router`, `Handles` to the handler, `Returns` to `Invoice` |
| `rule_fa6_add_api_route` | Unit | `router.add_api_route("/x", h, methods=["PUT"])` gives one `PUT /x` route with `Handles` to `h` |
| `rule_fa7_include_router_with_prefix_and_tags` | Unit | `Mounts` from `app` to the router, `prefix == "/v1"`, `tags == ["v1"]` |
| `rule_fa7_router_on_router` | Unit | `parent.include_router(child, prefix="/c")` gives `Mounts` from `parent` to `child`, `prefix == "/c"` |
| `rule_fa7_mount_of_a_fastapi_app` | Unit | `app.mount("/admin", admin_app)` gives `Mounts` with prefix `/admin` |
| `rule_fa8_duplicate_decorators_get_ordinals` | Unit | Two `@router.get("/x")` on one handler give ordinals 0 and 1 |
| `rule_fa9_lifespan_is_a_reference` | Unit | `FastAPI(lifespan=lifespan)` gives `References` to `lifespan` |
| `acme_fastapi_nodes_and_edges` | Unit | The nodes and edges in the tables above, with the ids of `graph.json` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Routes made in a loop or from data; Starlette route lists, `APIRoute` subclasses, class-based views; `StaticFiles` and other non-FastAPI mounts | Later | No static form, or another profile |
| A route as the target of a declared link | Not planned | A link targets a service (C7); calls are matched to routes by 2d |

## Open questions

| Question | Blocks |
|---|---|
| `api_route` with no `methods=`: the reference output takes `GET`; python-parsing.md does not say | `rule_fa4_api_route_gives_one_route_per_method` for the default |
