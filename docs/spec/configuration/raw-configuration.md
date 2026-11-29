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
    pub message: String,      // the YAML crate's text, which names the offending key or value
    pub line: Option<u32>,    // where the YAML crate reports one
    pub column: Option<u32>,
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

Every raw struct derives `Debug`, `Clone`, `PartialEq` and `serde::Deserialize`, and carries `#[serde(deny_unknown_fields)]`, except the value of `settings` under `lsp`, which is any YAML mapping.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CF1 | No unknown fields, except in a `settings` block under `lsp`, which is passed through as written | Build |
| CF21 | A key given twice in one mapping is an error | Build |

Both give a `SyntaxError` from `parse`, not a `ConfigProblem`.

## Behaviour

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

**An unknown field.** `projcts:` at the top level gives a `SyntaxError` whose text contains `unknown field` and `projcts` (CF1). The same holds at any depth, such as `entrypoint:` on a binary.

**`lsp.settings` is free.** Under a project's `lsp`, `settings: {python.analysis.typeCheckingMode: standard}` is kept as written (CF1).

**A key twice.** Two `projects:` keys in one file give a `SyntaxError` (CF21). So do two `id:` keys in one project.

**An empty file.** An empty file, or a file holding only comments, gives a `SyntaxError` whose text contains `version`, not a crash.

**No projects.** A file with `version: 1` and no `projects` key parses, with `projects` empty. [CF3](./project-list.md#rules) then reports it. This is how the starter configuration of [init-files](./init-files.md) reads.

**The first syntax error stops the read.** `parse` returns one `SyntaxError`, for the first problem the YAML crate meets. Problems of the rules checked by `validate` are all reported ([CF24](./validated-model.md#rules)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Not valid YAML | `SyntaxError`, with the line and column the YAML crate reports | `1` |
| An unknown field (CF1) | `SyntaxError` whose text contains `unknown field` and the field's name | `1` |
| A key given twice (CF21) | `SyntaxError` | `1` |
| An empty file, or only comments | `SyntaxError` whose text contains `version` | `1` |
| A value of the wrong YAML type, such as `version: one` or `projects: billing` | `SyntaxError` | `1` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `smallest_configuration_parses` | Unit | The four-field example gives one project, `billing-api` |
| `complete_template_parses` | Unit | `templates/config.yml`, read with `include_str!`, parses |
| `acme_configuration_parses` | Unit | The Acme Shop configuration gives four projects |
| `rule_cf1_unknown_field_is_an_error` | Unit | `projcts:` at the top gives a `SyntaxError` whose text contains `unknown field` and `projcts` (CF1) |
| `rule_cf1_unknown_field_in_a_binary_is_an_error` | Unit | `entrypoint:` on a binary gives a `SyntaxError` whose text contains `entrypoint` (CF1) |
| `unknown_field_under_lsp_settings_is_allowed` | Unit | `python.analysis.typeCheckingMode: standard` under `projects[0].lsp.settings` parses and is kept (CF1) |
| `rule_cf21_duplicate_key_is_an_error` | Unit | Two `projects:` keys give a `SyntaxError` (CF21) |
| `empty_file_says_version_is_missing` | Unit | Parsing `""` gives a `SyntaxError` whose text contains `version` |
| `comments_only_file_says_version_is_missing` | Unit | Parsing `# nothing yet\n` gives a `SyntaxError` whose text contains `version` |
| `missing_projects_reads_as_empty` | Unit | `version: 1` alone parses, with `projects` empty |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| CF1 is reported by the YAML crate through `deny_unknown_fields`, which stops at the first unknown field, while every rule `validate` checks is reported all at once. Should every unknown field be reported in one run? | raw-configuration |
| Does a `SyntaxError` always carry a line and a column? An empty file has none, so both are `Option` here | raw-configuration |
| The `Display` text of `SyntaxError`, beyond the YAML crate's message: whether it adds the path of the file and the line and column | raw-configuration, manage-output |
