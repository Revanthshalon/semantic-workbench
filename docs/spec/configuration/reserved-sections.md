# Feature: Reserved sections

Status: draft
Module: [`configuration`](./README.md)
Capabilities: `C2`
Depends on: [raw-configuration](./raw-configuration.md)

## Objective

Some sections are part of the format so that a configuration written today stays valid when language servers and LLM summaries arrive. Release 1 checks their shape and does not use them: `lsp` at the top level and on a project, `semantic.llm`, and `projects[].environment`. A reserved section that is read gives one notice, so a user who writes one learns it has no effect yet. When it is done, the shape of each reserved section is read and checked, `Config::notices` holds one notice per reserved section present, and no reserved value reaches `Config`.

## Interface

**The shape checked.**

| Field | Shape |
|---|---|
| `lsp.<language>` (top level) | Workspace-wide defaults, one entry per language. Each entry takes the same fields as a project's `lsp` |
| `projects[].lsp.enabled` | `true` or `false` |
| `projects[].lsp.server` | The language server's name, such as `basedpyright` |
| `projects[].lsp.command` | Optional. The command that starts the server, as a list |
| `projects[].lsp.settings` | Passed to the server as written. Unknown fields are allowed here ([CF1](./raw-configuration.md#rules)) |
| `projects[].lsp.servers` | Optional. One entry per file kind, such as `yaml` or `dockerfile`, each with the fields above. The fields directly under `lsp` are shorthand for the project's main language |
| `projects[].environment.venv` | The virtual environment folder, relative to the project |
| `projects[].environment.activate` | The command that runs a program inside the environment, such as `uv run` |
| `semantic.llm.provider` | `copilot-cli`, `ollama` or `claude` |
| `semantic.llm.model` | The model's name |
| `semantic.llm.api_key_env` | `claude` only. The name of the environment variable that holds the key |

The Memgraph fields of `storage` are reserved too, but refused rather than noticed: [storage-and-analysis](./storage-and-analysis.md).

```rust
// raw.rs
#[derive(Debug, Clone, PartialEq, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RawLsp {
    pub enabled: Option<bool>,
    pub server: Option<String>,
    pub command: Option<Vec<String>>,
    pub settings: Option<YamlMapping>,            // any mapping; `serde_json::Map<String, serde_json::Value>`, see raw-configuration
    pub servers: Option<BTreeMap<String, RawLsp>>,
}
#[derive(Debug, Clone, PartialEq, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RawEnvironment { pub venv: Option<String>, pub activate: Option<String> }
#[derive(Debug, Clone, PartialEq, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RawSemantic { pub llm: Option<RawLlm> }
#[derive(Debug, Clone, PartialEq, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RawLlm { pub provider: Option<String>, pub model: Option<String>, pub api_key_env: Option<String> }
```

`Config::notices: Vec<String>` ([validated-model](./validated-model.md)) holds the notices. The command line shows them as log lines, with `-v` ([manage-output](../command-line/manage-output.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CF22 | Each reserved section present in the file gives one notice, and is otherwise not used. The reserved sections are `lsp` (at the top level, or on any project), `semantic`, and `projects[].environment` (on any project) | Command |
| CF23 | Secrets are never written in the configuration. A field ending in `_env`, such as `api_key_env` or `password_env`, holds the name of an environment variable, never its value | Review |

## Behaviour

**The complete sample.** `templates/config.yml` has a top-level `lsp`, a `lsp` and an `environment` on `billing-api`, and `semantic`. That is three reserved sections, `lsp`, `semantic` and `environment`, so `notices` holds three notices (CF22).

**Acme Shop** writes no reserved section, so `notices` is empty.

**A wrong shape.** `lsp: {python: {enabled: maybe}}` gives a `SyntaxError`: `enabled` is a `bool`. An unknown field under `semantic.llm`, such as `temperature`, gives a `SyntaxError` ([CF1](./raw-configuration.md#rules)).

**`settings` is free.** `python.analysis.typeCheckingMode: standard` under `settings` is kept as written.

**Nothing is used.** No reserved value reaches `Project` or `Config`; `index` behaves the same with or without them.

## Errors

None. A reserved section of the wrong shape is a `SyntaxError` of [raw-configuration](./raw-configuration.md#errors).

**Notice texts.** A notice is not an error. Each is a string of `Config.notices`, one per reserved section, in the order `lsp`, `semantic`, `environment`:

| Section | Notice |
|---|---|
| `lsp`, at the top level or on any project | `reserved section "lsp" is read and not used` |
| `semantic` | `reserved section "semantic" is read and not used` |
| `projects[].environment`, on any project | `reserved section "environment" is read and not used` |

`check -v` prints each as `notice: <text>` ([manage-output](../command-line/manage-output.md)).

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_cf22_complete_template_gives_three_notices` | Unit | `templates/config.yml` validates with three notices (CF22) |
| `rule_cf22_one_lsp_notice_for_both_levels` | Unit | A file with a top-level `lsp` and a project `lsp`, and no other reserved section, gives one notice (CF22) |
| `no_reserved_section_no_notice` | Unit | The Acme configuration gives no notice |
| `reserved_section_of_the_wrong_shape_is_an_error` | Unit | `lsp: {python: {enabled: maybe}}` gives a `SyntaxError` |
| `lsp_servers_take_the_same_fields` | Unit | `servers: {yaml: {server: yaml-language-server}, dockerfile: {enabled: false}}` parses |
| `rule_cf22_notice_texts` | Unit | `templates/config.yml` gives `notices` equal to `["reserved section \"lsp\" is read and not used", "reserved section \"semantic\" is read and not used", "reserved section \"environment\" is read and not used"]`, in that order (CF22) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Language servers: resolving references during indexing and live lookups | Later | Reserved |
| LLM summaries and suggested links | Later | Reserved |
| Memgraph | Later | Refused in Release 1 by [CF13](./storage-and-analysis.md#rules) |

## Open questions

| Question | Blocks |
|---|---|
| Is `api_key_env` on a provider other than `claude` a problem, and under which rule? The source says "`claude` only" without a rule | reserved-sections |
| Are the keys of `lsp.<language>` limited to `python` and `typescript`? | reserved-sections |