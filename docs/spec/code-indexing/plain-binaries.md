# Feature: Plain binaries

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I17`
Depends on: [python-references](./python-references.md), [reach](./reach.md)

## Objective

A binary whose framework is decided as vanilla, such as a worker, a consumer, a scheduled job or a command-line tool, starts from its entry file. This feature fixes how such a binary's start shows in the graph: its module-level code, the main guard, `asyncio.run`, a `python -m` entry and callbacks, so that the code it runs is the walk from the binary through its entry. No new command is needed: the query layer already walks these edges. When it is done, billing's `worker` reaches `send_invoice` from its entry, and a function passed to `Thread(target=f)` is reached.

## Interface

None of its own. It relies on [python-references](./python-references.md) for the edges and on [reach](./reach.md) for the walk. The binary's framework is decided by `workspace-indexing` ([binary-frameworks](../workspace-indexing/binary-frameworks.md)).

| Construct | What the graph gets |
|---|---|
| Module-level code in the entry file | `Calls`, `Instantiates` and `References` from the entry `File` |
| `if __name__ == "__main__": main()` | A `Calls` edge from the `File` to `main` |
| `asyncio.run(main())` | `Calls` to `main`; the call to `asyncio.run` stays unresolved |
| `python -m ledger.consumer run` as a service's command | The module names the file `ledger/consumer.py`, or `ledger/consumer/__main__.py` for a package |
| `Thread(target=f)`, `signal.signal(..., f)`, `atexit.register(f)`, `executor.submit(f)`, `parser.set_defaults(func=f)` | `References` to `f` |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| PB1 | What a plain binary runs is what its `Binary` root reaches ([RC1](./reach.md)): the walk from the binary through `EntryPoint` to the entry `File`, and on over `Imports`, `Calls`, `Instantiates`, `References` and the other edges reach follows | Indexer |
| PB2 | The code of `if __name__ == "__main__":` belongs to the `File` ([PD14](./python-definitions.md)), so `main()` there is a `Calls` edge from the `File` | Indexer |
| PB3 | In `asyncio.run(main())`, the inner call `main()` is a call site and a `Calls` reference of its own, so it resolves to `main` while `asyncio.run` stays unresolved | Indexer |
| PB4 | A module named by `python -m <module>` maps to the file `<module path>.py`, or `<module path>/__main__.py` when the module is a package. The configured `entry` stays the binary's entry; the module only gives a module root ([RC2](./reach.md)) and the command words ([command-matching](./command-matching.md)) | Indexer |

## Behaviour

**Acme Shop.** Billing's `worker` binary has entry `src/billing/worker.py`:

```python
producer = KafkaProducer(bootstrap_servers="kafka:9092")
repo = InvoiceRepo()
def send_invoice(invoice: Invoice) -> None: ...
def relay_once() -> None: ... send_invoice(...) ... process(repo)
def main() -> None:
    while True:
        relay_once(); time.sleep(1)
if __name__ == "__main__":
    main()
```

The `File` calls `main` (PB2), `main` calls `relay_once`, `relay_once` calls `send_invoice` and `process`, so the `worker` root reaches all of them, and through its imports `services.py`, `repo.py`, `outbox.py`, `db.py` and `settings.py`. Ledger's `consumer` reaches `main`, and through `References` from `set_defaults(func=...)`, `run_consume` and `run_replay`.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_pb1_worker_reaches_send_invoice` | Unit | The Acme `worker` root reaches `billing.worker.send_invoice` |
| `rule_pb1_thread_target_is_reached` | Unit | `Thread(target=f)` in the entry reaches `f` |
| `rule_pb2_main_guard_calls_main` | Unit | A `Calls` edge from the `File` to `main` |
| `rule_pb3_asyncio_run_calls_main` | Unit | `asyncio.run(main())` gives `Calls` to `main` and leaves `asyncio.run` unresolved |
| `rule_pb4_package_main_module` | Unit | `python -m pkg` with `src/pkg/__main__.py` gives a module root at that file |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| What a binary does at run time: a consumer loop, a schedule, a retry policy | Not planned | The graph shows the calls, not what they mean |
| Click and Typer commands | Later | Profiles of later releases |
| Reporting a plain binary's entry that "does nothing" | Not planned | python-parsing.md mentions it only as a reason to decide the framework before parsing (ADR 0015); no warning code exists for it |

## Open questions

None.
