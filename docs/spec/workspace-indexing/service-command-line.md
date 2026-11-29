# Feature: Service command line

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `W16`, `W15` (command words)
Depends on: [compose-files](./compose-files.md), [dockerfiles](./dockerfiles.md), [pyproject-manifest](./pyproject-manifest.md)

## Objective

A service built from a project runs one command line. This feature works it out before any code is parsed, from the compose file and the service's Dockerfile, by Docker's own rules: the build target's stage, `ENTRYPOINT` and `CMD` inherited across stages, compose overrides, variables, and wrappers such as entrypoint scripts and `tini`. It records whether compose or the Dockerfile named the program, and reads which program the line runs and its command words. Three features use the result: [service-matching](./service-matching.md) to find the binary a service runs, [binary-frameworks](./binary-frameworks.md) to find its framework, and [command-matching](../code-indexing/command-matching.md) to find the `Command` it invokes. When it is done, the four built services of Acme Shop have the command lines of the table under Behaviour, each with its source.

## Interface

```rust
// src/use_cases/index/command_line.rs

/// The command line a service runs, as words, and where the part that names the program came from.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct CommandLine { pub words: Vec<String>, pub source: Provenance }   // Compose or Dockerfile

/// What the use case could read of a service's Dockerfile.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum DockerfileText {
    /// The service has no build context, so no Dockerfile is read.
    NotBuilt,
    /// The file named by `dockerfile_path` does not exist or cannot be read.
    Missing,
    /// The file's text.
    Present(String),
}

/// The Dockerfile of a built service, as a path from the workspace root.
/// `stack_folder` is the folder of the stack's first compose file, from the workspace root.
pub fn dockerfile_path(service: &ComposeService, stack_folder: &RelPath) -> Option<RelPath>;

/// The command line, and a `DockerfileUnreadable` warning when the Dockerfile is missing or unreadable.
pub fn resolve_command_line(stack: &ComposeName, service: &Name, compose: &ComposeService,
                            dockerfile: &DockerfileText) -> (Option<CommandLine>, Vec<LayerWarning>);

/// The program a command line runs, and its command words.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Program { pub call: ProgramCall, pub command_words: Vec<String> }

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum ProgramCall {
    /// `python -m <module>`
    Module(String),
    /// `python <path>`, a path ending in `.py`
    File(String),
    /// A script of the project's manifest, with the `module:function` it points to.
    Script { name: String, target: String },
    /// `uvicorn <module>:<attr>`, or `gunicorn ... -k uvicorn.workers.UvicornWorker <module>:<attr>`
    App { module: String, attr: String },
    /// `fastapi run <path>`
    AppFile(String),
}

/// `scripts` are the scripts of the manifest of the service's project.
pub fn program(line: &CommandLine, scripts: &BTreeMap<String, String>) -> Option<Program>;
```

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WE1 | A service's Dockerfile is its `build.dockerfile`, relative to its build context, else `Dockerfile` in its build context. The build context is relative to the folder of the stack's first compose file. A service with no build context runs a stock image, and no Dockerfile is read for it | Indexer |
| WE2 | The stage is the one named by the service's `build.target`, else the last stage | Indexer |
| WE3 | A stage's `ENTRYPOINT` and its `CMD` are each its own, else inherited from its parent stage, and so on up. A stage whose parent is an outside image inherits nothing | Indexer |
| WE4 | The entrypoint is the compose `entrypoint`, else the stage's. The command is the compose `command`, else the stage's, except that a compose `entrypoint` clears the stage's `CMD`. The command line is the entrypoint's words followed by the command's. With neither, there is no command line | Indexer |
| WE5 | In a shell-form instruction, `${NAME}` and `$NAME` are filled from the compose `build.args`, else from the `ARG` and `ENV` defaults. A variable with no value is written `{?}` | Indexer |
| WE6 | Wrappers are passed over: a first word that is a shell script (ending in `.sh`, such as `./entrypoint.sh` or `docker-entrypoint.sh`), `tini`, `dumb-init`, or `gosu` with the user after it. `sh -c "<text>"` and `bash -c "<text>"` are replaced by the words of `<text>` | Indexer |
| WE7 | `source` is `Compose` when compose gave the part that names the program, the first word left after WE6, else `Dockerfile` | Indexer |
| WE8 | A Dockerfile that is missing, or that `read_dockerfile` refuses, gives one `DockerfileUnreadable` warning whose subject is the service. The command line is then worked out from compose alone, as if the service had no Dockerfile | Indexer |
| WE9 | `program` recognises `python -m <module>`, `python <path>.py`, a first word that names a manifest script, `uvicorn <module>:<attr>`, `gunicorn` with `-k uvicorn.workers.UvicornWorker` and a `<module>:<attr>`, and `fastapi run <path>`. Any other line gives no program | Indexer |
| WE10 | For `Module`, `File` and `Script`, the command words are the words after the program up to the first word that starts with `-`. `App` and `AppFile` have none | Indexer |

## Behaviour

**Acme Shop.**

