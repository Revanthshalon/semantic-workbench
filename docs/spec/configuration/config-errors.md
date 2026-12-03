# Feature: Configuration errors

Status: draft
Module: [`configuration`](./README.md)
Capabilities: `C2`, `C10`
Depends on: none

## Objective

This feature defines the errors of the configuration module: the one error a caller of `load` handles, the problem record that names a broken rule and the field it is about, and the list of rule ids a problem can carry. A user who breaks several rules sees every one of them, each with its rule and its field, so one edit can fix them all. When it is done, `ConfigError`, `ConfigProblem` and `ConfigRule` exist, each `ConfigRule` prints as its id, and a field path has one form everywhere.

## Interface

```rust
// error.rs
/// Every error of reading a workspace's configuration.
#[derive(Debug, thiserror::Error)]
pub enum ConfigError {
    /// The file is not valid YAML, or does not have the shape of the format. See raw-configuration.
    #[error(transparent)]
    Syntax(#[from] SyntaxError),
    /// `.workbench/config.yml` does not exist. See loading.
    #[error("no configuration at \"{path}\": run \"workbench init\"")]
    Missing { path: PathBuf },
    /// `.workbench/config.yml` exists and cannot be read: no permission, or not UTF-8. See loading.
    #[error("cannot read \"{path}\": {reason}")]
    Unreadable { path: PathBuf, reason: String },
    /// The file was read, and broke one rule or more. Holds every problem found.
    /// Its text is each problem's text, one per line, in order.
    Invalid(Vec<ConfigProblem>),
}

/// One broken rule, at one field of the file. Its text is `<field>: <message> (<rule id>)`.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ConfigProblem {
    pub rule: ConfigRule,
    pub field: String,     // such as "projects[1].links[0].stack"
    pub message: String,
}

/// The id of every rule that `validate` or `workspace-indexing` reports as a problem.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord)]
pub enum ConfigRule {
    Cf2, Cf3, Cf4, Cf5, Cf6, Cf7, Cf8, Cf9, Cf10, Cf11, Cf12, Cf13,
    Cf14, Cf15, Cf16, Cf17, Cf18, Cf19,
    Cf20, Cf25, Cf26,
}
impl ConfigRule {
    pub fn as_str(&self) -> &'static str;   // "CF2" ... "CF26"
}
impl fmt::Display for ConfigRule { /* as_str */ }
```

