# Feature: Service command line

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `W16`, `W15` (command words)
Depends on: [compose-files](./compose-files.md), [dockerfiles](./dockerfiles.md), [pyproject-manifest](./pyproject-manifest.md)

## Objective

A service built from a project runs one command line. This feature works it out before any code is parsed, from the compose file and the service's Dockerfile, by Docker's own rules: the build target's stage, `ENTRYPOINT` and `CMD` inherited across stages, compose overrides, and wrappers such as entrypoint scripts and `tini`. It splits shell-form text into words with POSIX quoting and expands nothing. It records whether compose or the Dockerfile named the program, and reads which program the line runs and its command words. Three features use the result: [service-matching](./service-matching.md) to find the binary a service runs, [binary-frameworks](./binary-frameworks.md) to find its framework, and [command-matching](../code-indexing/command-matching.md) to find the `Command` it invokes. When it is done, the four built services of Acme Shop have the command lines of the table under Behaviour, each with its source.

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

/// The command line, with one warning when there is none for a reason worth telling:
/// `DockerfileUnreadable` when the Dockerfile is missing or not UTF-8 (WE8), and
/// `ProgramUnknown` when `build.target` names no stage (WE2), the program, module, script path or
/// app word holds `$` (WE5) or a text has an unclosed quote (WE11).
pub fn resolve_command_line(stack: &ComposeName, service: &Name, compose: &ComposeService,
                            dockerfile: &DockerfileText) -> (Option<CommandLine>, Vec<LayerWarning>);

/// Splits shell-form text into words by WE11. `Err` when a quote is not closed.
pub fn split_words(text: &str) -> Result<Vec<String>, UnclosedQuote>;

/// A quote that is opened and not closed.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct UnclosedQuote;

/// The program a command line runs, and its command words.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Program {
    pub call: ProgramCall,
    pub command_words: Vec<String>,
    /// True for an `App` started with `--factory`: `module:attr` names a function that returns
    /// the app, not the app (WE14). False for every other program.
    pub factory: bool,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum ProgramCall {
    /// `python -m <module>`
    Module(String),
    /// `python <path>`, a path ending in `.py`
    File(String),
    /// A script of the project's manifest, with the `module:function` it points to.
    Script { name: String, target: String },
    /// `uvicorn <module>:<attr>`, `python -m uvicorn <module>:<attr>`, or
    /// `gunicorn ... -k uvicorn.workers.UvicornWorker <module>:<attr>`, which `python -m gunicorn`
    /// starts as well
    App { module: String, attr: String },
    /// `fastapi run <path>`
    AppFile(String),
}

