# Feature: Dockerfiles

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `W16`
Depends on: none

## Objective

A built service usually takes its command line from its Dockerfile, not from compose: billing's `api` stage ends in `CMD ["uvicorn", "billing.api:app", "--host", "0.0.0.0"]`. This feature reads a Dockerfile into its stages, keeping only the five instructions that decide the command line. [service-command-line](./service-command-line.md) then applies Docker's rules to them. It follows Docker's own rules for keywords, `ENV` and `ARG` forms, the `escape` directive and a malformed array. When it is done, `read_dockerfile` gives billing's three stages and ledger's one stage with their `CMD`, and reads any text it is given without failing.

## Interface

```rust
// src/adapters/driven/parse/dockerfile.rs

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Dockerfile {
    pub stages: Vec<Stage>,                                  // in file order
    /// `ARG`s before the first `FROM`. They apply to `FROM` lines only (WF7).
    pub global_args: BTreeMap<String, Option<String>>,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Stage {
    /// The `AS` name, if any.
    pub name: Option<String>,
    /// The image or earlier stage after `FROM`, as written, without `--platform=...` (WF2).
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
    /// The exec form: `["uvicorn", "billing.api:app"]`. An empty array is `Exec(vec![])`.
    Exec(Vec<String>),
    /// The shell form: `uvicorn billing.api:app`, as written after the instruction.
    Shell(String),
}

/// Reads any text. It cannot fail (WF6).
pub fn read_dockerfile(text: &str) -> Dockerfile;
```

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WF1 | Only `FROM`, `ARG`, `ENV`, `ENTRYPOINT` and `CMD` are read. Every other instruction, such as `RUN`, `COPY`, `WORKDIR`, `EXPOSE` or `HEALTHCHECK`, is skipped, and so is any `ENV`, `ENTRYPOINT` or `CMD` before the first `FROM`. Keywords are case-insensitive: `from`, `Cmd` and `ENV` are read as `FROM`, `CMD` and `ENV`, and so is `as` in `FROM ... AS` | Indexer |
| WF2 | Each `FROM [--platform=<value>] <image> [AS <name>]` starts a stage. `from` holds the image or the name of an earlier stage, as written. A `--platform=...` flag is ignored. Any other `--flag` before the image is ignored too | Indexer |
| WF3 | `ENTRYPOINT` and `CMD` written as a valid JSON array of strings are `Exec`; written any other way they are `Shell`, as Docker does. An array that is not valid JSON, such as `["a", b]` or `["a",`, is therefore `Shell`, with the text as written. `ENTRYPOINT []` is `Exec(vec![])` and clears the entrypoint: it is the stage's own value, so it replaces one the stage would inherit. A later `ENTRYPOINT` or `CMD` in a stage replaces an earlier one | Indexer |
| WF4 | A line ending in the escape character continues on the next line, and the two are read as one instruction, the escape character and the line break removed. The escape character is `\`, or the one named by the parser directive `# escape=<c>` with `<c>` either `\` or `` ` ``. A directive is a comment line of the form `# escape=<c>` (spaces allowed around `=`, the name case-insensitive) among the comment lines at the top of the file, before any instruction or blank line. A line whose first non-blank character is `#` is a comment, including `# syntax=` and a directive | Indexer |
| WF5 | `ARG <name>` and `ARG <name>=<default>` add to the stage's `args`; `ENV <name>=<value>` adds to its `env`. Both accept several pairs on one line, separated by whitespace: `ENV a=b c=d` and `ARG x=1 y`. `ENV <name> <value>` is also read, where the value is the rest of the line: `ENV a b c` gives `a: "b c"`. A value is read as one shell word, so quotes group and are removed: `ENV a="b c" d=e` gives `a: "b c"`, `d: "e"`. Nothing is expanded | Indexer |
| WF6 | `read_dockerfile` never fails. A Dockerfile with a malformed array (WF3), an unknown instruction or an instruction before the first `FROM` is read, and what cannot be read is skipped. A Dockerfile that cannot be read is only one that is missing or whose bytes are not UTF-8: the use case gives no text for it, `DockerfileText::Missing` ([WE8](./service-command-line.md#rules)) | Indexer |
| WF7 | An `ARG` before the first `FROM` is held in `global_args` and in no stage. It applies to `FROM` lines only, as in Docker, and nothing is expanded in them. A stage declares an `ARG` again to have it | Indexer |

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

**Docker's forms.**

```dockerfile
# escape=`
ARG BASE=python:3.12
from --platform=linux/amd64 ${BASE} as app
env a b c
ENV x=1 y="two words"
ENTRYPOINT []
CMD ["python", -m, "x"]
```

gives `global_args == {"BASE": Some("python:3.12")}` and one stage `app` with `from: "${BASE}"`, `env == {"a": "b c", "x": "1", "y": "two words"}`, `entrypoint: Exec([])` and `cmd: Shell("[\"python\", -m, \"x\"]")`, the array being malformed (WF1, WF2, WF3, WF5, WF7).

**Shell form and continuation.**

```dockerfile
FROM python:3.12
ARG PORT=8000
CMD uvicorn app:app \
    --port ${PORT}
```

gives `args == {"PORT": Some("8000")}` and `cmd: Shell("uvicorn app:app --port ${PORT}")` (WF3, WF4, WF5). Nothing is expanded ([WE5](./service-command-line.md#rules)).

**Stages.** This feature only lists the stages. Which one a service uses, and a `build.target` that names none, are [WE2](./service-command-line.md#rules).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A Dockerfile that is missing or not UTF-8 | Not an error of this feature: the use case gives no text, and [WE8](./service-command-line.md#rules) warns | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `acme_billing_dockerfile` | Unit | Stages `base`, `api` and `worker`; `api`'s `CMD` is `Exec(["uvicorn", "billing.api:app", "--host", "0.0.0.0"])`, `worker`'s is `Exec(["python", "-m", "billing.worker"])` |
| `acme_ledger_dockerfile` | Unit | One stage with no name and `CMD` `Exec(["uvicorn", "ledger.api:app", "--host", "0.0.0.0"])` |
| `rule_wf1_other_instructions_are_skipped` | Unit | `RUN`, `COPY`, `EXPOSE` and `HEALTHCHECK` leave no trace in the stage; a `CMD` before the first `FROM` is skipped |
| `rule_wf1_keywords_are_case_insensitive` | Unit | `from python:3.12 as app`, `cmd ["a"]`, `Entrypoint ["b"]`, `env X=1` and `arg Y` give stage `app`, `cmd: Exec(["a"])`, `entrypoint: Exec(["b"])`, `env == {"X": "1"}` and `args == {"Y": None}` |
| `rule_wf2_from_names_an_earlier_stage` | Unit | `FROM base AS api` gives `name: Some("api")`, `from: "base"` |
| `rule_wf2_platform_flag_is_ignored` | Unit | `FROM --platform=linux/amd64 python:3.12 AS app` gives `from: "python:3.12"`, `name: Some("app")`; `FROM --platform=$BUILDPLATFORM base` gives `from: "base"` |
| `rule_wf3_both_forms_are_read` | Unit | `CMD ["a", "b"]` is `Exec`, `CMD a b` is `Shell("a b")`; a second `CMD` replaces the first |
| `rule_wf3_malformed_json_array_is_shell_form` | Unit | `CMD ["a", b]` is `Shell("[\"a\", b]")`, and `ENTRYPOINT ["a",` is `Shell("[\"a\",")`; neither is an error |
| `rule_wf3_empty_entrypoint_clears_the_entrypoint` | Unit | `ENTRYPOINT []` gives `entrypoint: Some(Exec([]))`, not `None`; a stage `FROM base` with no `ENTRYPOINT` gives `None` |
| `rule_wf4_continuations_and_comments` | Unit | A continued `CMD` is read as one instruction; `# syntax=docker/dockerfile:1` is skipped |
| `rule_wf4_escape_directive_changes_the_continuation_character` | Unit | With `# escape=` followed by a backtick on the first line, a `CMD a` line ending in a backtick continues onto `b` and gives `Shell("a b")`; a line ending in `\` does not continue |
| `rule_wf4_escape_directive_only_counts_at_the_top` | Unit | An `# escape=` line after the first instruction is a comment, and `\` still continues |
| `rule_wf5_arg_and_env_defaults` | Unit | `ARG PORT=8000`, `ARG NAME` and `ENV MODE=prod` give `PORT: Some("8000")`, `NAME: None`, `MODE: "prod"` |
| `rule_wf5_env_old_form_takes_the_rest_of_the_line` | Unit | `ENV a b c` gives `env == {"a": "b c"}` |
| `rule_wf5_several_pairs_on_one_line` | Unit | `ENV a=b c=d` gives `{"a": "b", "c": "d"}`; `ARG x=1 y` gives `{"x": Some("1"), "y": None}`; `ENV a="b c" d=e` gives `{"a": "b c", "d": "e"}` |
| `rule_wf6_any_text_is_read` | Unit | `read_dockerfile` returns a `Dockerfile` for each of: `CMD ["a", b]`, `FROM`, `RUN x` alone, `ENV` alone, `""`, and a text with an instruction before the first `FROM`; none panics, and a text with no `FROM` has no stage |
| `rule_wf7_arg_before_from_is_global_only` | Unit | `ARG V=1\nFROM x\nCMD $V` gives `global_args == {"V": Some("1")}` and a stage with `args == {}` |

## Out of scope (deferred)

None.

## Open questions

None.
