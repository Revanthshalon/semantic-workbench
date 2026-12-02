# Feature: Exit codes

Status: approved
Module: [`ground-rules`](./README.md)
Capabilities: `X3`
Depends on: none

## Objective

Every command ends with one of three exit codes, so a script or an AI tool can tell success from a failure and a failure from a wrong command line without reading the text. This feature sets the three codes and the errors that lead to `1` and `2`. When it is done, every command exits `0`, `1` or `2` as the table below says, and each failure names what the user should do.

## Interface

**Exit codes**, for every command:

| Code | Meaning |
|---|---|
| `0` | The command did what was asked. `index` with warnings, or with files that were skipped because they failed to parse, still exits `0` |
| `1` | The command could not do it: no workspace found, an invalid configuration, a store that cannot be read, an index already running, a mode that is not available yet |
| `2` | The command line itself was wrong: an unknown flag, a missing argument, no command, a mode name that is not a mode |

The types named under Errors and Success criteria, such as `Outcome`, `LocateError`, `ConfigError`, `StoreError` and `Cli`, belong to the `command-line`, `configuration` and `storage` modules. This feature fixes only the code, the message and the exit code.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| X3 | Exit code `0` for success, `1` for a failure such as a bad configuration or an unreadable store, `2` for a wrong command line | Command |

## Behaviour

**A wrong command line.** `workbench` with no command prints the help and exits `2`. `workbench index --no-such-flag` exits `2`. `workbench manual --mode nonsense` exits `2` (X3).

**A mode that is not available.** In Release 1, `workbench manual --mode operational-support` and `--mode testing-support` exit `1`, with `mode "<mode>" is not available yet: use "developer-support"` on standard error (X3).

**A failure.** A query on a workspace that was never indexed exits `1` and says to run `workbench index`. An invalid configuration exits `1` and lists every problem on standard error (X3).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Unknown flag, missing argument, no command, unknown mode | `Outcome::Usage(String)` | `2` |
| No workspace found from the flag, `WORKBENCH_WORKSPACE` or the current folder | `LocateError::NotFound`, `no workspace found: use "--workspace", set "WORKBENCH_WORKSPACE", or run inside a folder that holds ".workbench"` | `1` |
| `--workspace` names a folder with no `.workbench/` | `LocateError::NotAWorkspace`, naming the folder | `1` |
| Invalid configuration | `ConfigError::Invalid(Vec<ConfigProblem>)`, every problem listed on standard error | `1` |
| `manual --mode operational-support` or `--mode testing-support` in Release 1 | `mode "<mode>" is not available yet: use "developer-support"` | `1` |
| Query before the first index | `StoreError::NotIndexed`, `no graph yet: run "workbench index"` | `1` |
| Store written by another format version | `StoreError::WrongFormat { found }`, `store was written by another version`, says to run `workbench index --force` | `1` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `exit_codes_are_0_1_and_2` | Unit | `Outcome::Done` maps to `0`, `Outcome::Failed` to `1`, `Outcome::Usage` to `2` (X3) |
| `no_command_is_a_usage_error` | Unit | `Cli::try_parse_from` with no command gives exit code `2` (X3) |
| `unknown_flag_exits_2` | Binary | Running the binary with an unknown flag exits `2` (X3) |
| `unknown_mode_is_a_usage_error` | Binary | `manual` with a name that is not a mode exits `2` (X3) |
| `operational_support_is_refused` | Binary | `manual --mode operational-support` exits `1`, with "not available yet" on standard error (X3) |
| `invalid_configuration_exits_1_and_lists_every_problem` | Binary | Exit code `1`, and both problems on standard error (X3) |
| `query_before_index_says_to_index` | Binary | Exit code `1`, and standard error is `no graph yet: run "workbench index"` (X3) |
| `wrong_format_version_is_refused` | Store | With `format_version` set to a value other than the current `FORMAT_VERSION`, opening the store is refused with `StoreError::WrongFormat`, whose message is `store was written by another version`; the command line adds `: run "workbench index --force"` ([wiring](../command-line/wiring.md), X3) |

The workspace-location errors are proven by tests owned by [configuration: workspace-location](../configuration/workspace-location.md): `no_workspace_exits_1_and_names_the_flag`, `nothing_found_names_the_flag_and_the_variable` and `flag_without_dot_workbench_is_an_error`.

## Out of scope (deferred)

None.

## Open questions

None.
