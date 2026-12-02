# Feature: Command tree

Status: draft
Module: [`command-line`](./README.md)
Capabilities: `U1` to `U7`
Depends on: none

## Objective

The command tree turns the words of a command line into one typed `Command`, with every flag checked for its type and its combinations, and does nothing else. A wrong command line is caught here, before any file is read, and ends with exit code `2` ([X3](../ground-rules/exit-codes.md)). It also defines `Outcome`, the value every command ends with, and its exit code. When it is done, each of the fifteen commands parses into its own variant, every flag below has the type and the default it lists, and every invalid combination is a usage error.

## Interface

**The commands.** One binary, `workbench`, with these fifteen commands. `[...]` is optional, `...` repeatable, `|` one of.

| Command | Synopsis |
|---|---|
| `init` | `workbench init [--enable-shared-skills [--platform claude\|copilot]...]` |
| `skills link` | `workbench skills link [--platform claude\|copilot]...` |
| `check` | `workbench check` |
| `index` | `workbench index [--force] [--project <id>]` |
| `status` | `workbench status` |
| `explore` | `workbench explore <question> [--max-files <n>] [--project <id>\|*]` |
| `node` | `workbench node <node> [--no-source]`, or `workbench node --file <project>:<path> [--offset <n>] [--limit <n>]` |
| `query` | `workbench query <text> [--kind <kind>\|*] [--project <id>\|*] [--limit <n>]` |
| `callers` | `workbench callers <node> [--depth <n>] [--limit <n>]` |
| `callees` | `workbench callees <node> [--depth <n>] [--limit <n>]` |
| `impact` | `workbench impact <node> [--depth <n>]`, or with `--tests`: `workbench impact <node>... --tests [--depth <n>]`, or `workbench impact --file <project>:<path> --tests [--depth <n>]` |
| `neighbors` | `workbench neighbors <node> [--depth <n>] [--direction in\|out\|both] [--edge <kind>]...` |
| `files` | `workbench files [--project <id>\|*] [--failed] [--unreached]` |
| `deps` | `workbench deps` |
| `manual` | `workbench manual [--mode <name>]` |

**Global flags**, accepted before or after the command:

| Flag | Type | Default | Meaning |
|---|---|---|---|
| `--workspace <dir>` | path | none | The workspace folder. How it is used is [configuration/workspace-location](../configuration/workspace-location.md) |
| `-v` | switch | off | More detail in messages on standard error |
| `--json` | switch | off | Print the result as JSON: [json-output](./json-output.md) |
| `--help`, `-h` | switch | | Print the help on standard output, exit `0` |
| `--version`, `-V` | switch | | Print the version on standard output, exit `0` |

**Command flags.** A default marked *queries* is applied by the use case, not here: the flag is passed as `Option<u32>`, and [queries/budgets](../queries/budgets.md) owns the value, its range and its clamping. The value shown is for help text.

| Command | Flag or argument | Type | Default |
|---|---|---|---|
| `init` | `--enable-shared-skills` | switch | off |
| `init`, `skills link` | `--platform` | `claude` or `copilot`, repeatable | none given: both platforms ([skills/link-commands](../skills/link-commands.md)) |
| `index` | `--force` | switch | off |
| `index` | `--project` | project id | none: every project |
| `explore` | `<question>` | text, required | |
| `explore` | `--max-files` | `u32` | 8, *queries* |
| `explore`, `query`, `files` | `--project` | project id, or `*` | `*`: no filter |
| `node` | `<node>` | text: a node id, or `<scope>:<qualified name>` ([queries/node-ref](../queries/node-ref.md)) | |
| `node` | `--no-source` | switch | off |
| `node` | `--file` | `<project>:<path>` | |
| `node` | `--offset` | `u32`, a 1-based line number | 1, minimum 1, *queries* |
| `node` | `--limit` | `u32`, lines | 2,000, *queries* |
| `query` | `<text>` | text, required | |
| `query` | `--kind` | a node kind's storage name ([graph-model/node-kinds](../graph-model/node-kinds.md)), such as `class`, `route`, `command`, or `*` | `*`: no filter |
| `query` | `--limit` | `u32` | 10, *queries* |
| `callers`, `callees` | `--depth` | `u32` | 1, *queries* |
| `callers`, `callees` | `--limit` | `u32` | 20, *queries* |
| `impact` | `<node>...` | one node text; with `--tests`, one or more | |
| `impact` | `--file` | `<project>:<path>`, only with `--tests` | |
| `impact` | `--depth` | `u32`, the code part only | 2, *queries* |
| `impact` | `--tests` | switch | off |
| `neighbors` | `--depth` | `u32` | 1, *queries* |
| `neighbors` | `--direction` | `in`, `out` or `both` | *queries* |
| `neighbors` | `--edge` | an edge kind's storage name ([graph-model/edge-kinds](../graph-model/edge-kinds.md)), repeatable | none: every kind but `Contains` ([queries/neighbors](../queries/neighbors.md)) |
| `files` | `--failed` | switch | off |
| `files` | `--unreached` | switch | off |
| `manual` | `--mode` | text | [utcp-manual/modes](../utcp-manual/modes.md), as [manual-subcommand](./manual-subcommand.md) uses it |

