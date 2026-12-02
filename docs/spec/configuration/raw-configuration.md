# Feature: Raw configuration

Status: draft
Module: [`configuration`](./README.md)
Capabilities: `C2`
Depends on: [config-errors](./config-errors.md)

## Objective

This feature reads the text of `.workbench/config.yml` into a raw model that mirrors the file, one struct per YAML mapping. It refuses any field the format does not have, so a misspelled field is never silently ignored, and it refuses a key given twice. The raw model holds text and plain values; [validated-model](./validated-model.md) turns it into domain types. When it is done, `parse` reads the smallest configuration, the Acme Shop configuration and `templates/config.yml`, and refuses an unknown field with an error that names it.

## Interface

```rust
// raw.rs
/// The configuration file as written. One field per top-level key of the format.
#[derive(Debug, Clone, PartialEq, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RawConfig {
    pub version: u32,                                   // required
    #[serde(default)]
    pub projects: Vec<RawProject>,                      // CF3 needs at least one; a missing key reads as empty
    #[serde(default)]
    pub compose: Vec<RawSharedStack>,
    pub storage: Option<RawStorage>,
    pub analysis: Option<RawAnalysis>,
    pub lsp: Option<BTreeMap<String, RawLsp>>,          // reserved
    pub semantic: Option<RawSemantic>,                  // reserved
}

pub fn parse(text: &str) -> Result<RawConfig, SyntaxError>;

/// The file is not valid YAML, or does not have the shape of the format.
#[derive(Debug, thiserror::Error)]
pub struct SyntaxError {
    pub message: String,      // the first line of serde-saphyr's error Display, without the echoed source snippet
    pub line: Option<u32>,    // 1-based, from `serde_saphyr::Error::location()`, `Location::line()`
    pub column: Option<u32>,  // 1-based, `Location::column()`
}
```

The section structs are specified by the feature that owns each section:

| Struct | YAML | Feature |
|---|---|---|
| `RawProject` | `projects[]` | [project-list](./project-list.md) |
| `RawBinary` | `projects[].binaries[]` | [binaries-and-frameworks](./binaries-and-frameworks.md) |
| `RawDependencies`, `RawLocalDependency` | `projects[].dependencies` | [local-dependencies](./local-dependencies.md) |
| `RawLink` | `projects[].links[]` | [runtime-links](./runtime-links.md) |
| `RawSharedStack`, `RawProjectStack`, `RawServiceMapping`, `RawProjectServiceMapping` | `compose[]`, `projects[].compose` | [stacks](./stacks.md) |
| `RawStorage`, `RawAnalysis` | `storage`, `analysis` | [storage-and-analysis](./storage-and-analysis.md) |
| `RawLsp`, `RawSemantic`, `RawLlm`, `RawEnvironment` | `lsp`, `projects[].lsp`, `semantic`, `projects[].environment` | [reserved-sections](./reserved-sections.md) |

Every raw struct derives `Debug`, `Clone`, `PartialEq` and `serde::Deserialize`, and carries `#[serde(deny_unknown_fields)]`, except the value of `settings` under `lsp`, which is a `YamlMapping`: `pub type YamlMapping = serde_json::Map<String, serde_json::Value>;`, defined in `raw.rs`. It holds any mapping, nested as written, and unknown keys inside it are kept.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CF1 | No unknown fields, except in a `settings` block under `lsp`, which is passed through as written | Build |
| CF21 | A key given twice in one mapping is an error | Build |

Both give a `SyntaxError` from `parse`, not a `ConfigProblem`.

## Behaviour

**The YAML crate is `serde-saphyr` (`2.2`).** `parse` calls it with `deny_unknown_fields` honoured by the raw structs and with its duplicate-key policy left at the default, `DuplicateKeyPolicy::Error`. How its behaviour meets the rules:

- CF21: a duplicate key is an error by default, so `parse` needs no check of its own. The error becomes a `SyntaxError`.
- `SyntaxError.message`: the first line of serde-saphyr's error `Display`, which is the line that names the problem. The lines after it echo the source and are dropped. The first line starts with `error: line <n> column <m>: ` when serde-saphyr knows the place.
- `SyntaxError.line` and `SyntaxError.column`: `parse` reads them from `serde_saphyr::Error::location()` (`Location::line()` and `Location::column()`, 1-based). An error with no location gives `None` for both.
- CF1: serde's `deny_unknown_fields` produces `unknown field` and the field's name, and serde-saphyr carries that text in its error.

Probe facts, serde-saphyr 2.2: a duplicate key gives `error: line 3 column 1: duplicate mapping key: projects, ...`, and an unknown field gives `error: line 2 column 1: unknown field \`bogus\`, expected one of version, projects`. An empty text gives only `unexpected end of input`, which names no key, so [`load`](./loading.md) catches an empty file before it calls `parse`. `parse` of an empty text returns that serde-saphyr message, with no line and no column.

