# Feature: Manual document

Status: draft
Module: [`utcp-manual`](./README.md)
Capabilities: `M2`
Depends on: [argument-safety](./argument-safety.md)

## Objective

This feature builds the UTCP manual from a list of tools and a workspace path. The manual is one JSON document: the UTCP version, the version of `workbench`, and one object per tool with its name, description, input schema, tags and `cli` call template. Every command in it ends with `--json` and the absolute workspace path, because an AI tool usually runs a command inside some other repository. Building is a pure function, so the same inputs always give the same bytes. When it is done, `build_manual` turns any list of safe tools into the manual, and refuses a relative workspace or a tool that fails [argument-safety](./argument-safety.md).

## Interface

```rust
/// The UTCP version the manual is written for.
pub const FORMAT_VERSION: &str = "1.0.1";

/// One tool of the manual, as the tool table gives it.
#[derive(Debug, Clone)]
pub struct ToolSpec {
    /// The tool's name, such as `impact`.
    pub name: &'static str,
    /// One or two sentences for an AI tool.
    pub description: &'static str,
    /// A JSON Schema object: `type`, `properties`, `required`.
    pub inputs: serde_json::Value,
    /// The command line without its suffix, such as
    /// `workbench impact "UTCP_ARG_node_UTCP_END" --depth "UTCP_ARG_depth_UTCP_END"`.
    pub command: &'static str,
}

/// Builds the manual. Reads no file and runs no command.
pub fn build_manual(tools: &[ToolSpec], workspace: &Path) -> Result<serde_json::Value, ManualError>;

/// Writes the manual as one pretty-printed JSON document and a final newline.
pub fn print_manual<W: Write>(tools: &[ToolSpec], workspace: &Path, out: W) -> Result<(), ManualError>;

#[derive(Debug, thiserror::Error)]
pub enum ManualError {
    /// The workspace path is not absolute.
    #[error("workspace path \"{path}\" is not absolute")]
    RelativeWorkspace { path: PathBuf },
    /// The workspace path holds a character that can end its quotes (UM15).
    #[error("unsafe workspace path: {0}")]
    UnsafeWorkspace(SafetyError),
    /// A tool fails a check of argument-safety (UM14).
    #[error("unsafe tool \"{tool}\": {source}")]
    UnsafeTool { tool: &'static str, source: SafetyError },
    /// Standard output could not be written.
    #[error("cannot write the manual: {0}")]
    Write(std::io::Error),
}
```

`SafetyError` belongs to [argument-safety](./argument-safety.md).

**The document.** For the `impact` tool and the workspace `/home/you/acme/workspace`:

```json
{
  "utcp_version": "1.0.1",
  "manual_version": "0.1.0",
  "tools": [
    {
      "name": "impact",
      "description": "Lists what is affected if a node changes, through the code and then through what runs, across projects. Use it before changing shared code.",
      "inputs": {
        "type": "object",
        "properties": {
          "node": { "type": "string", "pattern": "^[A-Za-z0-9_/][A-Za-z0-9_.:@/{}, -]{0,299}$" },
          "depth": { "type": "integer", "minimum": 1, "maximum": 10, "default": 2 }
        },
        "required": ["node", "depth"]
      },
      "tags": ["workbench", "graph"],
      "tool_call_template": {
        "call_template_type": "cli",
        "commands": [
          {
            "command": "workbench impact \"UTCP_ARG_node_UTCP_END\" --depth \"UTCP_ARG_depth_UTCP_END\" --json --workspace \"/home/you/acme/workspace\"",
            "append_to_final_output": true
          }
        ]
      }
    }
  ]
}
```

The values of each tool's `inputs` belong to [graph-tools](./graph-tools.md).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| UM1 | The manual is one JSON object with exactly three fields: `utcp_version`, `manual_version` and `tools`. It has no top-level name, as in the UTCP shape. `tools` is an array with one object per tool, in the order of the list given to `build_manual` | Command |
| UM2 | `utcp_version` is `FORMAT_VERSION`, `"1.0.1"`. `manual_version` is the version of `workbench`, from `Cargo.toml` (`CARGO_PKG_VERSION`) | Command |
| UM3 | Each tool object has exactly the fields `name`, `description`, `inputs`, `tags` and `tool_call_template`. `tags` is `["workbench", "graph"]`. There is no `outputs` field | Command |
| UM4 | `tool_call_template` is `{"call_template_type": "cli", "commands": [...]}` with exactly one command object, and that object has `"append_to_final_output": true`, always written out because the UTCP pages disagree on its default | Command |
| UM5 | Every command is the tool's `command` followed by ` --json --workspace "<workspace>"`, where `<workspace>` is the absolute workspace path, written whole: not split, and not escaped by hand. `build_manual` refuses a relative path with `ManualError::RelativeWorkspace` naming the path | Build |
| UM6 | `build_manual` is pure: it reads no file and runs no command. `print_manual` writes the document pretty-printed, followed by one newline and nothing else. The same tools and workspace give the same bytes | Command |

## Behaviour