**Types**, in `src/adapters/driving/cli/mod.rs` and `exit.rs`:

```rust
/// The parsed command line.
#[derive(Debug, clap::Parser)]
#[command(name = "workbench", version)]
pub struct Cli {
    #[arg(long, global = true)]
    pub workspace: Option<PathBuf>,
    #[arg(short = 'v', global = true)]
    pub verbose: bool,
    #[arg(long, global = true)]
    pub json: bool,
    #[command(subcommand)]
    pub command: Command,
}

/// One command, with its own flags.
#[derive(Debug, clap::Subcommand)]
pub enum Command {
    Init { enable_shared_skills: bool, platforms: Vec<Platform> },
    Skills(SkillsCommand),
    Check,
    Index { force: bool, project: Option<ProjectId> },
    Status,
    Explore { question: String, max_files: Option<u32>, project: Option<ProjectId> },
    Node { target: NodeTarget },
    Query { text: String, kind: Option<NodeKindName>, project: Option<ProjectId>, limit: Option<u32> },
    Callers { node: String, depth: Option<u32>, limit: Option<u32> },
    Callees { node: String, depth: Option<u32>, limit: Option<u32> },
    Impact { target: ImpactTarget, depth: Option<u32>, tests: bool },
    Neighbors { node: String, depth: Option<u32>, direction: Option<Direction>, edges: Vec<EdgeKindName> },
    Files { project: Option<ProjectId>, failed: bool, unreached: bool },
    Deps,
    Manual { mode: Option<String> },
}

#[derive(Debug, clap::Subcommand)]
pub enum SkillsCommand { Link { platforms: Vec<Platform> } }

#[derive(Debug)]
pub enum NodeTarget {
    Node { node: String, no_source: bool },
    File { file: String, offset: Option<u32>, limit: Option<u32> },
}

#[derive(Debug)]
pub enum ImpactTarget { Nodes(Vec<String>), File(String) }

/// How a command ended.
#[derive(Debug)]
pub enum Outcome { Done, Failed(String), Usage(String) }
impl Outcome {
    /// `0` for `Done`, `1` for `Failed`, `2` for `Usage`.
    pub fn exit_code(&self) -> u8;
}
```

**Parsing a kind.** `--kind` and `--edge` are parsed here, because `graph-model` gives the names only through `as_str`. A `--kind` value is the `NodeKindName` in `NodeKindName::ALL` whose `as_str()` equals it exactly; an `--edge` value is the `EdgeKindName` in `EdgeKindName::ALL` whose `as_str()` equals it exactly. Any other text is a usage error (CL8).

```rust
/// `clap` value parsers for `--kind` and `--edge`.
fn parse_node_kind(text: &str) -> Result<NodeKindName, String>;   // NodeKindName::ALL, matched by as_str
fn parse_edge_kind(text: &str) -> Result<EdgeKindName, String>;   // EdgeKindName::ALL, matched by as_str
```

**`--direction` left out.** `neighbors` in [queries/neighbors](../queries/neighbors.md) takes a plain `Direction`, so `Command::Neighbors` keeps `Option<Direction>` and [wiring](./wiring.md) puts the default in place of `None`. The default's value is open.

**`--mode`.** `Command::Manual` keeps the mode as text. [wiring](./wiring.md) hands it to [manual-subcommand](./manual-subcommand.md), and maps its `UnknownMode` to `Outcome::Usage`, exit `2`.

