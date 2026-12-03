# Feature: Command matching

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `W15`
Depends on: [argparse-commands](./argparse-commands.md)

## Objective

A compose service that runs a command-line binary usually runs one of its commands: `python -m ledger.consumer run`. Stage 2f links the service to that `Command` with an `Invokes` edge, so `impact` names only the services that run the command, not every service that runs the binary (ADR 0020). `workspace-indexing` works out each service's command line and its words; this feature matches them to the binary's `Command` nodes. When it is done, ledger's `consumer` service has an `Invokes` edge to `ledger-consumer run`, and no service invokes `ledger-consumer replay`.

## Interface

```rust
// src/use_cases/index/commands.rs
pub struct CommandOutput { pub edges: Vec<Edge>, pub warnings: Vec<Warning> }
/// A service, its command line and the program that line runs, as workspace-indexing worked them out.
pub struct ServiceProgram { pub service: NodeId, pub line: CommandLine, pub program: Option<Program> }
pub fn match_commands(graph: &Graph, services: &[ServiceProgram]) -> CommandOutput;
```

`CommandLine` (the words and the `source`, `Compose` or `Dockerfile`), `Program` and `ProgramCall` are `workspace-indexing`'s, from `resolve_command_line` and `program` ([service-command-line](../workspace-indexing/service-command-line.md)); `program` reads scripts from `Manifest::scripts` ([pyproject-manifest](../workspace-indexing/pyproject-manifest.md)). Which lines give a program is [WE9](../workspace-indexing/service-command-line.md), and the command words are [WE10](../workspace-indexing/service-command-line.md). `Invokes { words }` is a graph-model edge kind; [E13](../graph-model/provenance-and-resolution.md) gives it `resolved_by: CommandMatch`.

| Form | Program | Command words |
|---|---|---|
| `python -m ledger.consumer replay --from x` | The module `ledger.consumer` | `replay` |
| `python src/ledger/consumer.py replay` | The file | `replay` |
| `ledger-consumer replay` | A script of the project's `pyproject.toml` that points to the module | `replay` |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CM1 | Only a service whose `Program` is `ProgramCall::Module`, `File` or `Script` ([WE9](../workspace-indexing/service-command-line.md)) can invoke a command. `Module(m)` names the module `m`, `File(p)` the file `p`, and `Script { target, .. }` the module before the `:` of `target`. A service with no `Program`, or with `App` or `AppFile`, gets no `Invokes` edge | Indexer |
| CM2 | The program must be the entry of the binary the service runs (the target of the service's `Runs` edge): the module of that entry `File`, or its path. Otherwise the service gets no `Invokes` edge | Indexer |
| CM3 | The command words are `Program::command_words`, as [WE10](../workspace-indexing/service-command-line.md) gives them | Indexer |
| CM4 | The command words are matched against the paths of the `Command` nodes in the binary's entry file: a command matches when its path is a non-empty prefix of the words, and the longest matching path wins | Indexer |
| CM5 | A match gives one `Invokes` edge from the service to the command, with data `words` (the command words as written), no site, the provenance of the command line (`Compose` or `Dockerfile`) and `resolved_by: CommandMatch` | Indexer |
| CM6 | Command words that match no command raise one `CommandNotFound` warning with the service as subject. Its message is `service "<service>" runs command words "<words>", which name no command of binary "<binary>"`, the words joined by spaces | Indexer |
| CM7 | A service that runs the program with no command words, or whose binary's entry has no `Command` nodes, gets no `Invokes` edge and no warning: it runs the binary as a whole | Indexer |

## Behaviour

**Acme Shop.**

| Service | Command line | Result |
|---|---|---|
| ledger's `consumer` | `python -m ledger.consumer run`, from compose | `Invokes` to `ledger.consumer@ledger-consumer run`, `words: ["run"]`, provenance `Compose` |
| ledger's `api` | `uvicorn ledger.api:app --host 0.0.0.0`, from its Dockerfile | no edge: its program is `App` (CM1) |
| billing's `api` | `uvicorn billing.api:app --host 0.0.0.0`, from the `api` stage | no edge |
| billing's `worker` | `python -m billing.worker`, from the `worker` stage | no edge: no command words |

A change in `run_replay` reaches the command `ledger-consumer replay`, which no service invokes, so `impact` names no service.

A command line `python -m ledger.consumer reindex` gives `Service consumer runs command words reindex, which name no command of binary consumer.`

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_cm1_module_form` | Unit | `ProgramCall::Module("ledger.consumer")` with words `["run"]` finds `ledger-consumer run` |
| `rule_cm1_file_form` | Unit | `ProgramCall::File("src/ledger/consumer.py")` with words `["replay"]` finds `ledger-consumer replay` |
| `rule_cm1_script_form` | Unit | `ProgramCall::Script { name: "ledger-consumer", target: "ledger.consumer:main" }` with words `["replay"]` finds `ledger-consumer replay` |
| `rule_cm2_program_must_be_the_entry` | Unit | `python -m ledger.other run` for the `consumer` binary gives no edge |
| `rule_cm1_app_program_invokes_nothing` | Unit | `ProgramCall::App { module: "ledger.api", attr: "app" }` gives no edge |
| `rule_cm3_words_come_from_the_program` | Unit | A `Program` with `command_words == ["replay"]` for `python -m ledger.consumer replay --from x` gives `Invokes` with `words == ["replay"]` |
| `rule_cm4_longest_path_wins` | Unit | Commands `db` and `db migrate`, words `db migrate up`: `db migrate` |
| `rule_cm5_invokes_edge_data` | Unit | `words == ["run"]`, provenance `Compose`, `CommandMatch`, no site |
| `rule_cm5_dockerfile_provenance` | Unit | A command line from a Dockerfile gives provenance `Dockerfile` |
| `rule_cm6_unknown_command_word_warns` | Unit | One `CommandNotFound`, whose message is exactly the text above, for service `api` with words `serve --fast` and binary `app`: `service "api" runs command words "serve --fast", which name no command of binary "app"` |
| `rule_cm7_no_words_no_edge` | Unit | `python -m billing.worker` gives no edge and no warning |
| `acme_invokes` | Unit | Exactly one `Invokes` edge, from `consumer` to `ledger-consumer run` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Working out a service's command line from compose and its Dockerfile, wrappers, variables | `workspace-indexing` ([service-command-line](../workspace-indexing/service-command-line.md)) | Owner decision 1 |
| Click and Typer commands | Later | Their profiles |

## Open questions

| Question | Blocks |
|---|---|
| Are a binary's commands only those in its entry file (CM4), or every `Command` its entry reaches? | CM4 for commands defined in other modules |
