# Feature: Graph tools

Status: draft
Module: [`utcp-manual`](./README.md)
Capabilities: `M2`, `M3`
Depends on: [manual-document](./manual-document.md), [modes](./modes.md), [argument-safety](./argument-safety.md), [command-line/command-tree](../command-line/command-tree.md)

## Objective

This feature defines the twelve graph tools of `developer-support`, one per query: `explore`, `node`, `file`, `search`, `callers`, `callees`, `impact`, `tests`, `neighbors`, `files`, `dependencies` and `status`. Each tool is a call template over its `workbench` command, so it gives the same answer as the command. A template is a fixed line: it cannot leave an argument out or add a flag only when one is given. So every argument is required, filters take `*` for no filter, and flags that are only present or absent stay on the command line. No tool runs a command that writes. When it is done, `tool_specs` gives the twelve `ToolSpec`s, each passes [argument-safety](./argument-safety.md), and each template, filled with sample values, parses as its command.

## Interface

```rust
/// The tools a mode lists, in the order of `Mode::tools`. Empty for a mode
/// that is not available.
pub fn tool_specs(mode: Mode) -> Vec<ToolSpec>;
```

`ToolSpec` belongs to [manual-document](./manual-document.md), `Mode` to [modes](./modes.md). Each `command` below is written without the ` --json --workspace "<workspace>"` that [UM5](./manual-document.md) appends. In a command, `"<name>"` stands for `"UTCP_ARG_<name>_UTCP_END"`.

**The tools.**

| Tool | Command |
|---|---|
| `explore` | `workbench explore "<question>" --project "<project>" --max-files "<max_files>"` |
| `node` | `workbench node "<node>"` |
| `file` | `workbench node --file "<file>" --offset "<offset>" --limit "<limit>"` |
| `search` | `workbench query "<text>" --kind "<kind>" --project "<project>" --limit "<limit>"` |
| `callers` | `workbench callers "<node>" --depth "<depth>" --limit "<limit>"` |
| `callees` | `workbench callees "<node>" --depth "<depth>" --limit "<limit>"` |
| `impact` | `workbench impact "<node>" --depth "<depth>"` |
| `tests` | `workbench impact "<node>" --tests` |
| `neighbors` | `workbench neighbors "<node>" --depth "<depth>" --direction "<direction>"` |
| `files` | `workbench files --project "<project>"` |
| `dependencies` | `workbench deps` |
| `status` | `workbench status` |

**The arguments.** Every argument is in its tool's `required` list. Patterns are those of [argument-safety](./argument-safety.md).

