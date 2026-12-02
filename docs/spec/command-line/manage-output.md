# Feature: Manage output

Status: draft
Module: [`command-line`](./README.md)
Capabilities: `U1`, `U2`, `U3`, `U4`
Depends on: none (within this module). Other modules: [configuration/init-files](../configuration/init-files.md), [configuration/config-errors](../configuration/config-errors.md), [configuration/validated-model](../configuration/validated-model.md), [configuration/reserved-sections](../configuration/reserved-sections.md), [skills/link-commands](../skills/link-commands.md), [workspace-indexing/index-workspace-layer](../workspace-indexing/index-workspace-layer.md), [graph-model/warnings-and-checkouts](../graph-model/warnings-and-checkouts.md), [queries/status](../queries/status.md), [queries/freshness](../queries/freshness.md)

## Objective

The commands that set up, check, build and report on a workspace print short reports a person reads once: which files `init` wrote, which links `skills link` made, every problem `check` found, what `index` did, and what `status` says about the graph. Each renderer is a pure function from a report to a `String`, tested by building the report by hand. When it is done, each of the five commands prints the layout below, and `status` matches the usage guide's sample.

## Interface

In `src/adapters/driving/cli/render/manage.rs`. Every function returns text ending in a newline.

```rust
pub fn init(report: &InitReport) -> String;
pub fn link_skills(report: &LinkReport) -> String;
pub fn problems(problems: &[ConfigProblem]) -> String;   // `check`, and `index` when the configuration is invalid
pub fn check_ok(config: &Config, verbose: bool) -> String;
pub fn index(summary: &IndexSummary) -> String;
pub fn status(workspace: &WorkspaceRoot, answer: &Answer<StatusReport>) -> String;   // `workspace` is the root `run` found: `StatusReport` does not hold it
```

