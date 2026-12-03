# Feature: Loading

Status: draft
Module: [`configuration`](./README.md)
Capabilities: `C2`
Depends on: [workspace-location](./workspace-location.md), [validated-model](./validated-model.md)

## Objective

`workbench check` and the start of `workbench index` need the configuration of the workspace they found, in one call. This feature reads `.workbench/config.yml` under the workspace root, parses it and validates it, and returns either a `Config` or the one error that says what went wrong. When it is done, `load` returns the Acme Shop `Config` from a workspace folder, and a missing file, a syntax error or a broken rule each come back as their own `ConfigError`.

## Interface

```rust
// mod.rs
/// Reads, parses and validates `<root>/.workbench/config.yml`.
pub fn load(root: &WorkspaceRoot) -> Result<Config, ConfigError>;
```

`WorkspaceRoot` is from [workspace-location](./workspace-location.md), `Config` from [validated-model](./validated-model.md), `ConfigError` from [config-errors](./config-errors.md). `load` reads the file at `root.config_file()`, calls `parse` ([raw-configuration](./raw-configuration.md)), then `validate`.

## Rules

None.

## Behaviour

**Acme Shop.** With the Acme configuration at `~/acme/workspace/.workbench/config.yml`, `load` returns a `Config` with four projects.

**No file.** A workspace root whose `.workbench/` holds no `config.yml`, such as a folder where `init` was stopped early, gives `ConfigError::Missing` naming `<root>/.workbench/config.yml`.

**An unreadable file.** A `config.yml` that exists but cannot be read, for lack of permission or because it is not UTF-8, gives `ConfigError::Unreadable` naming the path and the reason.

**A syntax error.** A file with `projcts:` gives `ConfigError::Syntax` ([CF1](./raw-configuration.md#rules)).

**An empty file.** A `config.yml` that is empty, holds only whitespace, or holds only blank and `#` comment lines is refused before `parse` is called, because serde-saphyr says only `unexpected end of input` for it. `load` gives `ConfigError::Syntax(SyntaxError { message, line: None, column: None })` with `message` `config.yml is empty: `version` is required`.

**Broken rules.** A file breaking two rules gives `ConfigError::Invalid` with both problems ([CF24](./validated-model.md#rules)).

**Who calls it.** `check` calls `load` and reports the result ([manage-output](../command-line/manage-output.md)). `index` calls it first and stops before writing anything when it fails ([index-workspace-layer](../workspace-indexing/index-workspace-layer.md)). Either way the command exits `1` on an error ([exit-codes](../ground-rules/exit-codes.md)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| `.workbench/config.yml` does not exist | `ConfigError::Missing { path }`, `no configuration at "<path>": run "workbench init"` | `1` |
| `.workbench/config.yml` exists and cannot be read (permissions, not UTF-8) | `ConfigError::Unreadable { path, reason }`, `cannot read "<path>": <reason>` | `1` |
| The file is empty, whitespace only or only comments | `ConfigError::Syntax(SyntaxError)` whose message is `the file has no content: "version" is required`, with `line` and `column` `None` | `1` |
| The file is not valid YAML or not of the format's shape | `ConfigError::Syntax(SyntaxError)` | `1` |
| One rule or more is broken | `ConfigError::Invalid(Vec<ConfigProblem>)` | `1` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `load_reads_the_file_under_dot_workbench` | Unit | A temporary folder holding the Acme configuration at `.workbench/config.yml` loads four projects |
| `missing_file_is_an_error` | Unit | A temporary folder with an empty `.workbench/` gives `ConfigError::Missing` whose `path` is `<root>/.workbench/config.yml`, and whose text is `no configuration at "<root>/.workbench/config.yml": run "workbench init"` |
| `unreadable_file_is_an_error` | Unit | A `config.yml` holding bytes that are not UTF-8 gives `ConfigError::Unreadable` whose `path` is `<root>/.workbench/config.yml`, and whose text starts `cannot read "<root>/.workbench/config.yml": ` |
| `syntax_error_comes_back_as_syntax` | Unit | A file holding `projcts:` gives `ConfigError::Syntax` |
| `empty_file_says_version_is_missing` | Unit | A `config.yml` holding `""` gives `ConfigError::Syntax` whose `to_string()` is `the file has no content: "version" is required`, with `line` and `column` `None` |
| `whitespace_only_file_says_version_is_missing` | Unit | A `config.yml` holding `"  \n\n"` gives `ConfigError::Syntax` whose `to_string()` is `the file has no content: "version" is required` |
| `comments_only_file_says_version_is_missing` | Unit | A `config.yml` holding `# nothing yet\n` gives `ConfigError::Syntax` whose `to_string()` is `the file has no content: "version" is required` |
| `broken_rules_come_back_as_invalid` | Unit | A file with `version: 2` and no project gives `ConfigError::Invalid` with two problems, `Cf2` and `Cf3` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Printing the problems for `check`, and the exit code | `command-line` | [manage-output](../command-line/manage-output.md), [wiring](../command-line/wiring.md) |
| Checking `CF14` to `CF19` at the start of `index` | `workspace-indexing` | They need the files on disk |

## Open questions

None.
