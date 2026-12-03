# Feature: Modes

Status: draft
Module: [`utcp-manual`](./README.md)
Capabilities: `M5`, `M6`
Depends on: none

## Objective

The manual is printed for one mode at a time, and the mode decides which tools it lists. Release 1 ships `developer-support`, the mode for writing and changing code, which lists the twelve graph tools. The names `operational-support` and `testing-support` are reserved: `manual` knows them and refuses them until they ship, so a user who asks for one learns it is coming rather than that it does not exist. When it is done, `Mode` parses the three names, `developer-support` is the default and the only available mode, and it names its twelve tools in a fixed order.

## Interface

```rust
/// A mode of the UTCP manual.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Default)]
pub enum Mode {
    /// Writing and changing code. The default.
    #[default]
    DeveloperSupport,
    /// Looking into a deployment. Reserved; Release 3.
    OperationalSupport,
    /// Automation testing with Playwright. Reserved; not scheduled.
    TestingSupport,
}

/// A name that is not a mode. Its text holds the name and the three mode names.
/// The shape is decided by the drafter.
#[derive(Debug, Clone, PartialEq, Eq, thiserror::Error)]
#[error("unknown mode \"{name}\": use \"developer-support\", \"operational-support\" or \"testing-support\"")]
pub struct UnknownMode {
    /// The text that was given.
    pub name: String,
}

impl FromStr for Mode {
    type Err = UnknownMode;
    // "developer-support", "operational-support", "testing-support"
}

impl Mode {
    /// The mode's name on the command line.
    pub fn as_str(self) -> &'static str;
    /// Whether this release ships the mode. Only `DeveloperSupport` in Release 1.
    pub fn is_available(self) -> bool;
    /// The names of the tools the manual lists, in order. Empty for a mode
    /// that is not available.
    pub fn tools(self) -> &'static [&'static str];
}
```

**Modes.**

| Mode | `as_str` | Available in Release 1 | `tools()` |
|---|---|---|---|
| `DeveloperSupport` | `developer-support` | yes | `explore`, `node`, `file`, `search`, `callers`, `callees`, `impact`, `tests`, `neighbors`, `files`, `dependencies`, `status` |
| `OperationalSupport` | `operational-support` | no | none |
| `TestingSupport` | `testing-support` | no | none |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| UM7 | A mode name is exactly one of `developer-support`, `operational-support`, `testing-support`. Any other text is refused with `UnknownMode`, whose text holds all three names. A mode has no file of its own | Type |
| UM8 | `developer-support` is the default when no mode is given | Command |
| UM9 | In Release 1 only `developer-support` is available. `operational-support` and `testing-support` are refused with a message on standard error that the mode is not available yet. The exit code belongs to [X3](../ground-rules/exit-codes.md) | Command |
| UM10 | `developer-support` lists the twelve graph tools in this order: `explore`, `node`, `file`, `search`, `callers`, `callees`, `impact`, `tests`, `neighbors`, `files`, `dependencies`, `status`. No mode lists a tool that runs a command that writes ([UM20](./graph-tools.md)) | Command |

## Behaviour

**The default.** `workbench manual --workspace /home/you/acme/workspace` prints the `developer-support` manual (UM8).

**Two modes.** An AI tool that needs two modes loads two manuals, one per mode.

**A reserved mode.** `workbench manual --mode operational-support` writes nothing to standard output, writes a message that the mode is not available yet to standard error, and exits `1` (UM9, [X3](../ground-rules/exit-codes.md)). `--mode testing-support` does the same.

**An unknown name.** `workbench manual --mode nonsense` is a wrong command line and exits `2` ([X3](../ground-rules/exit-codes.md)). The message lists the three names (UM7).

**A list, not a lock.** A UTCP client runs `workbench` itself, so it can run a command its mode does not list. Every command only reads ([X1](../ground-rules/read-only-queries.md)), and that, not the list, keeps a mode safe.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A name that is not a mode | `UnknownMode { name }`: `unknown mode "<name>": use "developer-support", "operational-support" or "testing-support"` | `2` |
| `operational-support` or `testing-support` in Release 1 | `mode "<mode>" is not available yet: use "developer-support"` | `1` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `three_names_parse` | Unit | `developer-support`, `operational-support`, `testing-support` give `DeveloperSupport`, `OperationalSupport`, `TestingSupport`, and `as_str` gives each name back (UM7) |
| `unknown_name_lists_the_three` | Unit | `"nonsense".parse::<Mode>()` gives `UnknownMode { name: "nonsense" }`, and its text is `unknown mode "nonsense": use "developer-support", "operational-support" or "testing-support"` (UM7) |
| `default_mode_is_developer_support` | Unit | `Mode::default()` is `DeveloperSupport` (UM8) |
| `only_developer_support_is_available` | Unit | `is_available` is `true`, `false`, `false` for the three modes (UM9) |
| `developer_support_lists_the_twelve_graph_tools` | Unit | `Mode::DeveloperSupport.tools()` equals the twelve names of UM10, in that order (UM10) |
| `unavailable_modes_list_no_tools` | Unit | `tools()` is empty for `OperationalSupport` and `TestingSupport` (UM10) |
| `testing_support_is_refused` | Binary | `workbench manual --mode testing-support` exits `1`, standard output is empty, and standard error is exactly `mode "testing-support" is not available yet: use "developer-support"` followed by a newline (UM9) |
| [`operational_support_is_refused`](../ground-rules/exit-codes.md) | Binary | Owned by `ground-rules`; covers UM9 for `operational-support` |
| [`unknown_mode_is_a_usage_error`](../ground-rules/exit-codes.md) | Binary | Owned by `ground-rules`; covers UM7 through the command line |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The tools of `operational-support` (O5 to O10) | Release 3 | The operational mode gets its own module |
| The tools of `testing-support` (M9) | Later | Not designed |
| Language-server tools in `developer-support` (M7) | Later | Not designed |

## Open questions

| Question | Blocks |
|---|---|