`ConfigRule` holds the rules that give a `ConfigProblem`. `Cf25` is the rule of [validated-model](./validated-model.md#rules). `Cf26` is the rule of [workspace-indexing](../workspace-indexing/service-matching.md#rules) (WV7), defined in the module [README](./README.md#rule-ids). The other rule ids of the module are not values: `CF1` and `CF21` give a `SyntaxError` ([raw-configuration](./raw-configuration.md)), `CF22` gives a notice ([reserved-sections](./reserved-sections.md)), `CF23` is kept by review, `CF24` is how `validate` reports ([validated-model](./validated-model.md)), and `WL` and `IN` rules give `LocateError` and `InitError`.

`SyntaxError` is defined in [raw-configuration](./raw-configuration.md). `LocateError` ([workspace-location](./workspace-location.md)) and `InitError` ([init-files](./init-files.md)) are not wrapped: nothing in this module returns them inside a `ConfigError`, and the command line's [wiring](../command-line/wiring.md) maps each of them to its exit code itself.

### Messages

Each message is an exact template, written with `<name>` for a placeholder. A test asserts the whole string. The style is lower case first word, no final period, names of things in double quotes, and a hint after a colon where it helps. `<path>` is a path as it is shown, and `<reason>` is the operating system's own text.

| Error | Text |
|---|---|
| `ConfigError::Missing { path }` | `no configuration at "<path>": run "workbench init"` |
| `ConfigError::Unreadable { path, reason }` | `cannot read "<path>": <reason>` |
| `ConfigError::Syntax` | The text of the wrapped `SyntaxError`, which is its `message` as it is ([raw-configuration](./raw-configuration.md#errors)) |
| `ConfigError::Invalid` | The text of every `ConfigProblem`, one per line, in the order of the list |
| `ConfigProblem { rule, field, message }` | `<field>: <message> (<rule id>)`, such as `projects[0].links[0].project: no project named "ledger" (CF6)` |

The message of each problem is owned by the feature that owns its rule, in a table in that feature's Errors section: [CF2](./validated-model.md#errors) and [CF25](./validated-model.md#errors), [CF3, CF4 and CF20](./project-list.md#errors), [CF5](./binaries-and-frameworks.md#errors), [CF6, CF7 and CF8](./cross-references.md#errors), [CF9 and CF10](./runtime-links.md#errors), [CF11 and CF12](./stacks.md#errors), [CF13](./storage-and-analysis.md#errors). `CF14` to `CF19` and `CF26` are those of [workspace-indexing](../workspace-indexing/README.md). The command line prints a problem as its text, and `check` and `index` print every problem ([manage-output](../command-line/manage-output.md)).

### Field paths

A problem's `field` is the path of the field in the file: the keys from the top, joined by `.`, with the index of a list item in brackets, counted from `0`. Examples: `version`, `projects[0].id`, `projects[1].links[0].stack`, `compose[0].files[1]`, `storage.backend`, `analysis.flow_rounds`.

## Rules

None.

## Behaviour

- **A problem names its rule.** `ConfigRule::Cf6.to_string()` is `CF6`. A problem in billing's link to an unknown project, in a file whose first project is billing, has `rule: Cf6` and `field: "projects[0].links[0].project"`.
- **Every problem is kept.** `ConfigError::Invalid` holds every problem `validate` found, in the order it found them ([CF24](./validated-model.md#rules)).
- **A wrapped error keeps its text.** `ConfigError::Syntax` prints the text of the `SyntaxError` it wraps.
- **A problem prints its field, message and rule.** The problem above prints as `projects[0].links[0].project: no project named "ledger" (CF6)`.

## Errors

| Condition | Error or code | Text | Exit code |
|---|---|---|---|
| The file is not valid YAML, or not of the format's shape | `ConfigError::Syntax(SyntaxError)` | The `SyntaxError` message | `1` |
| `.workbench/config.yml` does not exist | `ConfigError::Missing { path }` | `no configuration at "<path>": run "workbench init"` | `1` |
| `.workbench/config.yml` exists and cannot be read | `ConfigError::Unreadable { path, reason }` | `cannot read "<path>": <reason>` | `1` |
| One rule or more is broken | `ConfigError::Invalid(Vec<ConfigProblem>)`, every problem listed on standard error | One line per problem, `<field>: <message> (<rule id>)` | `1` |

The exit codes are those of [exit-codes](../ground-rules/exit-codes.md); the command line maps each error to its code.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `config_rule_prints_its_id` | Unit | `ConfigRule::Cf2` prints `CF2`, `ConfigRule::Cf13` prints `CF13`, `ConfigRule::Cf20` prints `CF20`, `ConfigRule::Cf26` prints `CF26` |
| `every_config_rule_has_a_distinct_id` | Unit | The 21 values of `ConfigRule` give 21 distinct `as_str` values |
| `invalid_keeps_every_problem` | Unit | `ConfigError::Invalid` built from three problems holds the three, in order |
| `config_error_missing_text` | Unit | `ConfigError::Missing { path: "/w/.workbench/config.yml" }.to_string()` is `no configuration at "/w/.workbench/config.yml": run "workbench init"` |
| `config_error_unreadable_text` | Unit | `ConfigError::Unreadable { path: "/w/.workbench/config.yml", reason: "permission denied" }.to_string()` is `cannot read "/w/.workbench/config.yml": permission denied` |
| `config_problem_text_has_field_message_and_rule` | Unit | A problem with rule `Cf6`, field `projects[0].links[0].project` and message `no project named "ledger"` prints as `projects[0].links[0].project: no project named "ledger" (CF6)` |
| `config_error_invalid_text_is_one_line_per_problem` | Unit | `ConfigError::Invalid` built from the problems `version: must be 1, not 2 (CF2)` and `projects: no project is listed: add at least one (CF3)` prints those two lines, in that order, joined by `\n` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Where a problem's line is written, and its order among other output | `command-line` | [manage-output](../command-line/manage-output.md) renders them |

## Open questions

| Question | Blocks |
|---|---|
| The field path of an entry in a map, such as a service under `compose[0].services`: `compose[0].services.billing` is proposed | config-errors |