| Service | Compose gives | Dockerfile stage | Command line | Source | Program | Command words |
|---|---|---|---|---|---|---|
| `api` of `billing-api` | target `api` | `api`: `CMD ["uvicorn", "billing.api:app", "--host", "0.0.0.0"]` | `uvicorn billing.api:app --host 0.0.0.0` | `Dockerfile` | `App { module: "billing.api", attr: "app" }` | none |
| `worker` of `billing-api` | target `worker` | `worker`: `CMD ["python", "-m", "billing.worker"]` | `python -m billing.worker` | `Dockerfile` | `Module("billing.worker")` | none |
| `api` of `ledger` | no target | the last and only stage: `CMD ["uvicorn", "ledger.api:app", "--host", "0.0.0.0"]` | `uvicorn ledger.api:app --host 0.0.0.0` | `Dockerfile` | `App { module: "ledger.api", attr: "app" }` | none |
| `consumer` of `ledger` | `command: python -m ledger.consumer run` | its `CMD` is replaced | `python -m ledger.consumer run` | `Compose` | `Module("ledger.consumer")` | `["run"]` |

Billing's Dockerfile is `../billing-api/Dockerfile`: context `.` from the folder `../billing-api` (WE1). `kafka` and `postgres` have no build context: `DockerfileText::NotBuilt`, and no command line.

**Inherited.** A stage `FROM base AS api` with no `CMD`, below `base` with `CMD ["python", "-m", "x"]`, runs `python -m x` (WE3).

**Compose entrypoint.** A compose `entrypoint: ["python", "-m", "x"]` with a stage `CMD ["--port", "80"]` runs `python -m x`: the image's `CMD` is cleared (WE4).

**Variables.** `CMD uvicorn app:app --port ${PORT}` with `build.args: {PORT: "9000"}` gives `... --port 9000`; with `ARG PORT=8000` and no build argument, `... --port 8000`; with neither, `... --port {?}` (WE5).

**Wrappers.** `ENTRYPOINT ["./entrypoint.sh"]` with `CMD ["uvicorn", "x:app"]` runs `uvicorn x:app`. `command: sh -c "python -m x run"` runs `python -m x run`, with source `Compose` (WE6, WE7).

**Scripts.** With ledger's script `ledger-consumer = "ledger.consumer:main"`, the line `ledger-consumer replay --from 2026-11-01` gives `Script { name: "ledger-consumer", target: "ledger.consumer:main" }` and command words `["replay"]` (WE9, WE10).

**A missing Dockerfile.** A built service whose Dockerfile does not exist gives one `DockerfileUnreadable` with `Subject::Service`. If compose gives a `command`, that is its command line, with source `Compose`; otherwise it has none (WE8).

## Errors

None. A missing or unreadable Dockerfile is the warning of WE8, not an error.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `acme_command_lines` | Unit | The four rows of the Acme table: words, source, program and command words |
| `rule_we1_dockerfile_is_found_in_the_context` | Unit | `build: {context: ., dockerfile: docker/api.Dockerfile}` in `../billing-api` gives `../billing-api/docker/api.Dockerfile`; no context gives `None` |
| `rule_we2_target_picks_the_stage_and_the_last_stage_is_the_default` | Unit | Both |
| `rule_we3_cmd_is_inherited_from_the_parent_stage` | Unit | A stage with no `CMD` runs its parent's |
| `rule_we4_compose_command_replaces_cmd` | Unit | The compose command runs; source `Compose` |
| `rule_we4_compose_entrypoint_clears_cmd` | Unit | The image's `CMD` is not run |
| `rule_we5_shell_form_variables_are_filled` | Unit | `${PORT}` from `build.args`, then from `ARG` |
| `rule_we5_unknown_variable_is_unknown` | Unit | `{?}` |
| `rule_we6_entrypoint_script_is_a_wrapper` | Unit | `ENTRYPOINT ["./entrypoint.sh"]` with `CMD ["uvicorn", "x:app"]` runs uvicorn |
| `rule_we6_sh_c_runs_its_string` | Unit | `sh -c "python -m x run"` gives `python -m x run` |
| `rule_we7_source_follows_the_program` | Unit | A compose `command: python -m x` with a Dockerfile `ENTRYPOINT ["./entrypoint.sh"]` gives `Compose`; a Dockerfile `CMD` alone gives `Dockerfile` |
| `rule_we8_missing_dockerfile_warns` | Unit | One `DockerfileUnreadable` with the service as subject; the command line comes from compose alone |
| `rule_we9_programs_are_recognised` | Unit | Each of the six forms gives its `ProgramCall`; `node server.js` gives none |
| `rule_we10_command_words_stop_at_the_first_option` | Unit | `python -m ledger.consumer replay --from x` gives `["replay"]` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Matching command words to `Command` nodes, `Invokes` edges and `CommandNotFound` | [command-matching](../code-indexing/command-matching.md) | Commands exist only after the code is parsed |
| A command line given by an outside base image | Later | Only the workspace's own files are read (ADR 0021) |

## Open questions

| Question | Blocks |
|---|---|
| How shell-form text and compose strings are split into words: at whitespace only, or honouring quotes as a shell does? | WE4, WE6, WE9 |
| Which of `ARG` and `ENV` wins when both give a default for one name, and are a parent stage's defaults used? | WE5 |
| Are variables in a compose `command` or `entrypoint` filled too, and from what? | WE5 |
| Is `--` after `tini` or `dumb-init` passed over with it? | WE6 |
| Which interpreter names count as `python`: `python3`, `python3.12`, a path such as `/usr/local/bin/python`? Are options before `-m`, such as `python -u -m x`, passed over? | WE9 |
| A `build.target` that names no stage | WE2 |
| Does `fastapi run` with no path, or with a module, give a program? | WE9 |
| The message text of `DockerfileUnreadable` | WE8 |
