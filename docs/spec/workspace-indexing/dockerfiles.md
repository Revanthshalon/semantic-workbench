# Feature: Dockerfiles

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `W16`
Depends on: none

## Objective

A built service usually takes its command line from its Dockerfile, not from compose: billing's `api` stage ends in `CMD ["uvicorn", "billing.api:app", "--host", "0.0.0.0"]`. This feature reads a Dockerfile into its stages, keeping only the five instructions that decide the command line. [service-command-line](./service-command-line.md) then applies Docker's rules to them. When it is done, `read_dockerfile` gives billing's three stages and ledger's one stage with their `CMD`, and refuses a Dockerfile it cannot read with the line at fault.

## Interface

```rust
// src/adapters/driven/parse/dockerfile.rs

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Dockerfile { pub stages: Vec<Stage> }   // in file order

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Stage {
    /// The `AS` name, if any.
    pub name: Option<String>,
    /// The image or earlier stage after `FROM`, as written.
    pub from: String,
    /// `ARG` names, each with its default if one is given.
    pub args: BTreeMap<String, Option<String>>,
    /// `ENV` names and values.
    pub env: BTreeMap<String, String>,
    pub entrypoint: Option<Instruction>,
    pub cmd: Option<Instruction>,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum Instruction {
    /// The exec form: `["uvicorn", "billing.api:app"]`.
    Exec(Vec<String>),
    /// The shell form: `uvicorn billing.api:app`, as written after the instruction.
    Shell(String),
}

#[derive(Debug, Clone, PartialEq, Eq)]   // and `Display`, `Error`: text open
pub enum DockerfileError {
    /// The Dockerfile cannot be read at this line.
    Syntax { line: Line, message: String },
}

pub fn read_dockerfile(text: &str) -> Result<Dockerfile, DockerfileError>;
```

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WF1 | Only `FROM`, `ARG`, `ENV`, `ENTRYPOINT` and `CMD` are read. Every other instruction, such as `RUN`, `COPY`, `WORKDIR`, `EXPOSE` or `HEALTHCHECK`, is skipped | Indexer |
| WF2 | Each `FROM <image> [AS <name>]` starts a stage. `from` holds the image or the name of an earlier stage, as written | Indexer |
| WF3 | `ENTRYPOINT` and `CMD` written as a JSON array of strings are `Exec`; written any other way they are `Shell`. A later `ENTRYPOINT` or `CMD` in a stage replaces an earlier one | Indexer |
| WF4 | A line ending in `\` continues on the next line, and the two are read as one instruction. A line whose first non-blank character is `#`, including a `# syntax=` line, is a comment | Indexer |
| WF5 | `ARG <name>` and `ARG <name>=<default>` add to the stage's `args`. `ENV <name>=<value>` adds to its `env` | Indexer |
| WF6 | A Dockerfile that cannot be read gives `DockerfileError::Syntax` with the line at fault | Indexer |

## Behaviour

**Billing.**

```dockerfile
# billing-api/Dockerfile
FROM python:3.12-slim AS base
WORKDIR /app
COPY . .
RUN pip install .

FROM base AS api
CMD ["uvicorn", "billing.api:app", "--host", "0.0.0.0"]

FROM base AS worker
CMD ["python", "-m", "billing.worker"]
```

gives three stages. `base` is `from: "python:3.12-slim"`, with no `CMD`. `api` is `from: "base"`, with `cmd: Exec(["uvicorn", "billing.api:app", "--host", "0.0.0.0"])`. `worker` is `from: "base"`, with `cmd: Exec(["python", "-m", "billing.worker"])`. The first line is a comment (WF4), and `WORKDIR`, `COPY` and `RUN` are skipped (WF1).

**Ledger.** One stage with no name, `from: "python:3.12-slim"`, and `cmd: Exec(["uvicorn", "ledger.api:app", "--host", "0.0.0.0"])`.

**Shell form and continuation.**

```dockerfile
FROM python:3.12
ARG PORT=8000
CMD uvicorn app:app \
    --port ${PORT}
```

gives `args == {"PORT": Some("8000")}` and `cmd: Shell("uvicorn app:app --port ${PORT}")` (WF3, WF4, WF5). Variables are filled by [service-command-line](./service-command-line.md), not here.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A Dockerfile that cannot be read | `DockerfileError::Syntax { line, message }` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `acme_billing_dockerfile` | Unit | Stages `base`, `api` and `worker`; `api`'s `CMD` is `Exec(["uvicorn", "billing.api:app", "--host", "0.0.0.0"])`, `worker`'s is `Exec(["python", "-m", "billing.worker"])` |
| `acme_ledger_dockerfile` | Unit | One stage with no name and `CMD` `Exec(["uvicorn", "ledger.api:app", "--host", "0.0.0.0"])` |
| `rule_wf1_other_instructions_are_skipped` | Unit | `RUN`, `COPY`, `EXPOSE` and `HEALTHCHECK` leave no trace in the stage |
| `rule_wf2_from_names_an_earlier_stage` | Unit | `FROM base AS api` gives `name: Some("api")`, `from: "base"` |
| `rule_wf3_both_forms_are_read` | Unit | `CMD ["a", "b"]` is `Exec`, `CMD a b` is `Shell("a b")`; a second `CMD` replaces the first |
| `rule_wf4_continuations_and_comments` | Unit | A continued `CMD` is read as one instruction; `# syntax=docker/dockerfile:1` is skipped |
| `rule_wf5_arg_and_env_defaults` | Unit | `ARG PORT=8000`, `ARG NAME` and `ENV MODE=prod` give `PORT: Some("8000")`, `NAME: None`, `MODE: "prod"` |
| `rule_wf6_broken_dockerfile_is_an_error` | Unit | `DockerfileError::Syntax` naming the line |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| Which Dockerfiles "cannot be read": an instruction before the first `FROM`, an unterminated JSON array, an unknown instruction? | WF6 |
| Are instruction keywords read in any case (`cmd` as `CMD`), as Docker does? | WF1 |
| Is the older `ENV <name> <value>` form read, and are several pairs on one `ENV` or `ARG` line read? | WF5 |
| Where does an `ARG` before the first `FROM` go: into every stage, or nowhere? | WF5 |
| The `Display` text of `DockerfileError::Syntax` | `rule_wf6_broken_dockerfile_is_an_error` beyond its variant |