`serde_yaml`, `serde_yaml_ng` and `serde_yml` are not used (`serde_yml` has RUSTSEC-2025-0068).

**Tests of error text check that the text contains the stated words**, never the library's whole message, so a library upgrade does not break them.

**Values are read as text.** A field whose value must come from a list (`language`, `dependency_manager`, `framework`, `scope`, `via`, `role`, `provider`) or be a path (`RelPath`) is a `String` in the raw model, so a wrong value never gives a `SyntaxError`. `validate` checks it ([CF25](./validated-model.md#rules)).

**The smallest configuration parses.**

```yaml
version: 1
projects:
  - id: billing-api
    path: ../billing-api
    language: python
    dependency_manager: uv
```

gives one `RawProject`, `billing-api`, and every optional section absent.

**Acme Shop parses.** The configuration of [example-workspace.md](../../example-workspace.md#the-configuration) gives four projects, `shared-api`, `billing-api`, `ledger-api` and `web-app`, and one shared stack.

**The complete sample parses.** `templates/config.yml` parses, with its `lsp`, `semantic` and `environment` sections.

**An unknown field.** `projcts:` at the top level gives a `SyntaxError` whose message contains `unknown field` and `projcts` (CF1). The same holds at any depth, such as `entrypoint:` on a binary.

**`lsp.settings` is free.** Under a project's `lsp`, `settings: {python.analysis.typeCheckingMode: standard}` is kept as written (CF1).

**A key twice.** Two `projects:` keys in one file give a `SyntaxError` (CF21). So do two `id:` keys in one project.

**An empty file.** An empty file, a file of whitespace only, or a file holding only comments is not passed to `parse`: `load` refuses it first, with a `ConfigError` whose text contains `version` ([loading](./loading.md)).

**No projects.** A file with `version: 1` and no `projects` key parses, with `projects` empty. [CF3](./project-list.md#rules) then reports it. This is how the starter configuration of [init-files](./init-files.md) reads.

**The first syntax error stops the read.** `parse` returns one `SyntaxError`, for the first problem serde-saphyr meets. Problems of the rules checked by `validate` are all reported ([CF24](./validated-model.md#rules)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Not valid YAML | `SyntaxError`, with the first line of serde-saphyr's message and the line and column of its `location()`. Its text is that `message` as it is | `1` |
| An unknown field (CF1) | `SyntaxError` whose message contains `unknown field` and the field's name | `1` |
| A key given twice (CF21) | `SyntaxError` | `1` |
| An empty file, whitespace only, or only comments | Not reached: `load` gives `ConfigError::Syntax` whose text contains `version` ([loading](./loading.md)) | `1` |
| A value of the wrong YAML type, such as `version: one` or `projects: billing` | `SyntaxError` | `1` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `smallest_configuration_parses` | Unit | The four-field example gives one project, `billing-api` |
| `complete_template_parses` | Unit | `templates/config.yml`, read with `include_str!`, parses |
| `acme_configuration_parses` | Unit | The Acme Shop configuration gives four projects |
| `rule_cf1_unknown_field_is_an_error` | Unit | `version: 1\nbogus: 1\n` gives a `SyntaxError` whose `message` starts with `error: line 2 column 1: unknown field `bogus`` and has no newline, with `line == Some(2)` and `column == Some(1)` (CF1) |
| `rule_cf1_unknown_field_in_a_binary_is_an_error` | Unit | `entrypoint:` on a binary gives a `SyntaxError` whose `message` contains `unknown field `entrypoint`` (CF1) |
| `unknown_field_under_lsp_settings_is_allowed` | Unit | `python.analysis.typeCheckingMode: standard` under `projects[0].lsp.settings` parses and is kept (CF1) |
| `rule_cf21_duplicate_key_is_an_error` | Unit | `version: 1\nprojects: []\nprojects: []\n` gives a `SyntaxError` whose `message` starts with `error: line 3 column 1: duplicate mapping key: projects` and has no newline, with `line == Some(3)` and `column == Some(1)` (CF21) |
| `syntax_error_carries_line_and_column` | Unit | `version: 1\nprojects: [\n` gives a `SyntaxError` with `line` and `column` set to the 1-based `location()` of serde-saphyr's error, and a `message` with no newline |
| `missing_projects_reads_as_empty` | Unit | `version: 1` alone parses, with `projects` empty |
| `syntax_error_text_is_its_message` | Unit | For `version: 1\nbogus: 1\n`, `SyntaxError.to_string()` equals its `message`, which starts `error: line 2 column 1: unknown field `bogus``, and the text holds no file path |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| CF1 is reported by serde-saphyr through `deny_unknown_fields`, which stops at the first unknown field, while every rule `validate` checks is reported all at once. Should every unknown field be reported in one run? | raw-configuration |
| Does a `SyntaxError` always carry a line and a column? An empty file has none, so both are `Option` here | raw-configuration |
