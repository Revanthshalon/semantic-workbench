# Feature: FastAPI providers

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I18`
Depends on: [fastapi-routes](./fastapi-routes.md)

## Objective

FastAPI calls providers for a route through `Depends` and `Security`, and through `dependencies=` on a route, a router, an app or a mount. This feature records each as an `Injects` edge, so "which routes use this provider" is one edge kind. It also reads where each handler parameter comes from, and the roles FastAPI gives to middleware, exception handlers, lifecycle hooks and models. When it is done, each billing handler has an `Injects` edge to `get_db`, and `Invoice` has role `Model`.

## Interface

`Injects` is a graph-model edge kind; [E11](../graph-model/edge-kinds.md) limits its ends and [E13](../graph-model/provenance-and-resolution.md) gives it `resolved_by: Framework`. `ParamSource` and the roles `Middleware`, `ExceptionHandler`, `LifecycleHook` and `Model` are graph-model's ([node-data](../graph-model/node-data.md)).

| Construct | References | Node data |
|---|---|---|
| A parameter `db: Session = Depends(get_db)`, `Annotated[Session, Depends(get_db)]`, or `Security(...)` | `Injects` from the callable to `get_db` | |
| `dependencies=[Depends(audit)]` on a route decorator | `Injects` from the route to `audit` | |
| `APIRouter(dependencies=[Depends(auth)])` | `Injects` from the router to `auth` | |
| `FastAPI(dependencies=[Depends(audit)])` | `Injects` from the app to `audit` | |
| `app.include_router(r, dependencies=[Depends(rate_limit)])` | `Injects` from the app to `rate_limit`, with the site of the `include_router` call's first argument | |
| A handler parameter with `Path()`, `Query()`, `Header()`, `Cookie()`, `Body()`, `Form()` or `File()`, or named in the route's path | `TypeOf` (core) | `source` |
| `@app.middleware("http")` | `Decorates` (core) | Role `Middleware` on the function |
| `app.add_middleware(TimingMiddleware)` | `References` from the app to the class | |
| `@app.exception_handler(NotFound)` | `References` from the handler to `NotFound` | Role `ExceptionHandler` |
| `@app.on_event("startup")` or `("shutdown")` | | Role `LifecycleHook` |
| `class Invoice(BaseModel)`, `BaseModel` imported from `pydantic` in the same file | `TypeOf` from each field (core) | Role `Model` |
| `background_tasks.add_task(send_receipt, ...)` | `References` to `send_receipt` (core, [PR10](./python-references.md)) | |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| FA10 | A parameter whose default is `Depends(x)` or `Security(x)`, or whose annotation is `Annotated[T, Depends(x)]` or `Annotated[T, Security(x)]`, gives an `Injects` reference from its callable to `x`, at `x`'s site. This holds in any function, so a chain of providers is followed | Indexer |
| FA11 | Each `Depends(x)` or `Security(x)` in a `dependencies=` list gives an `Injects` reference to `x`: from the route on a route decorator, from the router on `APIRouter(...)`, from the app on `FastAPI(...)` | Indexer |
| FA12 | Each `Depends(x)` in the `dependencies=` of `include_router(...)` gives an `Injects` reference from the app to `x` whose site is that of the call's `Mounts` reference ([FA7](./fastapi-routes.md)). It applies only to the routes reached through that mount ([RP7](./route-paths.md)) | Indexer |
| FA13 | A handler parameter gets `source` `Path`, `Query`, `Header`, `Cookie`, `Body`, `Form` or `File` when its default or `Annotated` metadata is `Path()`, `Query()`, `Header()`, `Cookie()`, `Body()`, `Form()` or `File()`, and `Path` when its name is a `{name}` of the route's path. Otherwise `source` is empty | Indexer |
| FA14 | A function decorated `@<app>.middleware(...)` gets role `Middleware`; `@<app>.exception_handler(E)` gets role `ExceptionHandler` and a `References` reference to `E`; `@<app>.on_event("startup")` or `("shutdown")` gets role `LifecycleHook` | Indexer |
| FA15 | `<app>.add_middleware(C)` gives a `References` reference from the app to `C` | Indexer |
| FA16 | A class with a base `BaseModel` bound in the same file by an import from `pydantic` gets role `Model` | Indexer |
| FA17 | Roles are stored only when the node's own file shows them. A provider is derived from incoming `Injects` edges and never stored. A class that extends a project model, instead of `BaseModel` directly, is a model by its `Extends` chain, derived and not stored | Indexer |
| FA18 | `Depends()` with no argument, and `Depends` of something that is not a dotted name, give no `Injects` reference | Indexer |

## Behaviour

**Acme Shop.** `get_invoice(invoice_id: int, db: Session = Depends(get_db))` and `create_invoice(body: InvoiceIn, db: Session = Depends(get_db))` give two `Injects` edges to `billing.db.get_db`. The parameter `invoice_id` gets `source: Path`, because the route's path is `/{invoice_id}`. `Invoice` in `shared_api/models.py`, `InvoiceIn` in `billing/models.py` and `EntryIn` in `ledger/api.py` get role `Model`. `InvoiceRow(Base)` does not: its base is SQLAlchemy's. The third `Injects` edge of the graph is the pytest fixture of [pytest-fixtures](./pytest-fixtures.md).

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_fa10_depends_default` | Unit | `db: Session = Depends(get_db)` gives `Injects` from the handler to `get_db` |
| `rule_fa10_annotated_depends` | Unit | `db: Annotated[Session, Depends(get_db)]` gives the same |
| `rule_fa10_provider_chain` | Unit | A provider with its own `Depends(other)` gives `Injects` from the provider to `other` |
| `rule_fa11_route_dependencies` | Unit | `dependencies=[Depends(audit)]` on a route decorator gives `Injects` from the route |
| `rule_fa11_router_dependencies` | Unit | `APIRouter(dependencies=[Depends(auth)])` gives `Injects` from the router |
| `rule_fa12_include_router_dependencies_share_the_mount_site` | Unit | The `Injects` from `app` to `rate_limit` has the site of the `Mounts` edge |
| `rule_fa13_path_parameter_source` | Unit | `invoice_id` in `GET /{invoice_id}` has `source == Path` |
| `rule_fa13_query_source` | Unit | `q: str = Query(None)` has `source == Query` |
| `rule_fa14_middleware_role` | Unit | `@app.middleware("http")` gives role `Middleware` |
| `rule_fa14_exception_handler` | Unit | Role `ExceptionHandler` and `References` to `NotFound` |
| `rule_fa14_lifecycle_hook` | Unit | `@app.on_event("startup")` gives role `LifecycleHook` |
| `rule_fa15_add_middleware` | Unit | `References` from `app` to `TimingMiddleware` |
| `rule_fa16_pydantic_model_role` | Unit | `class Invoice(BaseModel)` with the pydantic import gives role `Model` |
| `rule_fa17_subclass_of_a_model_has_no_stored_role` | Unit | `class Sub(Invoice)` has no role |
| `acme_injects_and_models` | Unit | The two `Injects` edges to `get_db` and the three `Model` roles |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The OpenAPI document, response classes, CORS and security scheme settings; pydantic `Field(...)` constraints, validators, `model_config` | Later | Configuration of the running app, or validation rules |

## Open questions

| Question | Blocks |
|---|---|
| python-parsing.md says the `Injects` of `FastAPI(dependencies=...)` starts at the app, but [E11](../graph-model/edge-kinds.md) allows `Injects` from a `Variable` with role `Router` only, not `App`. Either E11 or this rule must change. Owner decision; reviewer's recommendation: amend E11 in graph-model to allow `Injects` from a `Variable` with role `App` or `Router` | `rule_fa11_*` for apps, FA12, and the Acme graph if it gains such an edge |
| Is `fastapi.Depends` recognised by its import, or by the last name `Depends` alone? The reference output uses the last name | FA10 |