| Tool | Argument | Schema | Default |
|---|---|---|---|
| `explore` | `question` | string, `TEXT_PATTERN` | open |
| `explore` | `project` | string, `PROJECT_PATTERN` | `*` |
| `explore` | `max_files` | integer, `1` to `20` | `8` (draft) |
| `node` | `node` | string, `NODE_PATTERN` | open |
| `file` | `file` | string, `NODE_PATTERN` | open |
| `file` | `offset` | integer, `minimum` `0`, maximum open | `0` |
| `file` | `limit` | integer, `1` to `2000` | `200` (draft) |
| `search` | `text` | string, `TEXT_PATTERN` | open |
| `search` | `kind` | string, `enum`: `*` and every `NodeKindName::as_str` value, in the order of `NodeKindName::ALL` ([node-kinds](../graph-model/node-kinds.md)), as `query --kind` accepts ([CL3](../command-line/command-tree.md)) | `*` |
| `search` | `project` | string, `PROJECT_PATTERN` | `*` |
| `search` | `limit` | integer, `1` to `100` | `10` |
| `callers`, `callees` | `node` | string, `NODE_PATTERN` | open |
| `callers`, `callees` | `depth` | integer, `1` to `10` | `1` |
| `callers`, `callees` | `limit` | integer, `1` to `100` | `20` |
| `impact` | `node` | string, `NODE_PATTERN` | open |
| `impact` | `depth` | integer, `1` to `10` | `2` |
| `tests` | `node` | string, `NODE_PATTERN` | open |
| `neighbors` | `node` | string, `NODE_PATTERN` | open |
| `neighbors` | `depth` | integer, `1` to `10` | `1` (draft) |
| `neighbors` | `direction` | string, `enum`: `in`, `out`, `both` | `both` (draft; the command's own default is open in `queries`) |
| `files` | `project` | string, `PROJECT_PATTERN` | `*` |

An integer range, written as `minimum` and `maximum`, equals the range of the command's option in [queries/budgets](../queries/budgets.md) (QY11), so no value the schema allows is clamped by the command. `offset` has `minimum` `0`; its `maximum` is open.

`dependencies` and `status` take no argument: their `inputs` are `{"type": "object", "properties": {}, "required": []}`.

The defaults are the values the AI tool is told to send. They may differ from the command's own defaults, which the [`queries`](../queries/README.md) module owns: `file`'s `200` is passed explicitly where the command's own default is 2,000. The defaults marked draft are not settled.

**The descriptions.** One or two sentences for an AI tool: what the tool answers and when to choose it. These are drafts, to be tuned with a real AI tool.

| Tool | Description |
|---|---|
| `explore` | Answers a question in one call, with source code, call flow and blast radius. Start here. |
| `node` | Shows one node of the graph. |
| `file` | Shows part of one file, with its source and the nodes it holds. |
| `search` | Finds nodes by name. Each result is a location, not source. |
| `callers` | Lists what calls a node. |
| `callees` | Lists what a node calls. |
| `impact` | Lists what is affected if a node changes, through the code and then through what runs, across projects. Use it before changing shared code. |
| `tests` | Lists the tests to run for a change to a node, as pytest node ids. |
| `neighbors` | Lists what is directly related to a node, including runtime links such as HTTP calls and topics. |
| `files` | Lists the indexed files, by project. |
| `dependencies` | Lists the dependencies between projects. |
| `status` | Reports what is in the graph and whether it is current. |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| UM16 | `tool_specs(Mode::DeveloperSupport)` gives exactly the twelve tools of the tables above, with those names, commands and argument schemas, in the order of [UM10](./modes.md) | Command |
| UM17 | Every argument of a tool is in its schema's `required` list. Every argument the tables give a default has a `default` with that value, and the AI tool is told to send it | Command |
| UM18 | `*` means no filter. Only `project` and `kind` accept it | Command |
| UM19 | A flag that is only present or absent, and a repeatable option, are not in any tool: no command holds `--no-source`, `--failed`, `--unreached` or `--edge`. `--tests` appears only in `tests`, where it is fixed | Command |
| UM20 | Every tool runs a query command. No tool runs `index`, `init`, `check`, `manual` or `skills` | Command |
| UM21 | In every command, every required positional argument of the query command is filled by a placeholder, each placeholder fills a distinct argument, and the command, filled with values its schema allows, parses with `Cli::try_parse_from` as the matching query command of [command-tree](../command-line/command-tree.md) | Command |
| UM22 | Every description is one or two sentences, not empty, and at most 300 characters. `explore`'s says to start with it, and holds the word `start` in any case | Command |

## Behaviour

**`node` and `file` are two tools.** `workbench node` takes a node or, with `--file`, a file. One template cannot be either-or, so `node` takes only `node`, and `file` takes `file`, `offset` and `limit`. Both run `workbench node`; only `file`'s holds `--file`.

**`tests` is a tool of its own.** `impact --tests` answers a different question from `impact`: the tests to run, not what is affected. Its command fixes `--tests` and takes only `node`.

**A filled call.** An AI tool asking what breaks if `Invoice` changes calls `impact` with `{"node": "shared-api:shared_api.models.Invoice", "depth": 2}`. The client runs `workbench impact "shared-api:shared_api.models.Invoice" --depth "2" --json --workspace "/home/you/acme/workspace"`.

**No filter.** `search` with `{"text": "Invoice", "kind": "*", "project": "*", "limit": 10}` runs `workbench query "Invoice" --kind "*" --project "*" --limit "10" ...`. The shell does not expand `*` inside quotes, and `workbench` reads `*` as no filter (a rule of [command-tree](../command-line/command-tree.md)).

**What stays on the command line.** `node --no-source`, `files --failed`, `files --unreached`, `neighbors --edge`, `impact` with several nodes, and `impact --file` are not reachable through the manual.

**A mode that is not available.** `tool_specs(Mode::OperationalSupport)` is empty.

## Errors

None. A tool that breaks [argument-safety](./argument-safety.md) is refused by `build_manual` ([UM14](./argument-safety.md)).

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `twelve_tools_each_with_a_schema` | Unit | `tool_specs(DeveloperSupport)` has twelve entries, named as UM10 in order; each `inputs` is an object with `type` `"object"`, `properties` and `required` (UM16) |
| `every_tool_passes_argument_safety` | Unit | `check_tool` gives `Ok(())` for each of the twelve (UM16, [UM14](./argument-safety.md)) |
| `every_argument_is_required_and_has_a_default` | Unit | In each schema, `required` lists every property, and each property the tables give a default carries that `default` (UM17) |
| `star_is_the_no_filter_value` | Unit | `project` and `kind` accept `*`; no other argument's pattern or enum does (UM18) |
| `no_flag_is_left_for_the_model_to_toggle` | Unit | No command holds `--no-source`, `--failed`, `--unreached` or `--edge`; only `tests`' holds `--tests` (UM19) |
| `no_tool_runs_a_command_that_writes` | Unit | The subcommand of every command is one of `explore`, `node`, `query`, `callers`, `callees`, `impact`, `neighbors`, `files`, `deps`, `status`; none is `index`, `init`, `check`, `manual` or `skills` (UM20) |
| `every_call_template_parses_as_a_command` | Unit | For each tool, the command filled with each argument's default, or a sample value its pattern allows, plus ` --json --workspace "/home/you/acme/workspace"`, split as `sh` would, parses with `Cli::try_parse_from` into the matching query command (UM21) |
| `required_arguments_match_the_command` | Unit | In each command, every required positional of its query command is filled by a placeholder, and no two placeholders fill the same argument or flag (UM21) |
| `node_and_file_are_two_tools` | Unit | `node` takes only `node`; `file` takes `file`, `offset`, `limit`. Filled, both parse as `workbench node`: `node`'s without `--file`, `file`'s with it (UM16, UM21) |
| `neighbors_has_no_edge_argument` | Unit | The `neighbors` schema has no `edges` property and its command holds no `--edge` (UM19) |
| `every_description_is_one_or_two_sentences` | Unit | No description is empty, none is longer than 300 characters, and each has one or two sentence ends (UM22) |
| `explore_description_says_to_start_with_it` | Unit | `explore`'s description holds `start`, ignoring case (UM22) |
| `unavailable_mode_has_no_tools` | Unit | `tool_specs(OperationalSupport)` and `tool_specs(TestingSupport)` are empty (UM16) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| `node --no-source`, `files --failed`, `files --unreached`, `neighbors --edge`, several nodes or `--file` for `impact` | Command line only | A template is a fixed line (ADR 0022) |
| The graph tools in `operational-support` (O10) | Release 3 | The operational mode gets its own module |

## Open questions

| Question | Blocks |
|---|---|
| What `default` the subject arguments carry: `question`, `node`, `file`, `text`. The sources say every argument has a default but give none for these | UM17 |
| The draft defaults: `explore` `max_files` `8`, `file` `limit` `200`, `neighbors` `depth` `1` and `direction` `both` (TO_REFINE) | UM16, UM17 |
| Check with a real client that an argument given at its default value is inserted as expected, and what a client does with an argument left out (TO_REFINE) | UM17 |
| The `file` tool's `offset` default `0` and `minimum` `0` come from the draft manual, but [queries/node-view](../queries/node-view.md) counts lines from 1 (`offset 2, limit 2` gives lines 2 and 3), so `0` may name no line. Owner decision: keep `0`, or make the default and minimum `1`. The `maximum` of `offset` is also open | UM16, [UM13](./argument-safety.md) |
| `impact` `depth` is `1` to `10`, following the command's range; the draft manual said `0` to `10`. Confirm | UM16 |
| The descriptions are drafts, best tuned by trying them with a real AI tool | UM22 |
| Whether `explore` and `impact` stay under the client's 120-second call limit on a large workspace (TO_REFINE) | Approval of the tools |
| What a call that runs past 120 seconds returns (TO_REFINE) | Approval of the tools |
