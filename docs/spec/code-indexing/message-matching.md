# Feature: Message matching

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `W11`
Depends on: [flow-text](./flow-text.md)

## Objective

A message sent to a topic or queue crosses a process boundary as an HTTP call does. Stage 2f matches each Python producer and consumer to the declared `Topic` or `Queue` it names, on the broker its connection names, and records the project class each side builds or reads as the topic's payload. Topics and queues are only ever created from the configuration; a name with no declared topic is a warning (ADR 0019). 2f runs after reach, which never follows `Sends` or `Receives`. When it is done, billing's `send_invoice` has a `Sends` edge and ledger's `run_consume` a `Receives` edge to `kafka/invoice.created`, both carrying `Invoice`.

## Interface

```rust
// src/use_cases/index/messages.rs
pub struct MessageOutput {
    pub edges: Vec<Edge>, pub unmatched: Vec<UnmatchedMessage>,
    pub payloads: Vec<MessagePayload>, pub warnings: Vec<Warning>,
}
pub fn match_messages(graph: &Graph, text: &CarriedText, hosts: &HostIndex) -> MessageOutput;
```

`HostIndex` and `HostResolution` are defined in [networks](../workspace-indexing/networks.md#rules) (WN8, WN9).

`Sends { name }` and `Receives` are graph-model edge kinds ([E11](../graph-model/edge-kinds.md)); `UnmatchedMessage`, `MessagePayload` and `MessageDirection` are graph-model records with rules G1 to G3 and D1 to D3 ([analysis-records](../graph-model/analysis-records.md)). `Topic` and `Queue` nodes and `Publishes` and `Subscribes` links come from `workspace-indexing` ([links](../workspace-indexing/links.md)).

Clients recognised:

| Library | Sends | Receives |
|---|---|---|
| `kafka-python` | `KafkaProducer.send(topic, ...)` | `KafkaConsumer(topic, ...)` or `.subscribe([...])`, then iterated or polled |
| `aiokafka` | `AIOKafkaProducer.send(topic, ...)`, `send_and_wait(topic, ...)` | `AIOKafkaConsumer(topic, ...)` or `.subscribe([...])`, then iterated with `async for`, or `getone()` / `getmany()` |
| `confluent-kafka` | `Producer.produce(topic, ...)` | `Consumer.subscribe([...])`, then `poll()` or `consume()` |
| `pika` | `channel.basic_publish(exchange, routing_key, ...)` | `channel.basic_consume(queue, on_message_callback=...)`, or `channel.consume(queue)` iterated |
| `aio-pika` | `exchange.publish(message, routing_key=...)` | `channel.declare_queue(name)`, then `queue.consume(callback)` or `queue.iterator()` |
| `redis` streams | `xadd(stream, ...)` | `xread({stream: ...})`, `xreadgroup(group, name, {stream: ...})` |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| MS1 | A call site is a send or a receive when it is one of the calls in the table, on a receiver that is a producer, consumer, channel, exchange, queue or client of that library: its class, declared or inferred, is one of the library's classes, or it is a name bound to a call of one of them, in the function, at module level or as a field | Indexer |
| MS2 | The name is the text of the topic, queue or stream argument, worked out by 2b ([FX1](./flow-text.md)): a literal, a constant from another file, a settings default, or a parameter filled at each call site of a helper. Unknown parts are `{?}` | Indexer |
| MS3 | For RabbitMQ, a publish to the default exchange `""` names the queue in `routing_key`. A publish to a named exchange names that exchange as a topic | Indexer |
| MS4 | The broker is the host in the client's connection argument (`bootstrap_servers="kafka:9092"`, `pika.ConnectionParameters("rabbitmq")`, `redis.Redis(host="redis")`): the text up to the first `,`, then up to the first `:`. The host is resolved by `HostIndex::resolve(caller project, host)`. When the result is `Services(s)` and exactly one external service is in `s`, that service is the broker. When the result is `NoServices` (the caller runs on the host), the old rule applies: an `ExternalService` with that name in a stack the caller's project uses is the broker. Several external services, or none, give no broker, and MS7 then uses the declared links. A resolved host never creates a link ([ADR 0025](../../adrs/0025-hosts-in-code-are-resolved-through-shared-networks.md)) | Indexer |
| MS5 | `Sends` starts at the node the send call is in. A send made inside a helper is matched once for each copy 2b carried to a caller, and starts at the copy's owner ([FX3](./flow-text.md)) | Indexer |
| MS6 | `Receives` starts at the function that iterates or polls the consumer, or at the callback registered with it (`on_message_callback=handle`, `queue.consume(handle)`) | Indexer |
| MS7 | A name matches a declared `Topic` or `Queue` with the same name. With a known broker, only the broker's topics and queues are candidates; otherwise only those of the `Publishes` and `Subscribes` links that the calling binary, or else its project, declares | Indexer |
| MS8 | Exactly one candidate gives a `Sends` edge (data `name`) or a `Receives` edge, at the call's site, provenance `TreeSitter`, `resolved_by: MessageMatch`. None or several give an `UnmatchedMessage` with its direction, name, broker and candidates ([G2](../graph-model/analysis-records.md)) | Indexer |
| MS9 | A name that matches no declared topic or queue, or one the caller's project declares no link for, raises one `MessageWithoutLink` warning, with the sending or receiving node as subject. Its message names the link to add. It starts `<qualified name> sends to <name>, which <project> declares no link for` for a send, and `<qualified name> receives from <name>, which <project> declares no link for` for a receive, then names the link | Indexer |
| MS10 | When the value sent is built from an instance of a project class, by `model_dump_json()`, `model_dump()`, `json()`, `dict()`, `asdict(...)` or `json.dumps(...)` of the instance, the class is a payload of the topic, direction `Send` | Indexer |
| MS11 | When the receiving node reads the message's value with `C.model_validate_json(...)`, `C.model_validate(...)`, `C.parse_raw(...)`, `C(**json.loads(...))` or `C(**...)`, `C` a project class, `C` is a payload of the topic, direction `Receive` | Indexer |

## Behaviour

**Acme Shop.**

```python
# billing-api/src/billing/worker.py
producer = KafkaProducer(bootstrap_servers="kafka:9092")
def send_invoice(invoice: Invoice) -> None:
    producer.send("invoice.created", invoice.model_dump_json())

# ledger-api/src/ledger/consumer.py
def run_consume(args):
    for message in KafkaConsumer("invoice.created", bootstrap_servers="kafka:9092"):
        record_entry(Invoice.model_validate_json(message.value))
```

- The broker of both is the external service `kafka`: billing's `worker` and ledger's `consumer` share `acme-backbone` with it, so the host `kafka` resolves to it.
- `send_invoice` gets a `Sends` edge to `kafka/invoice.created`, data `name: "invoice.created"`, and a payload `Invoice`, direction `Send`, because `invoice` is annotated `Invoice`.
- `run_consume` gets a `Receives` edge and a payload `Invoice`, direction `Receive`.
- Billing's `worker` publishes and ledger's `consumer` subscribes to the topic by declared links, so no warning.

A host that resolves to several external services is ambiguous: the call has no broker, and MS7 uses the links the calling binary or project declares.

A send to `"invoice.voided"`, which no link declares, gives an unmatched message with no candidates and a `MessageWithoutLink` whose message starts `billing.worker.send_invoice sends to invoice.voided, which billing-api declares no link for`

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_ms1_kafka_python_send_and_receive` | Unit | The Acme pair above |
| `rule_ms1_aiokafka_send_and_wait` | Unit | `AIOKafkaProducer().send_and_wait("t", v)` sends to `t` |
| `rule_ms1_confluent_produce_and_poll` | Unit | `Producer().produce("t", v)` sends; `c.subscribe(["t"])` then `c.poll()` receives |
| `rule_ms1_pika_basic_consume_callback` | Unit | `channel.basic_consume("q", on_message_callback=handle)` gives `Receives` from `handle` |
| `rule_ms1_aio_pika_queue_consume` | Unit | `q = await channel.declare_queue("q"); await q.consume(handle)` gives `Receives` from `handle` |
| `rule_ms1_redis_streams` | Unit | `r.xadd("s", {...})` sends to `s`; `r.xread({"s": "$"})` receives |
| `rule_ms2_topic_from_a_constant_in_another_file` | Unit | `producer.send(INVOICE_CREATED, v)` with the constant in `outbox.py` names `invoice.created` |
| `rule_ms3_default_exchange_names_a_queue` | Unit | `basic_publish("", "jobs", body)` names the queue `jobs` |
| `rule_ms3_named_exchange_names_a_topic` | Unit | `basic_publish("events", "k", body)` names the topic `events` |
| `rule_ms4_broker_limits_the_candidates` | Unit | Two brokers each declaring `t`: the connection's host picks one |
| `rule_ms4_resolved_host_is_the_broker` | Unit | A caller whose service shares a network with external service `kafka`, host `kafka`: `kafka` is the broker, with no `Uses` edge to its stack |
| `rule_ms4_no_services_falls_back_to_the_stack` | Unit | A caller project with no service: the broker is the `ExternalService` of that name in a stack the project uses |
| `rule_ms4_ambiguous_host_gives_no_broker` | Unit | Two external services named `kafka` on networks the caller shares: no broker, and MS7 uses the declared links |
| `rule_ms4_unknown_host_gives_no_broker` | Unit | A host no service on a shared network has: no broker |
| `rule_ms4_resolution_creates_no_link` | Unit | A resolved broker adds no `Publishes` or `Subscribes` edge |
| `rule_ms5_send_inside_a_helper_from_two_callers` | Unit | Two `Sends` edges, each from its caller |
| `rule_ms7_links_narrow_without_a_broker` | Unit | Unknown broker, one linked topic of the name: a `Sends` edge |
| `rule_ms8_two_candidates_are_unmatched` | Unit | An `UnmatchedMessage` with both candidates |
| `rule_ms9_undeclared_name_warns` | Unit | One `MessageWithoutLink` whose message starts as above |
| `rule_ms10_send_payload` | Unit | `invoice.model_dump_json()` with `invoice: Invoice` gives payload `Invoice`, `Send` |
| `rule_ms11_receive_payload` | Unit | `Invoice.model_validate_json(message.value)` gives payload `Invoice`, `Receive` |
| `acme_messages` | Unit | One `Sends`, one `Receives`, two payloads, no unmatched message, no warning |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Names that exist only at run time | Not planned | Listed as unmatched |
| Payloads built in ways other than the listed calls | Not planned | Not read |
| The event contract in `impact` | `queries` ([contracts](../queries/contracts.md)) | A query over these facts |

## Open questions

| Question | Blocks |
|---|---|
| How does `MessageWithoutLink` name the link to add (python-parsing.md: "It names the link to add")? The reference output stops after "declares no link for.". A suffix like HT12's, `; add {service: <broker>, via: topic, name: <name>, role: publish | subscribe, binary: <binary>} to the links of <project>.`, is the natural form | `rule_ms9_undeclared_name_warns` beyond its start |
| Is `MessageWithoutLink` raised once per call site, or once per node and name? | MS9 counts |
| Which classes of each library count as clients for MS1 (for example `kafka.KafkaProducer` and also `kafka.producer.KafkaProducer`)? The table gives class names, not import paths | MS1 |
| For a consumer subscribed to several topics, is there one `Receives` per topic from the same call? | MS6, MS8 |
