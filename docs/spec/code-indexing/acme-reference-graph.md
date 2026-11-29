# Feature: Acme reference graph

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I1` to `I6`, `I14` to `I18`, `I20` to `I23`, `W11`, `W14`, `W15`
Depends on: [analysis-pipeline](./analysis-pipeline.md)

## Objective

`examples/acme-shop` holds the Acme Shop workspace and the graph Workbench must build from it, worked out by scripts that follow this spec. This feature is the end-to-end check of the module: indexing the fixture from files, on the SQLite store, gives exactly that graph, every id included, and indexing it twice reads no file and changes nothing. It owns no rule; it proves the rules of every other feature together on a realistic workspace. When it is done, the Rust index of `tests/fixtures/acme/` equals `examples/acme-shop/site/graph.json`.

## Interface

| Path | Holds |
|---|---|
| `tests/fixtures/acme/` | A copy of `examples/acme-shop/src/`: four projects, the shared compose file, `.workbench/config.yml` |
| `examples/acme-shop/site/graph.json` | The expected graph: nodes, edges, file records, references, call sites, bindings, returns, inferred types, reach, route paths, unmatched calls and messages, payloads, warnings, checkouts |
| `examples/acme-shop/out/stage1.json`, `out/stage2.json` | The expected output of stage 1 per file and of stage 2 |

The checkout commits and file modification times in `graph.json` are made up so that it does not change between runs; the comparison leaves out `checkouts`, `mtime` and `meta`.

## Rules

None. This feature owns no rule.

## Behaviour

Counts of the indexed graph:

| What | Count |
|---|---|
| Nodes | 178: 27 in the workspace layer, 151 code nodes |
| Nodes by kind | `import` 53, `file` 21, `field` 19, `function` 19, `parameter` 19, `variable` 9, `class` 7, `binary` 5, `project` 4, `service` 4, `command` 3, `route` 3, `stack` 3, `constant` 2, `external_service` 2, `network` 2, `method` 1, `topic` 1, `workspace` 1 |
| Edges | 287, of which 177 `contains` |
| Edges by kind, besides `contains` | `imports` 23, `calls` 14, `references` 10, `joins` 8, `instantiates` 6, `returns` 6, `type_of` 6, `entry_point` 5, `handles` 5, `mounts` 4, `runs` 4, `uses` 4, `connects_to` 3, `injects` 3, `depends_on` 2, `requests` 2, `invokes` 1, `publishes` 1, `receives` 1, `sends` 1, `subscribes` 1 |
| Code edges by kind and `resolved_by` | `imports`: `project` 18, `cross_project` 5. `calls`: `import` 7, `same_file` 6, `flow` 1. `instantiates`: `import` 4, `same_file` 2. `references`: `import` 3, `same_file` 6, `local_inference` 1. `type_of`: `import` 4, `same_file` 2. `returns`: `import` 5, `same_file` 1. `mounts` 4, `handles` 5, `injects` 3: `framework`. `requests` 2: `route_match`. `sends` 1, `receives` 1: `message_match`. `invokes` 1: `command_match` |
| Edges by `resolved_by` | `import` 23, `project` 18, `same_file` 17, `framework` 12, `cross_project` 5, `message_match` 2, `route_match` 2, `command_match` 1, `flow` 1, `local_inference` 1, none 205 |
| File records | 21: 20 `parsed`, 1 `grammar_unavailable` (`web-app:projects/admin/src/main.ts`) |
| Unresolved references | 112, all into packages outside the workspace: `calls` 58, `imports` 30, `references` 9, `extends` 6, `type_of` 5, `decorates` 4. One of them, `r.save`, has `flow_resolved` |
| Call sites, bindings, returns | 77, 33, 19 |
| Inferred types | 2: `billing.services.process.r` → `billing.repo.InvoiceRepo` (evidence 2); `tests.conftest.repo` → `billing.repo.InvoiceRepo` (evidence 1) |
| Reach records | 197: 77 from binaries, 76 from modules, 44 from tests |
| Route paths | 3: `GET /v1/invoices/{invoice_id}` and `POST /v1/invoices/` served by billing's `api`, `POST /entries` served by ledger's `api` |
| Unmatched HTTP calls, unmatched messages | 0, 0 |
| Payloads | 2: `Invoice` on `kafka/invoice.created`, sent by `billing.worker.send_invoice` and received by `ledger.consumer.run_consume` |
| Warnings | 2: `StackNamedAfterFolder` (from `workspace-indexing`) and `HttpCallWithoutLink` about `ledger.clients.fetch_invoice` |

The walk "I am renaming a field on `Invoice`. What breaks?":

1. `Invoice` ← `Returns` ← Route `GET /{invoice_id}` in `routes/invoices.py`.
2. The route ← `Mounts` ← `router` ← `Mounts` (`/v1`) ← `app` in `api.py`. Full path `GET /v1/invoices/{invoice_id}`.
3. `api.py` ← `EntryPoint` ← Binary `api` ← `Runs` ← Service `api` of stack `billing-api`.
4. Service `api` ← `ConnectsTo` (HTTP) ← Binary `admin` of `web-app`.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `worker_imports_invoice_across_projects` | Store | An `Imports` edge from `File` `worker.py` of `billing-api` to Class `Invoice` of `shared-api`, `TreeSitter`, `CrossProject` |
| `send_invoice_is_called_from_relay_once` | Store | A `Calls` edge from `relay_once` to `send_invoice` with a site in `worker.py` |
| `entry_files_are_now_parsed` | Store | The four Python entry files have status `Parsed`; `web-app`'s `main.ts` still has `GrammarUnavailable` |
| `acme_counts` | Store | Every count of the table above |
| `indexed_graph_equals_the_reference_graph` | Store | Nodes with their data, edges with data, site, provenance and `resolved_by`, file records (but `mtime`), references, call sites, bindings, returns and every stage 2 record equal `graph.json`, ids included |
| `the_invoice_walk` | Store | The four steps above are edges of the indexed graph |
| `indexing_twice_changes_nothing` | Store | A second index reads no file and gives an equal graph |
| `graph_is_valid` | Store | `Graph::validate` returns nothing ([graph-validation](../graph-model/graph-validation.md)) |
| `reference_scripts_regenerate_identically` | Unit | Running `workspace.py`, `stage1.py`, `stage2.py` and `merge.py` gives byte-identical `out/` and `site/` files, and `merge.py` exits `0` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The query answers on this graph | `queries` | Their tests run on this indexed graph |

## Open questions

| Question | Blocks |
|---|---|
| The reference scripts follow python-parsing.md where Acme exercises it, but leave several rules unexercised (stubs, re-exports, overrides, `uses_defaults`, five of the six message libraries). Where the scripts and this spec differ, the spec wins and the script is fixed; who fixes them, and when, is not set | `indexed_graph_equals_the_reference_graph` if a fix changes `graph.json` |
| The source node of `fetch_invoice`'s `Requests` edge depends on [flow-text](./flow-text.md)'s open question | `indexed_graph_equals_the_reference_graph` |
| `reference_scripts_regenerate_identically` runs Python from a Rust test or from CI; which one is not set | That test's Level and home |
