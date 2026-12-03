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

Clients recognised. A client is recognised by the import path of its class, read through the file's imports, aliases included: `import kafka as k` makes `k.KafkaProducer` the class `kafka.KafkaProducer`, and `from redis import asyncio as aredis` makes `aredis.Redis` the class `redis.asyncio.Redis`. A class reached by any other path is not recognised.

| Library | Class (import path) | Call | Argument that names the target | Direction |
|---|---|---|---|---|
| `kafka-python` | `kafka.KafkaProducer` | `send(topic, ...)` | argument 0, or `topic=` | Send |
| `kafka-python` | `kafka.KafkaConsumer` | `KafkaConsumer(*topics, ...)` | every positional string argument | Receive |
| `kafka-python`, `aiokafka` | `kafka.KafkaConsumer`, `aiokafka.AIOKafkaConsumer` | `.subscribe(topics=[...])` or `.subscribe([...])` | each string in the list | Receive |
| `aiokafka` | `aiokafka.AIOKafkaProducer` | `send(topic, ...)`, `send_and_wait(topic, ...)` | argument 0, or `topic=` | Send |
| `aiokafka` | `aiokafka.AIOKafkaConsumer` | `AIOKafkaConsumer(*topics, ...)` | every positional string argument | Receive |
| `confluent-kafka` | `confluent_kafka.Producer` | `produce(topic, ...)` | argument 0, or `topic=` | Send |
| `confluent-kafka` | `confluent_kafka.Consumer` | `subscribe([...])` | each string in the list | Receive |
| `pika` | the channel of a `pika.BlockingConnection` | `basic_publish(exchange=..., routing_key=...)`, or arguments 0 and 1 | `routing_key`, as a queue, when `exchange` is `''` or missing; otherwise the `exchange` name, as a topic | Send |
| `pika` | the channel of a `pika.BlockingConnection` | `basic_consume(queue=...)`, or argument 0 | the queue | Receive |
| `pika` | the channel of a `pika.BlockingConnection` | `queue_declare(queue=...)` | declares only: no edge | none |
| `aio-pika` | the channel, exchange and queue of `aio_pika.connect` or `aio_pika.connect_robust` | `exchange.publish(message, routing_key=...)`; `channel.declare_queue(name)` then `queue.consume(callback)` or `queue.iterator()` | the `routing_key` as MS3 says; the queue name | Send, Receive |
| `redis` | `redis.Redis`, `redis.asyncio.Redis` | `xadd(name, ...)` | argument 0, or `name=`, a stream | Send |
| `redis` | `redis.Redis`, `redis.asyncio.Redis` | `xread({stream: id, ...})`, `xreadgroup(group, consumer, {stream: id})` | each string key of the dict | Receive |
| `redis` | `redis.Redis`, `redis.asyncio.Redis` | `publish(channel, msg)` | argument 0, a channel, matched as a topic | Send |
| `redis` | `redis.Redis`, `redis.asyncio.Redis`, and `pubsub()` of one | `subscribe(*channels)` | each string argument, a channel | Receive |
| `redis` | the same | `psubscribe(*patterns)` | each string argument; a pattern is never matched | Receive |

The channel of a `pika.BlockingConnection` is a name bound once to `<connection>.channel()`, with `<connection>` bound once to `pika.BlockingConnection(...)`; `aio-pika` and `redis` `pubsub()` receivers are found the same way. Only the libraries in this table are read.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| MS1 | A call site is a send or a receive when it is one of the calls in the table, on a receiver that is a client of that library: its class, declared or inferred, has one of the import paths in the table, or it is a name bound once to a call of one of them, in the function, at module level or as a field, or to a value built from one as the table says | Indexer |
| MS2 | The name is the text of the argument the table names, worked out by 2b ([FX1](./flow-text.md)): a string literal, a name bound once to a string literal (in the same scope, at module level or in another file), a settings default, or a parameter filled at each call site of a helper. Every string in a list, every positional string of a consumer and every string key of a dict is a name of its own, and each is matched as MS7 and MS8 say, so one call can give several edges. A text with an unknown part, `{?}`, matches no declared name and gives an unmatched message. `queue_declare` and `psubscribe` give no edge; `psubscribe` gives an unmatched message for each pattern, and no `MessageWithoutLink` | Indexer |
| MS3 | For RabbitMQ, a publish to the default exchange `""` names the queue in `routing_key`. A publish to a named exchange names that exchange as a topic | Indexer |
| MS4 | The broker is the host in the client's connection argument (`bootstrap_servers="kafka:9092"`, `pika.ConnectionParameters("rabbitmq")`, `redis.Redis(host="redis")`): the text up to the first `,`, then up to the first `:`. The host is resolved by `HostIndex::resolve(caller project, host)`. When the result is `Services(s)` and exactly one external service is in `s`, that service is the broker. When the result is `NoServices` (the caller runs on the host), the old rule applies: an `ExternalService` with that name in a stack the caller's project uses is the broker. Several external services, or none, give no broker, and MS7 then uses the declared links. A resolved host never creates a link ([ADR 0025](../../adrs/0025-hosts-in-code-are-resolved-through-shared-networks.md)) | Indexer |
| MS5 | `Sends` starts at the node the send call is in. A send made inside a helper is matched once for each copy 2b carried to a caller, and starts at the copy's owner ([FX3](./flow-text.md)) | Indexer |
| MS6 | `Receives` starts at the function that iterates or polls the consumer, or at the callback registered with it (`on_message_callback=handle`, `queue.consume(handle)`) | Indexer |
| MS7 | A name matches a declared `Topic` or `Queue` with the same name. With a known broker, only the broker's topics and queues are candidates; otherwise only those of the `Publishes` and `Subscribes` links that the calling binary, or else its project, declares | Indexer |
| MS8 | Exactly one candidate gives a `Sends` edge (data `name`) or a `Receives` edge, at the call's site, provenance `TreeSitter`, `resolved_by: MessageMatch`. None or several give an `UnmatchedMessage` with its direction, name, broker and candidates ([G2](../graph-model/analysis-records.md)) | Indexer |
| MS9 | A name that matches no declared topic or queue, or one the caller's project declares no link for, raises one `MessageWithoutLink` warning, with the sending or receiving node as subject. Its message is the `MessageWithoutLink` template of [warnings-and-checkouts](../graph-model/warnings-and-checkouts.md#messages), which names the link to add | Indexer |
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