| Type | Owned by | Fields used |
|---|---|---|
| `InitReport` | [configuration/init-files](../configuration/init-files.md) | `written: Vec<PathBuf>`, `kept: Vec<PathBuf>` |
| `LinkReport` | [skills/skill-links](../skills/skill-links.md) | `linked: Vec<PathBuf>`, `kept: Vec<PathBuf>`, `conflicts: Vec<PathBuf>` |
| `ConfigProblem` | [configuration/config-errors](../configuration/config-errors.md) | `rule: ConfigRule`, `field: String`, `message: String` |
| `Config` | [configuration/validated-model](../configuration/validated-model.md) | `projects`, `stacks`, `notices: Vec<String>` |
| `IndexSummary` | [wiring](./wiring.md#interface), which merges the code stages' summary into it | `files_read`, `files_skipped`, `nodes`, `edges`, `warnings: Vec<Warning>`, `failed_files: Vec<FileRef>` |
| `StatusReport` | [queries/status](../queries/status.md) | `indexed_at`, `counts`, `checkouts`, `warnings`, `failed_files`; and the answer's `freshness` (`changed_files`, `new_files`) |

Where each text goes (with `--json`, `init`, `check` and `skills link` print a JSON object to standard output instead, [CL54](./json-output.md#rules)): `index` writes its summary to standard error and nothing to standard output ([X2](../ground-rules/output-streams.md)), except with `--json`, when it writes the summary to standard output ([CL48](./json-output.md)). `problems` goes to standard error ([X3](../ground-rules/exit-codes.md)). `status` is a query result and goes to standard output.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CL20 | `init` prints two groups, the files written and the files kept, each path once | Command |
| CL21 | `skills link` and `init --enable-shared-skills` print three groups: links made, links kept, and conflicts. Each conflict says the path was left alone | Command |
| CL22 | Each configuration problem is printed on its own line as `<field>: <message> (<rule id>)`, such as `projects[0].links[0].project: no project named "ledger" (CF6)` ([config-errors](../configuration/config-errors.md#messages)). Every problem is printed, in the order given | Command |
| CL23 | `check` on a valid configuration prints how many projects and shared stacks it holds, such as `4 projects, 1 shared stack`. With `-v` it adds one line per entry of `notices`, each printed as `notice: <text>` | Command |
| CL24 | The `index` summary holds six numbers, the fields of the merged `IndexSummary` ([wiring](./wiring.md), CL52): files read, files skipped, nodes, edges, warnings, and files that failed to parse | Command |
| CL25 | `status` prints only values that `StatusReport` and `Freshness` hold, under these labels in this order: `Workspace` (the root passed in), `Indexed` (`indexed_at`), `Graph` (`counts`: nodes, edges, files), `Changed` (`changed_files` and `new_files`), `Checkouts`, `Warnings`, `Failed`. Each label is padded to the same width, and its value follows on the same line. `Checkouts`, `Warnings` and `Failed` print their count, then one line each, indented by two spaces. A checkout line is the project id, two spaces, the branch (or `detached` when there is a commit and no branch), two spaces, and the first seven characters of the commit; a project with no `head` prints the project id, two spaces and `no git checkout`. The checkouts come from the stored data: the branch and commit at the time of the last index, not the ones on disk now ([queries/README](../queries/README.md#out-of-scope-deferred), moved projects are deferred) | Command |
| CL26 | `status` prints each warning on its own line under `Warnings`, indented by two spaces, as `warning: <message>`, plus ` (<subject location>)` when the warning has a subject. The subject location is the `Location` of the subject node as [CL11](./read-output.md) prints a location line's place: `<path>:<line>` for a parsed node, and `<scope name>:<qualified name>` for a declared node. [wiring](./wiring.md) looks the subject node up before rendering. The message texts are those of [warnings-and-checkouts](../graph-model/warnings-and-checkouts.md#messages) | Command |
| CL27 | `status` on a store that was never indexed prints `no graph yet: run "workbench index"` and exits `0` | Command |

## Behaviour

**`init`.** In an empty folder, `workbench init` lists eight paths under the written group and none under kept: `config.yml`, `.gitignore`, `skills/workbench/SKILL.md`, `skills/python/SKILL.md`, `ops/config.yml` and the three files of `ops/contexts/`. In a folder that already held an edited `skills/python/SKILL.md`, that path is under kept and the other seven under written (CL20). What `init` writes and keeps is [configuration/init-files](../configuration/init-files.md).

**`skills link`.** In the Acme Shop workspace after `init`, `workbench skills link` lists four links made: `.claude/skills/python`, `.claude/skills/workbench`, `.github/skills/python`, `.github/skills/workbench`. Run again, the four are kept. A team's own `.claude/skills/python/` folder is listed under conflicts as left alone (CL21).

**`check`, invalid.** A link to an unknown project prints, on standard error (CL22):

```
projects[0].links[0].project: no project named "ledger" (CF6)
```

**`check`, valid.** On a valid configuration with four projects and one shared stack, `workbench check` prints a line holding `4 projects, 1 shared stack`. With `-v` on `templates/config.yml`, it adds three lines, one per reserved section (CL23).

**`index`.** `workbench index` on Acme Shop writes a summary with the six numbers to standard error, and nothing to standard output (CL24, [X2](../ground-rules/output-streams.md)). With `--json` the summary goes to standard output instead (CL48, [json-output](./json-output.md)).

**`status`.** On Acme Shop before the `networks` entry for ledger is added, `workbench status` prints (CL25, CL26; the graph and checkout numbers are those of `examples/acme-shop/site/graph.json`):

```
Workspace   ~/acme/workspace
Indexed     2026-11-16 09:12
Graph       178 nodes, 287 edges, 21 files
Changed     3 files changed, 1 new file since the last index. Run `workbench index`.
Checkouts   4
  billing-api  main  0bb8bbe
  ledger-api   main  77f554d
  shared-api   main  e5324bd
  web-app      main  7d2a841
Warnings    2
  warning: network "backbone" has no known real name (ledger-api:ledger.backbone)
  warning: stack "billing-api" is named after its folder, and a link names it (billing-api:billing-api)
Failed      0
```

The sample shows only fields that exist: there is no count of projects or stacks. With nothing changed and no new file, `Changed` reads `Nothing changed since the last index.`

**`status`, never indexed.** `workbench status` in a workspace with no graph prints `no graph yet: run "workbench index"` and exits `0`. Every other query exits `1` there ([wiring](./wiring.md)).

## Errors

None. A renderer cannot fail; errors are mapped in [wiring](./wiring.md).

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `init_lists_written_and_kept_files` | Unit | A report with seven written and one kept: two groups, each path once (CL20) |
| `link_report_lists_linked_kept_and_conflicts` | Unit | Three groups; the conflict's line says it was left alone (CL21) |
| `each_problem_shows_its_field_message_and_rule` | Unit | `projects[0].links[0].project: no project named "ledger" (CF6)` (CL22) |
| `every_problem_is_printed_in_order` | Unit | Three problems give three lines, in the order given (CL22) |
| `check_ok_counts_projects_and_stacks` | Unit | Four projects and one shared stack: `4 projects, 1 shared stack` (CL23) |
| `check_ok_lists_reserved_sections_under_verbose` | Unit | Three notices: three more lines with `verbose == true`, none without (CL23) |
| `index_summary_has_all_six_numbers` | Unit | A summary with six distinct values: each appears in the text (CL24) |
| `status_matches_the_usage_guide_layout` | Unit | The seven labels `Workspace`, `Indexed`, `Graph`, `Changed`, `Checkouts`, `Warnings`, `Failed`, in order, padded to the same width, and no text about projects or stacks counts (CL25) |
| `status_prints_warnings_as_message_and_subject_location` | Unit | A warning with message `network "backbone" has no known real name` and a Network subject prints `  warning: network "backbone" has no known real name (ledger-api:ledger.backbone)`; one with no subject prints `  warning: <message>` with no parentheses (CL26) |
| `status_shows_a_branch_per_project` | Unit | With the four checkouts of Acme (branch `main`, commits `0bb8bbe3…`, `77f554d5…`, `e5324bd0…`, `7d2a8414…`): the lines `  billing-api  main  0bb8bbe`, `  ledger-api   main  77f554d`, `  shared-api   main  e5324bd` and `  web-app      main  7d2a841` appear, in that order (CL25). A detached checkout prints `detached`; a project with `head: None` prints `no git checkout` |
| `status_changed_line_counts_changed_and_new_files` | Unit | `changed_files == 3` and `new_files == 1` give `3 files changed, 1 new file since the last index. Run `workbench index`.`; both `0` give `Nothing changed since the last index.` (CL25) |
| `status_of_an_empty_store_says_to_index` | Unit | `indexed_at == None`: `no graph yet: run "workbench index"` (CL27) |
| [`results_go_to_stdout_and_messages_to_stderr`](../ground-rules/output-streams.md) | Binary | `index` without `--json` writes its summary to standard error, and nothing to standard output ([X2](../ground-rules/output-streams.md)). With `--json` the summary is on standard output (CL48) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| Which stream carries the success reports of `init`, `skills link` and `check`: are they results (standard output) or messages (standard error)? | [wiring](./wiring.md), the binary tests of those commands |
| The headings of the `init` and `skills link` groups, and how each path is printed (relative to the workspace root or absolute) | Exact-output tests of CL20, CL21 |
| The exact sentence of `check` on success around `4 projects, 1 shared stack`, and how a project-owned stack is counted | Exact-output test of CL23 |
| The exact wording and layout of the `index` summary | Exact-output test of CL24 |
| Whether `Workspace` abbreviates the home folder to `~`, as the sample does | CL25 |
| Whether `Indexed` is in local time or UTC, and its exact format (the sample shows `YYYY-MM-DD HH:MM`) | CL25 |
| Whether counts use `,` as a thousands separator in every locale, as the sample does | CL25 |
