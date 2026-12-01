# Acme Shop: the complete graph

Acme Shop is the example workspace of Semantic Workbench, worked through by hand into the full graph that Workbench is designed to build. It is the [example in the docs](../../docs/example-workspace.md), with every node, edge and record of [domain-model.md](../../docs/domain-model.md) after both stages of [python-parsing.md](../../docs/python-parsing.md). Workbench is not built yet. The scripts here are a stand-in, written to show what its output will look like and to test the model against a realistic workspace.

Workbench reads a workspace of separately cloned repositories and answers, from one graph, what a change reaches across all of them. This example is small enough to read in an afternoon and has every kind of link that matters: an HTTP call, a Kafka topic, shared networks and a shared library. Where the files disagree with the configuration, or a link is missing, the graph says so.

## The workspace

Four projects live side by side in `src/`, plus the `workspace/` folder that holds `docker-compose.yml` and `.workbench/config.yml`.

| Project | Language | What it is | Binaries |
|---|---|---|---|
| `shared-api` | Python | A library. Holds the `Invoice` model, which billing and ledger both import | none |
| `billing-api` | Python | Issues invoices. A FastAPI service, plus a worker that relays an outbox table to Kafka | `api`, `worker` |
| `ledger-api` | Python | Records a ledger entry for each invoice. A FastAPI service, plus a Kafka consumer | `api`, `consumer` |
| `web-app` | TypeScript | An Angular admin app that calls billing's API. Only its project, binary, entry file and link are read in the first release | `admin` |

Three compose stacks and one shared network tie them together:

| Stack | File | Holds |
|---|---|---|
| `acme-infra` | `src/workspace/docker-compose.yml` | The external services `kafka` and `postgres`, and the network `acme-backbone` |
| `billing-api` | `src/billing-api/docker-compose.yml` | Services `api` and `worker`. Joins `acme-backbone` and its own `billing-api_default`. Its name comes from its folder, which gives the `StackNamedAfterFolder` warning |
| `ledger` | `src/ledger-api/docker-compose.yml` | Services `api` and `consumer`. The file only says `${BACKBONE_NET}`, so `.workbench/config.yml` gives the stack its name (`ledger`) and says `backbone` is `acme-backbone` |

Six services join `acme-backbone`: `kafka`, `postgres`, billing's `api` and `worker`, and ledger's `api` and `consumer`.

## What it showcases