`Platform` is owned by [skills/skill-links](../skills/skill-links.md). `ProjectId` by [graph-model/names-and-paths](../graph-model/names-and-paths.md). `NodeKindName` by [graph-model/node-kinds](../graph-model/node-kinds.md). `EdgeKindName` by [graph-model/edge-kinds](../graph-model/edge-kinds.md). `Direction` by [queries/walk](../queries/walk.md). A field that holds `None` for a filter means no filter. The `<node>` and `<project>:<path>` texts are kept as text here and parsed by [queries/node-ref](../queries/node-ref.md).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CL1 | The binary has exactly the fifteen commands of the table, with the names given: `init`, `skills link`, `check`, `index`, `status`, `explore`, `node`, `query`, `callers`, `callees`, `impact`, `neighbors`, `files`, `deps`, `manual`. The tree makes no decision about the graph, the configuration or the store | Command |
| CL2 | `--workspace`, `-v` and `--json` are global: each may come before or after the command, with the same result | Command |
| CL3 | For `--project` on `explore`, `query` and `files`, and for `--kind` on `query`, the value `*` means no filter and parses as `None` | Command |
| CL4 | `node` takes exactly one of `<node>` and `--file`. `--no-source` goes only with `<node>`; `--offset` and `--limit` go only with `--file`. Any other combination is a usage error | Command |
| CL5 | `impact` takes exactly one `<node>`. With `--tests` it also takes several `<node>` or `--file`, never both and never neither. Several `<node>` or `--file` without `--tests` is a usage error, exit `2`, with the message `impact takes one node; several nodes or --file need --tests`. `--depth` goes with every form | Command |
| CL6 | `--platform` takes `claude` or `copilot` and may be given more than once. On `init` it is accepted only with `--enable-shared-skills` | Command |
| CL7 | `neighbors --direction` accepts only `in`, `out` and `both`. `--edge` may be given more than once, and each value is an edge kind's storage name | Command |
| CL8 | A numeric flag takes a decimal `u32`. Text that is not one, or a `--kind`, `--edge` or `--project` value that is not a valid name, is a usage error. A number outside the range [queries/budgets](../queries/budgets.md) sets is passed on, not refused here. No source says which exit code an invalid `--project` id gives; exit `2`, as a wrong command line, is decided by the drafter | Command |
| CL9 | `workbench --version` prints the `version` of `Cargo.toml` on standard output and exits `0`. `workbench --help` and `workbench <command> --help` print the help on standard output and exit `0` | Command |

A usage error ends with `Outcome::Usage` and exit code `2`, and `workbench` with no command prints the help and exits `2`; both are [X3](../ground-rules/exit-codes.md).

## Behaviour

**The quick start parses.** `workbench impact shared-api:shared_api.models.Invoice` gives `Command::Impact { target: ImpactTarget::Nodes(["shared-api:shared_api.models.Invoice"]), depth: None, tests: false }`. `depth: None` lets [queries/impact](../queries/impact.md) apply its default of 2 (CL1).

**Global flags anywhere.** `workbench status --workspace ~/acme/workspace` and `workbench --workspace ~/acme/workspace status` give the same `Cli` (CL2).

**No filter.** `workbench query Invoice --kind '*' --project '*'` gives `kind: None, project: None`, the same as leaving both out. The UTCP manual sends `*` because a call template cannot leave an argument out (CL3).

**`node`.** `workbench node billing-api:billing.worker.send_invoice --no-source` parses. `workbench node --file billing-api:src/billing/worker.py --offset 2 --limit 2` parses. `workbench node x --file billing-api:src/billing/worker.py` and `workbench node` alone are usage errors, exit `2`. So is `workbench node x --offset 2` (CL4).

**`impact`.** `workbench impact a` gives one node. `workbench impact a b --tests` gives two nodes. `workbench impact --file billing-api:src/billing/routes/invoices.py --tests` gives a file. `workbench impact a b` and `workbench impact --file billing-api:src/x.py` are usage errors with exit `2` and the message `impact takes one node; several nodes or --file need --tests` on standard error. `workbench impact a --file billing-api:src/x.py --tests` is a usage error (CL5).

**Skills.** `workbench init --enable-shared-skills --platform claude` parses. `workbench init --platform claude` is a usage error. `workbench skills link --platform claude --platform copilot` gives both (CL6).

**`neighbors`.** `workbench neighbors x --direction up` is a usage error. `--edge joins --edge publishes` gives two kinds (CL7).

