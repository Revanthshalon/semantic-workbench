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
    Missing { path: PathBuf },
    /// `.workbench/config.yml` exists and cannot be read: no permission, or not UTF-8. See loading.
    Unreadable { path: PathBuf, reason: String },
    /// The file was read, and broke one rule or more. Holds every problem found.
    Invalid(Vec<ConfigProblem>),
}

/// One broken rule, at one field of the file.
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

### Field paths

A problem's `field` is the path of the field in the file: the keys from the top, joined by `.`, with the index of a list item in brackets, counted from `0`. Examples: `version`, `projects[0].id`, `projects[1].links[0].stack`, `compose[0].files[1]`, `storage.backend`, `analysis.flow_rounds`.

## Rules

None.

## Behaviour

- **A problem names its rule.** `ConfigRule::Cf6.to_string()` is `CF6`. A problem in billing's link to an unknown project, in a file whose first project is billing, has `rule: Cf6` and `field: "projects[0].links[0].project"`.
- **Every problem is kept.** `ConfigError::Invalid` holds every problem `validate` found, in the order it found them ([CF24](./validated-model.md#rules)).
- **A wrapped error keeps its text.** `ConfigError::Syntax` prints the text of the `SyntaxError` it wraps.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The file is not valid YAML, or not of the format's shape | `ConfigError::Syntax(SyntaxError)` | `1` |
| `.workbench/config.yml` does not exist | `ConfigError::Missing { path }`, naming the path | `1` |
| `.workbench/config.yml` exists and cannot be read | `ConfigError::Unreadable { path, reason }`, naming the path and the reason | `1` |
| One rule or more is broken | `ConfigError::Invalid(Vec<ConfigProblem>)`, every problem listed on standard error | `1` |

The exit codes are those of [exit-codes](../ground-rules/exit-codes.md); the command line maps each error to its code.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `config_rule_prints_its_id` | Unit | `ConfigRule::Cf2` prints `CF2`, `ConfigRule::Cf13` prints `CF13`, `ConfigRule::Cf20` prints `CF20`, `ConfigRule::Cf26` prints `CF26` |
| `every_config_rule_has_a_distinct_id` | Unit | The 21 values of `ConfigRule` give 21 distinct `as_str` values |
| `invalid_keeps_every_problem` | Unit | `ConfigError::Invalid` built from three problems holds the three, in order |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The text a command prints for each error and each problem | `command-line` | [manage-output](../command-line/manage-output.md) renders them |

## Open questions

| Question | Blocks |
|---|---|
| The `Display` text of `ConfigError::Missing`, of `ConfigError::Invalid`, and of one `ConfigProblem` (for example `CF6 projects[0].links[0].project: ...`). The sources say only that `Missing` names the path and that a problem names its rule and its field | config-errors, manage-output |
| The field path of an entry in a map, such as a service under `compose[0].services`: `compose[0].services.billing` is proposed | config-errors |