| Feature | Where to see it in the example | Spec |
|---|---|---|
| A cross-repo HTTP call matched to a route, its host resolved through `acme-backbone` | `ledger.clients.fetch_invoice` `Requests` billing's `GET /{invoice_id}` | [http-call-matching](../../docs/spec/code-indexing/http-call-matching.md) |
| A Kafka message matched to a declared topic, with its payload class | `send_invoice` `Sends` and `run_consume` `Receives` `kafka/invoice.created`, both carrying `Invoice` | [message-matching](../../docs/spec/code-indexing/message-matching.md), [ADR 0019](../../docs/adrs/0019-messages-are-matched-to-declared-topics.md) |
| Compose services matched to binaries | Billing's `worker` by build target, ledger's `api` by the Dockerfile `CMD`, ledger's `consumer` by its command line | [service-matching](../../docs/spec/workspace-indexing/service-matching.md), [dockerfiles](../../docs/spec/workspace-indexing/dockerfiles.md) |
| A network shared across stacks | `acme-backbone`, joined by services of three stacks | [networks](../../docs/spec/workspace-indexing/networks.md) |
| Declared links checked against networks | The `kafka` and `postgres` links of billing and the `kafka` link of ledger, which all share `acme-backbone` with their service | [link-network-check](../../docs/spec/workspace-indexing/link-network-check.md), [links](../../docs/spec/workspace-indexing/links.md) |
| Host names in code resolved through shared networks | `bootstrap_servers="kafka:9092"` in both Kafka files names the external service `kafka` | [ADR 0025](../../docs/adrs/0025-hosts-in-code-are-resolved-through-shared-networks.md), [networks, Host names](../../docs/spec/workspace-indexing/networks.md#host-names) |
| Warnings that point at a missing fact | `HttpCallWithoutLink` on `fetch_invoice`, `StackNamedAfterFolder` on billing's stack | [http-call-matching](../../docs/spec/code-indexing/http-call-matching.md), [stacks](../../docs/spec/workspace-indexing/stacks.md) |
| A shared library as a local dependency | `billing-api` and `ledger-api` `DependsOn` `shared-api` | [local-dependencies](../../docs/spec/workspace-indexing/local-dependencies.md) |

## One flow, end to end: an invoice reaches the ledger

Billing never calls the ledger to announce an invoice. It saves the invoice and an outbox row, a worker relays the row to Kafka, and the ledger consumes it. The ledger later calls billing back over HTTP to read the invoice. Four repositories take part, and no file in one imports a file of another except through `shared-api`.

```mermaid
flowchart LR
    subgraph billing["billing-api"]
        create["create_invoice<br/>POST /v1/invoices/"]
        outbox[("outbox table<br/>not in the graph")]
        send["send_invoice<br/>worker"]
        route["route GET /invoice_id<br/>get_invoice"]
    end
    subgraph infra["acme-infra on acme-backbone"]
        topic{{"topic kafka/invoice.created"}}
    end
    subgraph ledger["ledger-api"]
        consume["run_consume<br/>consumer"]
        record["record_entry"]
        fetch["fetch_invoice<br/>api"]
    end
    inv["class shared_api.models.Invoice"]

    create -- "Calls outbox.record" --> outbox
    outbox -. "read by relay_once" .-> send
    send -- "Sends, message_match" --> topic
    topic -- "Receives, message_match" --> consume
    consume -- "Calls" --> record
    fetch -- "Requests, route_match" --> route
    inv -. "payload" .-> topic
```

### Hop 1: the invoice is created in billing

```python
# src/billing-api/src/billing/routes/invoices.py
18  @router.post("/", response_model=Invoice, status_code=201)
19  async def create_invoice(body: InvoiceIn, db: Session = Depends(get_db)) -> Invoice:
...
24          invoice = Invoice.model_validate(row)
25          outbox.record(db, INVOICE_CREATED, invoice)
```

| | |
|---|---|
| Nodes | route `billing.routes.invoices.create_invoice@POST /` (`c813b3c3c85b11f9`), function `billing.routes.invoices.create_invoice` (`a306933e0c90b097`), function `billing.outbox.record` (`4aa16259d2e56e9c`) |
| Edges | `Handles` from the route to the function (`TreeSitter`, `resolved_by: framework`, `invoices.py:19`). `Calls` from `create_invoice` to `record` (`TreeSitter`, `invoices.py:25:8`) |
| What made it possible | The route path: the router has `prefix="/invoices"` and `api.py:6` mounts it with `prefix="/v1"`, so the full path is `/v1/invoices/` (`route_paths` in `site/graph.json`) |

`record` writes a row to the `outbox` table (`outbox.py:21`). The graph has no node for a table, so it has no edge from here to the worker. [What the outbox hides](../../docs/example-workspace.md#what-the-outbox-hides) says why. The next hop starts from the worker's own code.

### Hop 2: billing's worker sends `Invoice` to the topic

```python
# src/billing-api/src/billing/worker.py
11  producer = KafkaProducer(bootstrap_servers="kafka:9092")
...
15  def send_invoice(invoice: Invoice) -> None:
16      producer.send("invoice.created", invoice.model_dump_json())
```

| | |
|---|---|
| Nodes | function `billing.worker.send_invoice` (`3acfa4f330d41f46`), topic `kafka/invoice.created` (`e6ed7e6fe039cc1e`, scope stack `acme-infra`, `Declared`), external service `kafka` (`29745d83abaa2655`), binary `worker` of `billing-api` (`f95e91baefbd140d`), class `shared_api.models.Invoice` (`e25afd6a464c86c0`) |
| Edge | `Sends` from `send_invoice` to the topic, `TreeSitter`, `resolved_by: message_match`, data `name: "invoice.created"`, site `worker.py:16:4`. A payload record names `Invoice`, direction `send`, because `invoice` is annotated `Invoice` (`worker.py:15`) |
| Config fact | `links` of `billing-api` in `.workbench/config.yml`: `{service: kafka, via: topic, name: invoice.created, role: publish, binary: worker}`. It declares the topic and gives `Publishes` from binary `worker` to it (`Declared`) |
| File fact | The host `kafka` resolves to the external service `kafka`, because billing's `worker` and `kafka` both join `acme-backbone` (`Joins` edges, `Compose`). That names the broker. It makes no link of its own ([ADR 0025](../../docs/adrs/0025-hosts-in-code-are-resolved-through-shared-networks.md)) |
| Also seen | `relay_once` `Calls` `send_invoice` at `worker.py:22:12` (`resolved_by: same_file`). Compose service `worker` `Runs` binary `worker` (`Compose`, matched by build target `worker` in `billing-api/Dockerfile:10`) |

The topic is matched to the declared link. The call alone would not have created the topic: a send to a name that no link declares becomes an unmatched message and a `MessageWithoutLink` warning.

### Hop 3: ledger's consumer receives it

```python
# src/ledger-api/src/ledger/consumer.py
8   def run_consume(args):
9       for message in KafkaConsumer("invoice.created", bootstrap_servers="kafka:9092"):
10          record_entry(Invoice.model_validate_json(message.value))
...
24      sub.add_parser("run").set_defaults(func=run_consume)
```

| | |
|---|---|
| Nodes | function `ledger.consumer.run_consume` (`4b7b17bc237e33bc`), function `ledger.consumer.record_entry` (`7a1abbfb58997e61`), command `ledger-consumer run` (`fdab35d20e22b645`), binary `consumer` of `ledger-api` (`a879c4ad18c6a0d8`), service `consumer` of stack `ledger` (`0b3ed4ec3d33c781`) |
| Edges | `Receives` from `run_consume` to the topic, `TreeSitter`, `resolved_by: message_match`, site `consumer.py:9:19`, with a payload record `Invoice`, direction `receive`. `Calls` from `run_consume` to `record_entry` (`consumer.py:10:8`). `Handles` from the command `run` to `run_consume` (`consumer.py:24:44`) |
| Config fact | `links` of `ledger-api`: `{service: kafka, via: topic, name: invoice.created, role: subscribe, binary: consumer}`. It gives `Subscribes` from binary `consumer` to the topic (`Declared`). The `compose.networks.backbone: acme-backbone` entry gives ledger's network its real name, so ledger shares `acme-backbone` with `kafka` and the host `kafka` resolves. Without it, the link check warns and the host is `Unknown` |
| File fact | Compose service `consumer` runs `python -m ledger.consumer run` (`ledger-api/docker-compose.yml:3`). That gives `Runs` to binary `consumer` (`Compose`) and `Invokes` to the command `run` (`resolved_by: command_match`, words `["run"]`) |

Both sides of the topic carry the same class. A change to `Invoice` is a change to the event contract of both.

### Hop 4: ledger calls billing back over HTTP

```python
# src/ledger-api/src/ledger/clients.py
5   BILLING_URL = "http://api:8000"
...
8   def fetch_invoice(invoice_id: int) -> Invoice:
9       return Invoice.model_validate(httpx.get(f"{BILLING_URL}/v1/invoices/{invoice_id}").json())
```

| | |
|---|---|
| Nodes | function `ledger.clients.fetch_invoice` (`21e04330c4d5d00a`), route `billing.routes.invoices.get_invoice@GET /{invoice_id}` (`e45871f667d8499b`), binary `api` of `billing-api` (`9ccbae6bcaf80f61`) |
| Edge | `Requests` from `fetch_invoice` to the route, `TreeSitter`, `resolved_by: route_match`, data `method: get`, `path: /v1/invoices/{?}`, site `clients.py:9:34`. The path `/v1/invoices/{?}` matches the route's full path `/v1/invoices/{invoice_id}`, served by billing's `api` |
| Config fact | None. `ledger-api` declares no `http` link. The host `api` narrows the candidates to the routes of billing's and ledger's `api`, and one matches |
| File fact | `ledger.api.add_entry` `Calls` `fetch_invoice` (`api.py:15:14`), so the call is reachable from the `POST /entries` route of ledger's `api` |
| Warning | `HttpCallWithoutLink` with subject `fetch_invoice`. The route is served by another project and ledger declares no link to it. It suggests adding `{service: api, stack: billing-api, via: http, binary: api}` to the links of `ledger-api` |

On the host: `BILLING_URL` is a module constant, so the call's text is `http://api:8000/v1/invoices/{?}` and its host is `api`. From ledger-api, `api` names both billing's `api` and ledger's own `api`, since both are named `api` and both join `acme-backbone` ([networks, Host names](../../docs/spec/workspace-indexing/networks.md#host-names), [ADR 0025](../../docs/adrs/0025-hosts-in-code-are-resolved-through-shared-networks.md)). HT15 narrows the candidates to the routes those two services run. Ledger's app serves only `POST /entries`, so the path picks billing's `GET /{invoice_id}`: this hop showcases host resolution through `acme-backbone`. The warning lists only billing's `api`.

### The edges of the flow at a glance

| Edge | From | To | Provenance | Made possible by |
|---|---|---|---|---|
| `Calls` | `create_invoice` | `outbox.record` | `TreeSitter` | The source (`invoices.py:25`) |
| `Sends` | `send_invoice` | topic `kafka/invoice.created` | `TreeSitter`, `message_match` | The call, the declared link and the host `kafka` |
| `Publishes` | binary `worker` | the topic | `Declared` | `links` of `billing-api` |
| `Receives` | `run_consume` | the topic | `TreeSitter`, `message_match` | The call, the declared link and the host `kafka` |
| `Subscribes` | binary `consumer` | the topic | `Declared` | `links` of `ledger-api` |
| `Runs` | service `consumer` | binary `consumer` | `Compose` | The compose command line |
| `Joins` | `kafka`, billing's `worker`, ledger's `consumer` | network `acme-backbone` | `Compose` | The three compose files and ledger's `networks` entry |
| `Uses` | project `billing-api`, project `ledger-api` | stack `acme-infra` | `Declared` | `compose` list of the configuration |
| `Requests` | `fetch_invoice` | route `GET /{invoice_id}` | `TreeSitter`, `route_match` | The call and billing's mounted routes |

## What the graph answers about this flow

These are the queries of the [usage guide](../../docs/usage-guide.md#workbench-impact). The answers below follow the docs, which describe them. Nothing here is the output of a run, because Workbench does not run yet.

- **What does a change to `Invoice` reach?** `workbench impact shared-api:shared_api.models.Invoice` walks back over `Imports` to billing's `worker.py` and `api.py`, then to binaries `worker` and `api`. From `worker` it crosses the topic over `Publishes` to binary `consumer` of `ledger-api`, and from `api` it reaches service `api` of stack `billing-api` and the binary `admin` of `web-app`. The result adds an event contract section for `kafka/invoice.created`, with sender `send_invoice` and handler `run_consume`, and an API contract section for the two billing routes. See [impact](../../docs/spec/queries/impact.md) and the [example walk](../../docs/example-workspace.md).
- **What changes if `send_invoice` changes?** The spec says `send_invoice` reaches ledger's `run_consume` through a step that crosses the topic.
- **Who calls the route?** `workbench impact billing-api:billing.routes.invoices.get_invoice` reaches ledger's `fetch_invoice` through `Handles` and then `Requests`, with `resolved_by: RouteMatch`. With `--tests` it lists `tests/test_api.py::test_get_invoice`, the API test that calls the same route.
- **Why does ledger get a warning?** `HttpCallWithoutLink` says ledger's code calls a route of billing and declares no link, and names the link to add. Adding it records, in the configuration, what the code already shows.
- **What do hosts say?** The host `kafka` in both files is the broker, because the caller's services share `acme-backbone` with it. A host never makes a link on its own.

## What is deliberately not inferred

Billing's `api` and ledger's `api` both join `acme-backbone`, and both are named `api`. The graph creates no dependency between them. Neither declares a link to the other, and no code in billing calls ledger. A shared network shows who can talk, not who does, and a host that resolves is not a link either. Six services on one network make 15 pairs, and most have no dependency. See [What is not affected](../../docs/example-workspace.md) in the example and [ADR 0025](../../docs/adrs/0025-hosts-in-code-are-resolved-through-shared-networks.md).

The same holds for the outbox. The graph does not claim that creating an invoice triggers `send_invoice`: a table sits between them, and the graph has no node for it. The declared `Publishes` link still ties the worker to the topic.

Ids in this README come from `site/graph.json`. [SCHEMA.md](./SCHEMA.md) says how each record is laid out.

## What is here

| Path | Holds |
|---|---|
| `src/` | The workspace: four projects, the shared compose file and `.workbench/config.yml`. The Python is the code of `example-workspace.md`, plus the definitions it only implies (`InvoiceRow`, `InvoiceIn`, `Settings`, `Base`, `EntryIn`, `BILLING_URL`) |
| `SCHEMA.md` | The JSON contract every script writes to, and how the spec is read where it leaves a choice |
| `lib/ids.py` | BLAKE3 in pure Python, checked against the official test vectors, and the id encoding of [step 1](../../docs/implementation-plan/step-1-domain-types.md#task-2-ids-and-hashes) |
| `workspace.py` | The workspace layer: 27 nodes, 54 edges, the `main.ts` file record, the workspace warning and the checkouts |
| `stage1.py` | Stage 1, with Python's `ast` instead of tree-sitter: code nodes, `Contains` edges, unresolved references, call sites, bindings, returns, file records |
| `stage2.py` | Stage 2: resolution (2a), types from callers (2b), route paths (2c), HTTP matches (2d), reach (2e), messages and commands (2f) |
| `merge.py` | Joins the three outputs, removes the duplicate entry-file nodes, checks the graph rules it can (N6, N7, N11, E5, E6, T1 to T3, F1, F2, R1 and the record references), and writes `site/` |
| `out/` | The output of each script |
| `site/` | A viewer: `index.html`, with `graph.json` (the whole graph) and `sources.json` (every source file) |

## Regenerate

Python 3.11 or later, standard library only.

```bash
cd examples/acme-shop
python3 -I workspace.py && python3 -I stage1.py && python3 -I stage2.py && python3 -I merge.py
```

`merge.py` exits non-zero and lists the broken rules if the graph breaks one. The output is stable: running the four again gives identical files.

## View

`site/index.html` fetches its two JSON files by relative URL, so serve the folder rather than opening the file:

```bash
python3 -m http.server -d examples/acme-shop/site 8000   # then open http://localhost:8000
```

## The result

| | Count |
|---|---|
| Nodes | 178: 27 in the workspace layer, 151 code nodes |
| Edges | 287, of which 177 `Contains` |
| Unresolved references | 112, all into packages outside the workspace |
| Call sites, bindings, returns | 77, 33, 19 |
| Inferred types, reach records, route paths, payloads | 2, 197, 3, 2 |
| Warnings | 2: `StackNamedAfterFolder`, `HttpCallWithoutLink` |

The checkout commits are made up, and every file's modification time is fixed, so that the output does not change from one run to the next.

## How to use it

The scripts are an executable copy of the spec, and their output is the answer the Rust implementation must give for this workspace.

| When | Use |
|---|---|
| Writing `NodeId` (step 1, task 2) | `lib/ids.py` gives the expected id of any node, so `known_inputs_give_a_known_id` tests real values. The workspace node is `node_id("workspace", "", "", "workspace", "workspace", 0)` = `cf04ba99fe901113` |
| Writing the fixtures (step 1, task 10) | `site/graph.json` is the expected graph. `acme_workspace_layer()` must give its 27 workspace nodes and 54 workspace edges with the same ids; every node `acme()` holds must have the id given there |
| Writing the Python reader (step 5) | `out/stage1.json` is the expected stage 1 output per file: nodes, `Contains` edges, unresolved references, call sites, bindings and returns. `out/stage2.json` is the expected stage 2 output. Both use the same line and column convention as tree-sitter |
| Writing the queries (step 6) | `site/graph.json` answers the Acme questions the query tests ask: who reaches a node, which tests to run, which route a call matches |
| Changing the model | Change the docs, change the script that builds that part, and run the four scripts again. The diff of `site/graph.json` shows exactly what the change does to a real workspace, and `merge.py` says whether it breaks a rule |
| Reviewing a change | Open the viewer and follow a node through its edges and records. Every field of the model is on screen |

The scripts are a stand-in, not the product. They read Python with `ast` and know only what this workspace needs: where the spec and the scripts differ, the spec wins and the script is fixed.

## The spec gaps this graph exposed

Building the graph showed where the spec was silent or wrong. Each gap is now settled in the docs, and the scripts follow them.

| Gap | Settled as | Where |
|---|---|---|
| Nothing in the code calls a `test_*` function, so reach from a test file found nothing | Test reach starts at the file and at each test function and fixture in it | [python-parsing.md, stage 2e](../../docs/python-parsing.md#stage-2e-reach) |
| `app = FastAPI()` and its `Mounts` hang off a variable, and reach followed only edges out of a `File` | A reached file reaches its module-level variables and constants, and follows their edges | stage 2e |
| `from billing.services import process` reached the function, not the module, so `services.py` was unreached | An import reaches the `File` of the module, and the `__init__.py` of each package on the way, never the imported name | stage 2e |
| "`routes/invoices.py` is reached by `api` only" read as if ledger's `api` were excluded | Reach is per node. The file is reached by billing's `api` and `test_api.py`; its handler also by ledger's `api` | [domain-model.md, Reach](../../docs/domain-model.md#reach) and the fixture checks |
| `set_defaults(func=f)` fell under two rules | Both edges are intended: `Handles` from the command, `References` to `f` | [python-parsing.md, argparse](../../docs/python-parsing.md#command-line-binaries-argparse) |
| `class InvoiceRow(Base)` with `Base = declarative_base()` | Stays unresolved: there is no class to point at. SQLAlchemy 2's `DeclarativeBase` resolves | python-parsing.md, References, `Extends` |
| A plain binary's `framework_source` | `entry`, or `declared` when the configuration writes `framework: none` | domain-model.md, node data, and python-parsing.md, framework |
| A stack's origin when its name comes from the configuration | `Declared`. `Parsed` when the name comes from the compose file or its folder | [domain-model.md, Origin](../../docs/domain-model.md#origin) |
| The fixture `repo` takes an inferred return the examples did not list | Correct by the existing rule; now listed | example-workspace.md and the fixture checks |

Each is also a row in the [decisions of domain-model.md](../../docs/domain-model.md#decisions-made-on-this-page).