**Numbers.** `workbench query Invoice --limit ten` is a usage error, exit `2`. `--limit 500` parses as `Some(500)`; the use case brings it to 100 (CL8).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| No command, unknown command, unknown flag, missing argument | `Outcome::Usage(String)`, holding `clap`'s message | `2` |
| `node` with both or neither of `<node>` and `--file`; a flag of one form with the other | `Outcome::Usage(String)` | `2` |
| `impact` with nodes and `--file`, or with neither | `Outcome::Usage(String)` | `2` |
| `impact` without `--tests` and with several nodes or `--file` | `Outcome::Usage` holding `impact takes one node; several nodes or --file need --tests` | `2` |
| `init --platform` without `--enable-shared-skills` | `Outcome::Usage(String)` | `2` |
| `--direction` other than `in`, `out`, `both`; an unknown `--kind` or `--edge` name; a `--project` that is not a valid project id; a numeric flag that is not a `u32` | `Outcome::Usage(String)` | `2` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `every_command_parses` | Unit | One line of arguments for each of the fifteen commands gives the matching `Command` variant (CL1) |
| `workspace_flag_may_follow_the_command` | Unit | `status --workspace x` and `--workspace x status` give the same `workspace` (CL2) |
| `json_and_verbose_may_follow_the_command` | Unit | `status --json -v` and `--json -v status` give `json == true` and `verbose == true` (CL2) |
| `star_means_no_filter` | Unit | `--project '*'` on `query`, `explore` and `files`, and `--kind '*'` on `query`, parse as `None` (CL3) |
| `node_takes_a_node_or_a_file_not_both` | Unit | Both together is an error; neither is an error; each alone parses (CL4) |
| `node_flags_belong_to_their_form` | Unit | `node x --offset 2` and `node --file p:a.py --no-source` are errors (CL4) |
| `impact_takes_one_node_without_tests` | Unit | `impact x` gives `ImpactTarget::Nodes` of length 1 and `tests == false` (CL5) |
| `impact_several_nodes_or_file_need_tests` | Unit | With `--tests`: two nodes give `ImpactTarget::Nodes` of length 2, `--file p:a.py` gives `ImpactTarget::File`, `--file` with a node is an error, neither is an error. Without `--tests`, `impact a b` and `impact --file p:a.py` each give `Outcome::Usage` holding exactly `impact takes one node; several nodes or --file need --tests` and exit code `2` (CL5) |
| `impact_tests_and_files_unreached_parse` | Unit | `impact x --tests` gives `tests == true`; `files --unreached` gives `unreached == true` (CL5) |
| `platform_needs_enable_shared_skills` | Unit | `init --platform claude` alone is an error; with `--enable-shared-skills` it parses (CL6) |
| `skills_link_takes_platforms` | Unit | `skills link --platform claude --platform copilot` gives `[Claude, Copilot]` (CL6) |
| `neighbors_direction_accepts_only_three_values` | Unit | `in`, `out`, `both` parse; `--direction up` is an error (CL7) |
| `edge_may_be_given_more_than_once` | Unit | Two `--edge` values give a list of two (CL7) |
| `numeric_flag_refuses_text` | Unit | `query x --limit ten` is an error; `--limit 500` gives `Some(500)` (CL8) |
| `unknown_kind_is_a_usage_error` | Unit | `query x --kind klass` is an error (CL8) |
| `version_prints_the_cargo_version` | Binary | `workbench --version`: exit `0`, standard output holds `env!("CARGO_PKG_VERSION")` (CL9) |
| `help_exits_0` | Binary | `workbench --help` and `workbench impact --help`: exit `0`, the help on standard output (CL9) |
| [`exit_codes_are_0_1_and_2`](../ground-rules/exit-codes.md) | Unit | `Outcome::exit_code` gives `0`, `1`, `2` ([X3](../ground-rules/exit-codes.md)) |
| [`no_command_is_a_usage_error`](../ground-rules/exit-codes.md) | Unit | No command gives exit code `2` ([X3](../ground-rules/exit-codes.md)) |
| [`unknown_flag_exits_2`](../ground-rules/exit-codes.md) | Binary | An unknown flag exits `2` ([X3](../ground-rules/exit-codes.md)) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Shell completions (U10) | Later | Not designed |

## Open questions

| Question | Blocks |
|---|---|
| Does `-v` have a long form, such as `--verbose`? The sources name only `-v` | CL2 help text |
| `impact --tests` with `--depth`: `tests_to_run` takes no depth. Owner to choose: a usage error (exit `2`), or accepted and ignored | CL5 |
| `files --failed --unreached` together: an intersection (failed files no root reaches), a usage error, or one of them wins? `files` takes a status filter and `unreached: bool` separately | `files` parsing, [wiring](./wiring.md) |
| Does `--project` on `index` accept `*`? The sources give `*` only for `query`, `explore` and `files` | CL3 |
| The value of the `neighbors --direction` default, which [wiring](./wiring.md) applies, is not in the usage guide; the draft gives `both`. [queries/budgets](../queries/budgets.md) must state it | Help text of `neighbors`, CL47 of wiring |