/// `None` when the line runs none of the forms of WE9. `scripts` are the scripts of the manifest
/// of the service's project.
pub fn program(line: &CommandLine, scripts: &BTreeMap<String, String>) -> Option<Program>;
```

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WE1 | A service's Dockerfile is its `build.dockerfile`, relative to its build context, else `Dockerfile` in its build context. The build context is relative to the folder of the stack's first compose file. A service with no build context runs a stock image, and no Dockerfile is read for it | Indexer |
| WE2 | The stage is the one named by the service's `build.target`, else the last stage. A `build.target` that names no stage gives no command line and one `ProgramUnknown` warning whose subject is the service, with the reason `unknown build target "<target>"` (text under Errors). A compose `command` does not make a command line | Indexer |
| WE3 | A stage's `ENTRYPOINT` and its `CMD` are each its own, else inherited from its parent stage, and so on up. A stage whose parent is an outside image inherits nothing | Indexer |
| WE4 | The entrypoint is the compose `entrypoint`, else the stage's. The command is the compose `command`, else the stage's, except that a compose `entrypoint` clears the stage's `CMD`. A value is turned into words by its form: a compose `Words` and a Dockerfile `Exec` are used as they are, and a compose `Shell` and a Dockerfile `Shell` are split by [WE11](#rules), and one with an unclosed quote gives no command line. The command line is the entrypoint's words followed by the command's. With no words in all, there is no command line, so an `ENTRYPOINT []` with no `CMD` gives none | Indexer |
| WE5 | Nothing is expanded. `ARG` and `ENV` values and compose `build.args` are not put into the command line, and `$NAME` and `${NAME}` stay literal. A line whose program word, `-m` module, script path or server app word (WE13) holds `$`, after WE6, gives no command line: `resolve_command_line` returns `None` and one `ProgramUnknown` warning whose subject is the service, with the reason `"$" in "<word>"` naming that word (text under Errors). The service then runs no program for [service-matching](./service-matching.md). A `$` in any other word, an option, an option's value or an argument, is kept literally and does not stop the program from being found | Indexer |
| WE6 | Wrappers are passed over: a first word that is a shell script (ending in `.sh`, such as `./entrypoint.sh` or `docker-entrypoint.sh`), `tini`, `dumb-init`, or `gosu` with the user after it. A first word that is `sh` or `bash`, bare or with a path (`/bin/sh`, `/bin/bash`), followed by `-c` and a text, is replaced by the words of the text, split by WE11. This is done once: a `sh -c` in the new words is left as words | Indexer |
| WE7 | `source` is `Compose` when compose gave the part that names the program, the first word left after WE6, else `Dockerfile` | Indexer |
| WE8 | A Dockerfile that is missing, or whose bytes are not valid UTF-8, is `DockerfileText::Missing` and gives one `DockerfileUnreadable` warning whose subject is the service (text under Errors). `DockerfileUnreadable` is raised for nothing else: an unknown target, a variable and an unclosed quote are `ProgramUnknown`. `read_dockerfile` itself never fails ([WF6](./dockerfiles.md#rules)). The command line is then worked out from compose alone, as if the service had no Dockerfile | Indexer |
| WE9 | `program` recognises, in the words left after WE6, `python -m <module>` and `python <path>.py` with the interpreter of WE12, a first word that names a manifest script, `uvicorn <module>:<attr>` and `python -m uvicorn <module>:<attr>`, `gunicorn` and `python -m gunicorn` with the worker class `uvicorn.workers.UvicornWorker` and a `<module>:<attr>` (WE13), and `fastapi run <path>`. `python -m uvicorn ...` and `python -m gunicorn ...` are the server, an `App`, and never `Module("uvicorn")` or `Module("gunicorn")`: `python -m gunicorn` without the uvicorn worker gives no program, like `gunicorn` without it. Any other line gives no program | Indexer |
| WE10 | For `Module`, `File` and `Script`, the command words are the words after the program up to the first word that starts with `-` or holds `$`. `App` and `AppFile` have none | Indexer |
| WE11 | Shell-form text is split into words by POSIX quoting rules: whitespace separates words; single quotes keep their content literally; double quotes keep their content, and a backslash in them escapes only `"`, `\`, `$` and `` ` ``; outside quotes a backslash escapes the next character. The quotes and escapes are removed. Nothing is expanded: no variable, no `~`, no glob, no substitution. A text with an unclosed quote has no words: `split_words` returns `Err(UnclosedQuote)`, and `resolve_command_line`, whichever value or `sh -c` text was being split, returns no command line and one `ProgramUnknown` warning whose subject is the service, with the reason `unclosed quote` (text under Errors) | Indexer |
| WE12 | An interpreter is a first word whose last path segment is `python`, `python3` or `python3.<N>` (digits): `python3`, `python3.12`, `/usr/local/bin/python3`. Flags before `-m <module>` or the script are skipped: `-u`, `-O`, `-OO`, `-B`, `-E`, `-s`, `-S`, `-I`, `-q`, and `-X <opt>` and `-W <arg>` with the value after each. Any other flag before them gives no program | Indexer |
| WE13 | `uvicorn`, `python -m uvicorn`, `gunicorn` and `python -m gunicorn` are servers. Their options are skipped, and the first positional word, which holds one `:`, is the app `<module>:<attr>`. Options that take a value, which is the next word: for uvicorn `--host`, `--port`, `--uds`, `--fd`, `--workers`, `--log-level`, `--root-path`, `--app-dir`, `--env-file`, `--log-config`; for gunicorn `-b`, `--bind`, `-w`, `--workers`, `-k`, `--worker-class`, `-c`, `--config`, `--chdir`. Every other option starting with `-` is a flag with no value, such as `--reload` or `--proxy-headers`. An option written `--x=y` is one word. `gunicorn`, with or without `python -m`, is a server only when its worker class, from `-k`, `--worker-class` or `--worker-class=`, is `uvicorn.workers.UvicornWorker`. With no positional `<module>:<attr>`, there is no program | Indexer |
| WE14 | `--factory` on a uvicorn line sets `Program::factory`. The app is still held as `module.attr` ([WB3](./binary-frameworks.md#rules)), and the node it names is the factory function, so the binary's app is the local `App` variable inside that function ([RP4](../code-indexing/route-paths.md#rules), [FA4](../code-indexing/fastapi-routes.md#rules) (c)). Without `--factory`, `Program::factory` is false. `gunicorn` has no such flag | Indexer |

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

**Variables.** `CMD uvicorn app:app --port ${PORT}` with `build.args: {PORT: "9000"}` and `ARG PORT=8000` gives `App { module: "app", attr: "app" }` and no warning: `${PORT}` is an option's value, kept literally (WE5). `CMD uvicorn ${APP} --port 80` gives no command line and one `ProgramUnknown` whose reason names the word `${APP}` (WE5).

**Wrappers.** `ENTRYPOINT ["./entrypoint.sh"]` with `CMD ["uvicorn", "x:app"]` runs `uvicorn x:app`. `command: sh -c "python -m x run"` runs `python -m x run`, with source `Compose` (WE6, WE7). `/bin/sh -c 'python -m x run'` and `bash -c "python -m x run"` do the same.

**Words.** `command: python -m x --name "a b"` gives the words `python`, `-m`, `x`, `--name`, `a b` (WE11).

**Interpreters.** `python3.12 -u -X dev -m billing.worker` and `/usr/local/bin/python3 -W ignore billing/run.py` give `Module("billing.worker")` and `File("billing/run.py")` (WE12). `python -m uvicorn billing.api:app --port 80` gives `App { module: "billing.api", attr: "app" }`, not `Module("uvicorn")` (WE9).

**Servers.** `uvicorn --host 0.0.0.0 --port 8000 billing.api:app --reload` gives `App { module: "billing.api", attr: "app" }`: `0.0.0.0` and `8000` are values, and `--reload` is a flag (WE13). `gunicorn -w 4 -k uvicorn.workers.UvicornWorker -b :8000 billing.api:app` gives the same; `python -m gunicorn -w 4 -k uvicorn.workers.UvicornWorker -b :8000 billing.api:app` gives the same, never `Module("gunicorn")` (WE9); `gunicorn -w 4 billing.api:app` and `python -m gunicorn -w 4 billing.api:app` give none. `uvicorn --factory billing.main:create_app` gives `App { module: "billing.main", attr: "create_app" }` with `factory == true`, and the binary's app is the local `App` variable in `create_app` (WE14).

**Scripts.** With ledger's script `ledger-consumer = "ledger.consumer:main"`, the line `ledger-consumer replay --from 2026-11-01` gives `Script { name: "ledger-consumer", target: "ledger.consumer:main" }` and command words `["replay"]` (WE9, WE10).

**No command line.** Three things give none, each with one `ProgramUnknown` about the service: `build.target: nope` with no such stage, an app word with `$` such as `${APP}` in `uvicorn ${APP} --port 80`, and a text with an unclosed quote such as `command: python -m x --name "a b`. A compose `command` beside an unknown target does not rescue it (WE2).

**A missing Dockerfile.** A built service whose Dockerfile does not exist gives one `DockerfileUnreadable` with `Subject::Service`. If compose gives a `command`, that is its command line, with source `Compose`; otherwise it has none (WE8).

## Errors

None. Everything here is a warning, and a warning never stops the index. A warning prints as `warning: <message>`, plus ` (<subject location>)` ([manage-output](../command-line/manage-output.md)).

| Warning | Subject | Raised by | Message |
|---|---|---|---|
| `DockerfileUnreadable` | the service | WE8 | `Dockerfile "<path>" of service "<service>" is missing or not valid UTF-8`, with `<path>` from the workspace root |
| `ProgramUnknown` | the service | WE2, WE5, WE11 | `no program found for service "<service>": <reason>` |

`<reason>` is one of: `unknown build target "<target>"` (WE2), `"$" in "<word>"` (WE5), `unclosed quote` (WE11).

For example: `Dockerfile "../billing-api/Dockerfile" of service "api" is missing or not valid UTF-8`, `no program found for service "api": unknown build target "nope"`, `no program found for service "api": "$" in "${APP}"`, `no program found for service "consumer": unclosed quote`. Both warning codes are defined in [warnings-and-checkouts](../graph-model/warnings-and-checkouts.md).

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `acme_command_lines` | Unit | The four rows of the Acme table: words, source, program and command words |
| `rule_we1_dockerfile_is_found_in_the_context` | Unit | `build: {context: ., dockerfile: docker/api.Dockerfile}` in `../billing-api` gives `../billing-api/docker/api.Dockerfile`; no context gives `None` |
| `rule_we2_target_picks_the_stage_and_the_last_stage_is_the_default` | Unit | Both |
| `rule_we2_unknown_target_warns_and_gives_no_program` | Unit | `build.target: nope` in a Dockerfile with stages `base` and `api`, and a compose `command: python -m x`: no command line, and exactly one warning, `ProgramUnknown`, with the service `api` as subject and the message `no program found for service "api": unknown build target "nope"` |
| `rule_we3_cmd_is_inherited_from_the_parent_stage` | Unit | A stage with no `CMD` runs its parent's |
| `rule_we4_compose_command_replaces_cmd` | Unit | The compose command runs; source `Compose` |
| `rule_we4_compose_entrypoint_clears_cmd` | Unit | The image's `CMD` is not run |
| `rule_we4_forms_give_words` | Unit | A compose `Words(["python", "-m", "x"])` and `Shell("python -m x")`, and a Dockerfile `Exec` and `Shell` of the same, each give the words `python`, `-m`, `x` |
| `rule_we4_empty_entrypoint_and_no_cmd_gives_no_command_line` | Unit | A stage with `ENTRYPOINT []` and no `CMD`, below a parent with `ENTRYPOINT ["x"]`, has no command line |
| `rule_we5_variables_are_not_expanded` | Unit | `CMD uvicorn app:app --port ${PORT}` with `build.args: {PORT: "9000"}` and `ARG PORT=8000`: the words end in `${PORT}` literally, and the program is `App { module: "app", attr: "app" }` |
| `rule_we5_dollar_in_the_app_word_gives_no_command_line_and_warns` | Unit | `CMD uvicorn ${APP} --port 80`: no command line; one `ProgramUnknown` with the service as subject and the message `no program found for service "api": "$" in "${APP}"`; no `DockerfileUnreadable`. `python -m ${MOD}` and `${CMD} run` give the same, naming `${MOD}` and `${CMD}` |
| `rule_we5_dollar_in_an_option_value_keeps_the_program` | Unit | `uvicorn --host $HOST --port ${PORT} app:app` gives `App { module: "app", attr: "app" }`, and `python -X $OPT -m x` gives `Module("x")`; each with no warning, and the `$` words kept as written |
| `rule_we5_dollar_stops_command_words` | Unit | `python -m x run $ARG --flag` gives `Module("x")` with command words `["run"]`; `python -m x $ARG run` gives `Module("x")` with none; neither warns |
| `rule_we5_compose_command_is_not_expanded_either` | Unit | A compose `command: python -m $MOD` gives no command line and the message `no program found for service "api": "$" in "$MOD"` |
| `rule_we6_entrypoint_script_is_a_wrapper` | Unit | `ENTRYPOINT ["./entrypoint.sh"]` with `CMD ["uvicorn", "x:app"]` runs uvicorn |
| `rule_we6_sh_c_runs_its_string` | Unit | `sh -c "python -m x run"`, `bash -c "python -m x run"` and `/bin/sh -c 'python -m x run'` each give `python -m x run` |
| `rule_we6_sh_c_is_unwrapped_once` | Unit | `sh -c "sh -c 'python -m x'"` gives the words `sh`, `-c`, `python -m x`, and no program |
| `rule_we7_source_follows_the_program` | Unit | A compose `command: python -m x` with a Dockerfile `ENTRYPOINT ["./entrypoint.sh"]` gives `Compose`; a Dockerfile `CMD` alone gives `Dockerfile` |
| `rule_we8_missing_dockerfile_warns` | Unit | `DockerfileText::Missing` for service `api` and path `../billing-api/Dockerfile`: one `DockerfileUnreadable` with the service as subject and the message `Dockerfile "../billing-api/Dockerfile" of service "api" is missing or not valid UTF-8`; the command line comes from compose alone |
| `rule_we8_only_a_missing_file_is_dockerfile_unreadable` | Unit | An unknown target, a `$` word and an unclosed quote each give `ProgramUnknown` and never `DockerfileUnreadable` |
| `rule_we9_programs_are_recognised` | Unit | Each of the six forms gives its `ProgramCall`; `node server.js` gives none |
| `rule_we9_python_m_uvicorn_is_the_server_not_a_module` | Unit | `python -m uvicorn x:app` gives `App { module: "x", attr: "app" }`, never `Module("uvicorn")` |
| `rule_we9_python_m_gunicorn_is_the_server_not_a_module` | Unit | `python -m gunicorn -w 4 -k uvicorn.workers.UvicornWorker -b :8000 x:app` and `python3.12 -u -m gunicorn --worker-class=uvicorn.workers.UvicornWorker x:app` give `App { module: "x", attr: "app" }`; `python -m gunicorn -w 4 x:app` gives none, never `Module("gunicorn")` |
| `rule_we10_command_words_stop_at_the_first_option` | Unit | `python -m ledger.consumer replay --from x` gives `["replay"]` |
| `rule_we11_quotes_group_words` | Unit | `python -m x --name "a b" 'c d' e\ f` gives the words `python`, `-m`, `x`, `--name`, `a b`, `c d`, `e f` |
| `rule_we11_nothing_is_expanded` | Unit | `split_words("echo ~ *.py $(date)")` gives `echo`, `~`, `*.py`, `$(date)` as written; as a compose `command` `python -m $(date)`, the `$` of the module gives no command line and the message `no program found for service "api": "$" in "$(date)"` (WE5) |
| `rule_we11_unclosed_quote_gives_no_command_line_and_warns` | Unit | `split_words("python -m x --name \"a b")` is `Err(UnclosedQuote)`; as a compose `command` it gives no command line and one `ProgramUnknown` with the message `no program found for service "api": unclosed quote`; `sh -c "python -m 'x"` gives the same |
| `rule_we12_interpreter_names_and_paths` | Unit | `python`, `python3`, `python3.12` and `/usr/local/bin/python3`, each with `-m x`, give `Module("x")`; `pythonx -m x` and `python3.x -m x` give none |
| `rule_we12_interpreter_flags_are_skipped` | Unit | `python -u -O -OO -B -E -s -S -I -q -X dev -W ignore -m x run` gives `Module("x")` and command words `["run"]`; `python -c "print(1)"` gives none |
| `rule_we13_server_options_are_skipped` | Unit | `uvicorn --host 0.0.0.0 --port 8000 --workers 2 --log-level info --proxy-headers --reload x:app` gives `App { module: "x", attr: "app" }`; `uvicorn --port=8000 x:app` gives the same |
| `rule_we13_gunicorn_needs_the_uvicorn_worker` | Unit | `gunicorn -w 4 -k uvicorn.workers.UvicornWorker -b :8000 x:app` and `gunicorn --worker-class=uvicorn.workers.UvicornWorker x:app` give `App`; `gunicorn -w 4 x:app` and `gunicorn -k gthread x:app` give none |
| `rule_we13_server_without_an_app_gives_no_program` | Unit | `uvicorn --reload` and `uvicorn x` give none |
| `rule_we14_factory_flag_is_recorded` | Unit | `uvicorn --factory billing.main:create_app` gives `App { module: "billing.main", attr: "create_app" }` and `factory == true`; `uvicorn billing.main:app` gives `factory == false` |
| `rule_we14_factory_app_is_the_local_variable` | Unit | Through `build_workspace_layer` and the code stages: a service running `uvicorn --factory billing.main:create_app` gives its binary the app `billing.main.create_app`, and [RP4](../code-indexing/route-paths.md#rules) resolves it to the local `App` variable of `create_app` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Matching command words to `Command` nodes, `Invokes` edges and `CommandNotFound` | [command-matching](../code-indexing/command-matching.md) | Commands exist only after the code is parsed |
| A command line given by an outside base image | Later | Only the workspace's own files are read (ADR 0021) |

## Open questions

| Question | Blocks |
|---|---|
| Is `--` after `tini` or `dumb-init` passed over with it? | WE6 |
| Does `fastapi run` with no path, or with a module, give a program? | WE9 |