A send to `"invoice.voided"`, which no link declares, gives an unmatched message with no candidates and a `MessageWithoutLink` whose message is `"billing.worker.send_invoice" sends to "invoice.voided", which "billing-api" declares no link for: add a link with via "topic", name "invoice.voided" and role "publish" to the links of "billing-api"`

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_ms1_kafka_python_send_and_receive` | Unit | The Acme pair above |
| `rule_ms1_aiokafka_send_and_wait` | Unit | `AIOKafkaProducer().send_and_wait("t", v)` sends to `t` |
| `rule_ms6_consumer_of_two_topics_gives_two_receives` | Unit | `KafkaConsumer("a", "b")` iterated in one function gives two `Receives` edges from it, one per topic |
| `rule_ms1_confluent_produce_and_poll` | Unit | `Producer().produce("t", v)` sends; `c.subscribe(["t"])` then `c.poll()` receives |
| `rule_ms1_pika_basic_consume_callback` | Unit | `channel.basic_consume("q", on_message_callback=handle)` gives `Receives` from `handle` |
| `rule_ms1_aio_pika_queue_consume` | Unit | `q = await channel.declare_queue("q"); await q.consume(handle)` gives `Receives` from `handle` |
| `rule_ms1_redis_streams` | Unit | `r.xadd("s", {...})` sends to `s`; `r.xread({"s": "$"})` receives |
| `rule_ms2_topic_from_a_constant_in_another_file` | Unit | `producer.send(INVOICE_CREATED, v)` with the constant in `outbox.py` names `invoice.created` |
| `rule_ms1_kafka_import_alias` | Unit | `import kafka as k; k.KafkaProducer(...).send("t", v)` sends to `t` |
| `rule_ms1_kafka_class_by_another_path_is_not_a_client` | Unit | `from kafka.producer import KafkaProducer` then `.send("t", v)` gives no edge and no unmatched message |
| `rule_ms1_kafka_send_topic_keyword` | Unit | `producer.send(topic="t", value=v)` sends to `t` |
| `rule_ms1_kafka_consumer_every_positional_topic` | Unit | `KafkaConsumer("a", "b", bootstrap_servers="kafka:9092")` gives `Receives` for `a` and for `b` |
| `rule_ms1_subscribe_list_and_keyword` | Unit | `c.subscribe(["a"])` and `c.subscribe(topics=["b"])` give `Receives` for `a` and `b` |
| `rule_ms1_pika_publish_default_exchange` | Unit | `channel.basic_publish(exchange='', routing_key="jobs", body=b)` sends to queue `jobs`; with `exchange` missing, the same |
| `rule_ms1_pika_publish_named_exchange` | Unit | `basic_publish(exchange="events", routing_key="k", body=b)` sends to `events` |
| `rule_ms1_pika_basic_consume_positional` | Unit | `channel.basic_consume("q", cb)` gives `Receives` for `q` |
| `rule_ms1_pika_queue_declare_gives_no_edge` | Unit | `channel.queue_declare(queue="q")` alone gives no edge and no unmatched message |
| `rule_ms1_redis_xadd_name_keyword` | Unit | `r.xadd(name="s", fields={...})` sends to `s` |
| `rule_ms1_redis_xreadgroup_dict_keys` | Unit | `r.xreadgroup("g", "c", {"a": ">", "b": ">"})` gives `Receives` for `a` and `b` |
| `rule_ms1_redis_publish_and_subscribe` | Unit | `r.publish("ch", m)` sends to topic `ch`; `p = r.pubsub(); p.subscribe("ch")` receives `ch` |
| `rule_ms1_redis_psubscribe_is_unmatched` | Unit | `p.psubscribe("a.*")` gives an `UnmatchedMessage` named `a.*` and no `MessageWithoutLink` |
| `rule_ms1_redis_asyncio_class` | Unit | `redis.asyncio.Redis().xadd("s", {...})` sends to `s` |
| `rule_ms2_non_literal_argument_is_unmatched` | Unit | `producer.send(compute_topic(), v)` gives an `UnmatchedMessage` with name `{?}` |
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
| `rule_ms9_undeclared_name_warns` | Unit | One `MessageWithoutLink` whose message is exactly the text above (MS9) |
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
| Is `MessageWithoutLink` raised once per call site, or once per node and name? | MS9 counts |