**The normal case.** `print_manual` with the twelve `developer-support` tools and `/home/you/acme/workspace` writes one JSON document of twelve tool objects, then a newline. Every command ends in `--json --workspace "/home/you/acme/workspace"`.

**A path with spaces or letters outside ASCII.** `/home/you/acme shop/é` appears in every command as `--workspace "/home/you/acme shop/é"`: one value inside the quotes (UM5). The JSON encoder escapes nothing in it but what JSON needs.

**A relative path.** `build_manual(tools, Path::new("acme/workspace"))` gives `ManualError::RelativeWorkspace { path: "acme/workspace" }` (UM5). The command makes the path absolute before it calls `build_manual` ([command-line/manual-subcommand](../command-line/manual-subcommand.md)), so a user never meets this error.

**A path that can end its quotes.** `/home/you/a"b` gives `ManualError::UnsafeWorkspace` ([UM15](./argument-safety.md)).

**An unsafe tool.** A tool whose command or inputs fail a check of [argument-safety](./argument-safety.md) gives `ManualError::UnsafeTool` naming the tool. Nothing is printed: the whole manual is refused ([UM14](./argument-safety.md)).

**An empty list.** `build_manual(&[], workspace)` gives a manual whose `tools` is `[]`.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The workspace path is relative | `ManualError::RelativeWorkspace { path }`: `workspace path "<path>" is not absolute` | `n/a` |
| The workspace path holds `"`, `$`, a backtick, `\`, a newline or a NUL | `ManualError::UnsafeWorkspace(SafetyError)`: `unsafe workspace path: <safety error>` | `n/a` |
| A tool fails a safety check | `ManualError::UnsafeTool { tool, source }`: `unsafe tool "<tool>": <safety error>` | `n/a` |
| Writing the output fails | `ManualError::Write(io::Error)`: `cannot write the manual: <io error>` | `n/a` |

The exit codes these give through `workbench manual` belong to [command-line/manual-subcommand](../command-line/manual-subcommand.md).

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `manual_has_three_top_level_fields` | Unit | The object's keys are exactly `utcp_version`, `manual_version`, `tools` (UM1) |
| `tools_keep_the_order_given` | Unit | Built from tools named `b`, `a`, the `tools` array names `b` then `a` (UM1) |
| `manual_states_the_format_version` | Unit | `utcp_version` equals `"1.0.1"` (UM2) |
| `manual_version_is_the_crate_version` | Unit | `manual_version` equals `env!("CARGO_PKG_VERSION")` (UM2) |
| `tool_object_has_exactly_five_fields` | Unit | Each tool's keys are exactly `name`, `description`, `inputs`, `tags`, `tool_call_template`; `tags` is `["workbench","graph"]`; no `outputs` (UM3) |
| `call_template_is_one_cli_command` | Unit | `call_template_type` is `"cli"`, `commands` has length 1, `append_to_final_output` is `true` (UM4) |
| `every_call_template_carries_json_and_the_workspace` | Unit | Every command ends with ` --json --workspace "/home/you/acme/workspace"` (UM5) |
| `workspace_path_with_spaces_and_non_ascii_is_kept_whole` | Unit | With `/home/you/acme shop/é`, every command holds `--workspace "/home/you/acme shop/é"` exactly (UM5) |
| `relative_workspace_is_refused` | Unit | `acme/workspace` gives `ManualError::RelativeWorkspace` whose path is `acme/workspace` (UM5) |
| `same_inputs_give_the_same_bytes` | Unit | Two `print_manual` calls with the same inputs write equal bytes (UM6) |
| `output_is_one_json_document` | Unit | The written bytes parse as one JSON value, followed by exactly one `\n` (UM6) |
| `unsafe_tool_refuses_the_whole_manual` | Unit | A list with one tool whose placeholder is unquoted gives `ManualError::UnsafeTool` naming it, and `print_manual` writes no bytes (UM6, [UM14](./argument-safety.md)) |
| `manual_error_texts` | Unit | `RelativeWorkspace { path: "acme/workspace" }` is `workspace path "acme/workspace" is not absolute`; `UnsafeWorkspace` of `UnsafePath { path: "/a$b", character: '$' }` is `unsafe workspace path: "/a$b" holds the character '$'`; `UnsafeTool { tool: "impact", source: UnquotedPlaceholder { name: "node" } }` is `unsafe tool "impact": placeholder "node" is not alone inside double quotes` |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| The field names `utcp_version`, `manual_version`, `tools`, `inputs`, `tags`, `tool_call_template`, `call_template_type`, `commands`, `append_to_final_output` come from the examples on the UTCP pages, not from a schema. Check each against the UTCP specification and the chosen client (TO_REFINE) | UM1 to UM4 |
| Is `1.0.1` the UTCP version to target? It is the version of the UTCP intro example (TO_REFINE) | UM2 |
| What clients use `tags` for (TO_REFINE) | UM3 |
| Whether clients need `outputs`. It is left out (TO_REFINE) | UM3 |
| Whether the chosen client ignores a field it does not know (TO_REFINE) | UM3 |
| Whether `rs-utcp` is worth a crate. It has not been read (TO_REFINE) | Tech stack only |
