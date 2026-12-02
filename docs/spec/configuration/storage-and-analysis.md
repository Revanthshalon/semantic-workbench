# Feature: Storage and analysis

Status: draft
Module: [`configuration`](./README.md)
Capabilities: `C15`
Depends on: [raw-configuration](./raw-configuration.md), [project-list](./project-list.md)

## Objective

This feature defines two small optional sections: `storage`, where the graph file is kept, and `analysis`, how far `index` carries types and text through calls once every file is read. Release 1 has one store, SQLite; the Memgraph fields are part of the format so that a configuration written for it later reads, and are refused now with a message. When it is done, `Storage`, `StorageBackend` and `Analysis` exist with their defaults, and `validate` refuses a backend other than `sqlite`, any Memgraph field, and a `flow_rounds` outside `0` to `100`.

## Interface

**YAML fields** of `storage`. The section is optional; `workbench init` writes it.

| Field | Default | Meaning |
|---|---|---|
| `backend` | `sqlite` | Release 1 accepts only `sqlite` |
| `path` | `.workbench/graph.db` | The graph file, relative to the workspace root or absolute |
| `host`, `port` | `localhost`, `7687` | Memgraph only. Refused in Release 1 |
| `namespace` | | Memgraph only: one per workspace, unique on that Memgraph. Refused in Release 1 |
| `username`, `password_env` | | Memgraph only, optional. `password_env` is the name of the variable that holds the password. Refused in Release 1 |

**YAML fields** of `analysis`. The section is optional.

| Field | Default | Meaning |
|---|---|---|
| `flow_rounds` | `10` | How many call levels types and text are carried through calls: types into parameters, returns and fields that have no annotation, and text into the paths of HTTP calls made inside helpers. A whole number from `0` to `100`. `0` turns it off |

```rust
// raw.rs
#[derive(Debug, Clone, PartialEq, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RawStorage {
    pub backend: Option<String>,
    pub path: Option<String>,
    // Read so that they can be refused under CF13, not as unknown fields:
    pub host: Option<String>,
    pub port: Option<u16>,
    pub namespace: Option<String>,
    pub username: Option<String>,
    pub password_env: Option<String>,
}
#[derive(Debug, Clone, PartialEq, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RawAnalysis { pub flow_rounds: Option<u32> }

// model.rs
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Storage {
    pub backend: StorageBackend,     // Sqlite by default
    pub path: RelOrAbsPath,          // ".workbench/graph.db" by default
}
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum StorageBackend { Sqlite }

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct Analysis {
    pub flow_rounds: u32,            // 0 to 100, 10 by default
}
```

`RelOrAbsPath` is from [project-list](./project-list.md). The store opens `Storage::path` resolved against the workspace root ([opening-the-store](../storage/opening-the-store.md)). The flow analysis reads `Analysis::flow_rounds` ([flow-types](../code-indexing/flow-types.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CF13 | `storage.backend` is `sqlite`. `storage.backend: memgraph`, or any Memgraph field (`host`, `port`, `namespace`, `username`, `password_env`), is refused with a message that says only `sqlite` is supported. `analysis.flow_rounds` is a whole number from `0` to `100` | Build |

## Behaviour

**Defaults.** Acme Shop writes neither section: `Storage { backend: Sqlite, path: ".workbench/graph.db" }` and `Analysis { flow_rounds: 10 }`.

**A custom path.** `storage.path: /var/cache/acme/graph.db` is kept as absolute. `workbench` does nothing to keep such a file out of git ([graph-file-ignored](../ground-rules/graph-file-ignored.md)).

**Memgraph.** `backend: memgraph` gives CF13 at `storage.backend`, with a message that contains `sqlite`. `host: localhost` under `storage`, with no backend, gives CF13 at `storage.host`.

**Another backend.** `backend: postgres` gives CF13 at `storage.backend`.

**`flow_rounds`.** `0` and `100` are accepted; `0` turns the analysis off. `101` gives CF13 at `analysis.flow_rounds`. Each round carries types one call deeper; most code settles in 2 to 4 rounds, and the analysis stops as soon as a round changes nothing. Hitting the limit makes nothing wrong: `index` and `status` warn, and deeper parameters stay untyped ([flow-types](../code-indexing/flow-types.md)).

## Errors

Messages are exact templates ([config-errors](./config-errors.md#messages)). Every Memgraph refusal says that only `sqlite` is supported.

| Condition | Error or code | Field and message | Exit code |
|---|---|---|---|
| `backend: memgraph` | `ConfigProblem { rule: Cf13, .. }` | `storage.backend`: `memgraph is not supported yet: only "sqlite" is supported` | `1` |
| Another `backend` | `ConfigProblem { rule: Cf13, .. }` | `storage.backend`: `unknown backend "<name>": only "sqlite" is supported` | `1` |
| A Memgraph field (`host`, `port`, `namespace`, `username`, `password_env`) | `ConfigProblem { rule: Cf13, .. }` | `storage.<field>`: `"<field>" is for memgraph: only "sqlite" is supported` | `1` |
| `flow_rounds` outside `0` to `100` | `ConfigProblem { rule: Cf13, .. }` | `analysis.flow_rounds`: `must be a whole number from 0 to 100, not <n>` | `1` |

## Success criteria

The rule tests run through `validate` ([validated-model](./validated-model.md)).

| Test | Level | Asserts |
|---|---|---|
| `storage_and_analysis_default` | Unit | A configuration with neither section has backend `Sqlite`, path `.workbench/graph.db`, `flow_rounds` `10` |
| `memgraph_backend_is_refused` | Unit | `backend: memgraph` gives exactly one problem, `Cf13` at `storage.backend`, whose message contains `sqlite` |
| `rule_cf13_memgraph_field_is_refused` | Unit | `host: localhost` gives exactly one problem, `Cf13` at `storage.host`, whose message contains `sqlite` |
| `rule_cf13_unknown_backend_is_refused` | Unit | `backend: postgres` gives exactly one problem, `Cf13` |
| `rule_cf13_flow_rounds_above_100_is_refused` | Unit | `flow_rounds: 101` gives exactly one problem, `Cf13` at `analysis.flow_rounds` |
| `flow_rounds_bounds_are_accepted` | Unit | `flow_rounds: 0` and `flow_rounds: 100` give no problem |
| `absolute_storage_path_is_kept` | Unit | `path: /var/cache/acme/graph.db` gives `is_absolute` true |
| `rule_cf13_message_text` | Unit | `backend: memgraph` prints `storage.backend: memgraph is not supported yet: only "sqlite" is supported (CF13)`; `backend: postgres` prints `storage.backend: unknown backend "postgres": only "sqlite" is supported (CF13)`; `host: localhost` prints `storage.host: "host" is for memgraph: only "sqlite" is supported (CF13)`; `flow_rounds: 101` prints `analysis.flow_rounds: must be a whole number from 0 to 100, not 101 (CF13)` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| A Memgraph store | Later | The `memgraph` feature stays a stub |
| Opening the store at `storage.path` | `storage` | [opening-the-store](../storage/opening-the-store.md) |
| Running the flow analysis, and the warning when the limit stops it | `code-indexing` | [flow-types](../code-indexing/flow-types.md) |

## Open questions

| Question | Blocks |
|---|---|
| A negative or fractional `flow_rounds`, such as `-1` or `2.5`: a `SyntaxError` from the `u32` field, or a CF13 problem as "a whole number" suggests? | storage-and-analysis |
