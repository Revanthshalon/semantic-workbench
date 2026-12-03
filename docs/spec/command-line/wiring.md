# Feature: Wiring

Status: draft
Module: [`command-line`](./README.md)
Capabilities: `U1` to `U8`
Depends on: [command-tree](./command-tree.md), [read-output](./read-output.md), [manage-output](./manage-output.md), [json-output](./json-output.md). Other modules: [configuration/workspace-location](../configuration/workspace-location.md), [configuration/loading](../configuration/loading.md), [configuration/init-files](../configuration/init-files.md), [configuration/config-errors](../configuration/config-errors.md), [skills/link-commands](../skills/link-commands.md), [storage/opening-the-store](../storage/opening-the-store.md), [storage/format-version](../storage/format-version.md), [storage/index-transaction](../storage/index-transaction.md), [workspace-indexing/index-workspace-layer](../workspace-indexing/index-workspace-layer.md), [code-indexing/incremental-indexing](../code-indexing/incremental-indexing.md), [code-indexing/analysis-pipeline](../code-indexing/analysis-pipeline.md), [storage/store-port](../storage/store-port.md), [queries/node-ref](../queries/node-ref.md), and every query feature of [queries](../queries/README.md)

## Objective

Wiring joins the command tree to the use cases. For each command it finds the workspace, loads the configuration, opens the store the way the command needs, calls one use case, renders the result as text or JSON, and turns every error into an exit code and a message that says what to do. `main` builds the adapters, writes the two streams and exits. Its tests run the real binary on the Acme Shop workspace. When it is done, the quick start of the usage guide runs as written, every command has a test that runs the binary, and `#![allow(dead_code)]` is gone from `src/main.rs` ([GR25](../ground-rules/README.md#working-rules-gr)).

## Interface

In `src/adapters/driving/cli/run.rs`:

```rust
/// Runs one parsed command and returns how it ended and what it printed.
pub fn run(cli: Cli, env: &Env) -> (Outcome, Output);

/// What the process prints.
#[derive(Debug, Default)]
pub struct Output { pub stdout: String, pub stderr: String }

/// What `run` reads from the process, passed in so tests need not set it.
#[derive(Debug)]
pub struct Env {
    pub cwd: PathBuf,
    pub workspace_var: Option<OsString>,   // the value of `WORKBENCH_WORKSPACE`
    pub stdout_is_terminal: bool,
}
```

**What `run` builds for a query.** After loading the configuration, `run` builds one context and hands it to the use case:

```rust
QueryContext {
    store,                                   // opened read-only: storage/opening-the-store
    files: DiskFiles,                        // workspace-indexing/index-workspace-layer
    roots: ProjectRoots::new(roots),         // each project's id, its path resolved against the workspace root, and its `exclude` patterns
}
```

`run` builds no `Git` for a query: `freshness` needs none ([queries/freshness](../queries/freshness.md)). `index` builds `DiskGit` for the checkouts of the layer. `QueryContext` and `ProjectRoots` are [queries/query-results](../queries/query-results.md)'.

**What `index` runs.** In `src/adapters/driving/cli/index.rs`:

```rust
/// The only `IndexOptions`. The functions of workspace-indexing and code-indexing take the
/// fields they need, not this struct.
#[derive(Debug, Clone, PartialEq, Eq, Default)]
pub struct IndexOptions { pub force: bool, pub project: Option<ProjectId> }

/// What `workbench index` reports: the code stages' `CodeSummary` merged with the counts of the whole index.
#[derive(Debug, Clone, PartialEq, serde::Serialize)]
pub struct IndexSummary {
    pub files_read: u64,            // CodeSummary::files_read
    pub files_skipped: u64,         // CodeSummary::files_skipped
    pub nodes: u64,                 // nodes of `writer.graph()`, read again after stage 2's writes
    pub edges: u64,                 // edges of that same graph
    pub warnings: Vec<Warning>,     // the layer's warnings (WorkspaceIndexed::warnings), then stage 2's (StageTwoOutput::warnings)
    pub failed_files: Vec<FileRef>, // CodeSummary::failed_files
}

pub fn run_index<S: GraphStore, F: Files, G: Git, P: LanguageParser>(
    store: &S, workspace: &IndexWorkspace<F, G>, code: &IndexCode<F, P>,
    root: &WorkspaceRoot, options: &IndexOptions,
) -> Result<IndexSummary, IndexError>;
```

`IndexError` is workspace-indexing's. `IndexSummary` is the type [manage-output](./manage-output.md) renders and `index --json` prints ([CL48](./json-output.md)).

`src/main.rs` parses `Cli` (a parse error becomes `Outcome::Usage`), builds `Env` from the process, calls `run`, writes `Output.stdout` to standard output and `Output.stderr` to standard error, and exits with `Outcome::exit_code()`.

**What each command calls:**

| Command | Finds the workspace | Loads the configuration | Store | Calls | Renders |
|---|---|---|---|---|---|
| `init` | no: uses `Env.cwd` | no | not opened | `init` of [configuration/init-files](../configuration/init-files.md), then with `--enable-shared-skills` `link_skills` of [skills/link-commands](../skills/link-commands.md) with the `root` of the `InitReport` | `init`, `link_skills` |
| `skills link` | yes | no | not opened | `link_skills` | `link_skills` |
| `check` | yes | yes | not opened | `load` of [configuration/loading](../configuration/loading.md) | `check_ok` or `problems` |
| `index` | yes | no: `IndexWorkspace::run` loads it ([WX1](../workspace-indexing/index-workspace-layer.md)) | for writing | `run_index`, which runs the stages of [CL49](#rules) with `IndexOptions { force, project }` | `index` or `problems` |
| `status` | yes | yes | read-only | `status` | `status` |
| `explore` | yes | yes | read-only | `explore` | `explore` |
| `node` | yes | yes | read-only | `node`, or `file` with `--file` | `node`, `file` |
| `query` | yes | yes | read-only | `search` | `search` |
| `callers`, `callees` | yes | yes | read-only | `callers`, `callees` | `calls` |
| `impact` | yes | yes | read-only | `impact` with its one node, or `tests_to_run` with `--tests` (the only form that takes several nodes or `--file`, [CL5](./command-tree.md)) | `impact`, `tests` |
| `neighbors` | yes | yes | read-only | `neighbors` | `neighbors` |
| `files` | yes | yes | read-only | `files` | `files` |
| `deps` | yes | yes | read-only | `deps` | `deps` |
| `manual` | by [manual-subcommand](./manual-subcommand.md) (UM23) | no | not opened | `print_manual(tool_specs(mode), workspace)` of [utcp-manual](../utcp-manual/README.md), with the mode text; its `UnknownMode` becomes `Outcome::Usage` (CL46) | the manual |

A query opens the store read-only and never writes it ([X1](../ground-rules/read-only-queries.md)). `index` holds the only write transaction ([X5](../ground-rules/one-index-at-a-time.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CL32 | Every command but `init` and `manual` finds the workspace from `--workspace`, then `Env.workspace_var`, then `Env.cwd` and its parents, by [configuration/workspace-location](../configuration/workspace-location.md), before it reads anything else. `init` works in `Env.cwd` | Command |
| CL33 | `check` and every query load the configuration through [configuration/loading](../configuration/loading.md) before they open the store. `index` does not load it itself: `IndexWorkspace::run` loads it ([WX1](../workspace-indexing/index-workspace-layer.md)), so it is read once. An invalid configuration, from `load` or as `IndexError::Config` or `IndexError::Problems`, prints every problem with `problems` on standard error and exits `1`; a query or `check` then opens no store, and `index` drops its writer, so nothing is written ([CL50](#rules), [WX2](../workspace-indexing/index-workspace-layer.md)) | Command |
| CL34 | `init`, `skills link` and `check` never open or create the store. `index` is the only command that opens it for writing | Command |
| CL35 | Each error of the table under Errors becomes `Outcome::Failed` with the message the table gives, written to standard error. No error is printed as a Rust `Debug` value or a panic | Command |
| CL36 | A `<node>` that matches more than one node exits `1`, and standard error lists every candidate as a location line ([CL11](./read-output.md)), and asks for a more specific name. A `<node>` that matches none exits `1` and names the text that was asked | Command |
| CL37 | A write to a standard output that the reader has closed ends the program quietly with exit code `0`: nothing is written to standard error, and nothing panics | Command |
| CL38 | `init --enable-shared-skills` behaves as [SK29](../skills/link-commands.md) says. `run` passes `link_skills` the `root: WorkspaceRoot` that `init` returns in its `InitReport`, and the given platforms | Command |
| CL39 | With `--json`, `run` renders through [json-output](./json-output.md) in place of the text renderer; it never prints both. On a failure it prints no JSON ([CL54](./json-output.md#rules)): the message goes to standard error as without `--json`, and standard output is empty | Command |
| CL45 | For `status` only, a `StoreError::NotIndexed` from opening the store ([ST18](../storage/opening-the-store.md)) is not an error: `run` returns the never-indexed `Answer<StatusReport>` of [QY53](../queries/status.md), with `indexed_at: None`, zero counts, empty lists, a `Freshness` with `indexed_at: None`, `changed_files: 0` and `new_files: 0`, and `truncated: None`. It renders it ([CL27](./manage-output.md), [CL31](./json-output.md)) and exits `0`. Every other query exits `1` on `NotIndexed` | Command |
| CL46 | `manual`'s mode text is handed to [manual-subcommand](./manual-subcommand.md). An `UnknownMode` from it becomes `Outcome::Usage` with its text, exit `2`, as [X3](../ground-rules/exit-codes.md) requires | Command |
| CL49 | `index` runs these steps, in this order, in `run_index`: (1) `store.begin_index(options.force)`; (2) `IndexWorkspace::run(&mut writer, root)`, which loads the configuration, builds and validates the workspace layer and calls `rebuild_workspace_layer` ([workspace-indexing/index-workspace-layer](../workspace-indexing/index-workspace-layer.md)); (3) stage 1: `IndexCode::run(&mut writer, projects, known, import_names, entry_files, options.force, options.project.as_ref())`, where `projects` is `config.projects`, `import_names` and `entry_files` are those `IndexWorkspace::run` returned, and `known` is `store.files(..)` read before step 1 and empty when `force` is set; (4) `writer.clear_resolutions()`; (5) `writer.graph()`; (6) stage 2: `analyse(StageTwoInput { graph, services, import_names, flow_rounds })`, then for each `resolved` pair `writer.resolve`, for each `dropped` id `writer.drop_reference`, and `writer.replace_analysis` with the `Analysis` built from the output ([code-indexing/analysis-pipeline](../code-indexing/analysis-pipeline.md)); (7) `writer.commit()`. Step 2 is one call: configuration, layer and `rebuild_workspace_layer`. Nothing but steps 1 and 7 opens or commits the writer | Command |
| CL50 | An error at any step before `commit`, or a `StoreError` from any write, returns the error from `run_index` and drops the writer. A dropped writer rolls every write back ([X5](../ground-rules/one-index-at-a-time.md)), so the store keeps the previous graph and `indexed_at` | Command |
| CL51 | There is one `IndexOptions { force: bool, project: Option<ProjectId> }`, the one above. `Command::Index { force, project }` becomes it, and the functions of `workspace-indexing` and `code-indexing` take `force` and `project` as plain arguments | Command |
| CL52 | `run_index` merges `CodeSummary` into `IndexSummary` as the fields above say: `files_read`, `files_skipped` and `failed_files` from `CodeSummary`; `nodes` and `edges` counted from `writer.graph()` after stage 2's writes and before `commit`; `warnings` the layer's, then stage 2's. A configuration or graph failure gives no summary | Command |
| CL53 | `impact` without `--tests` is called with exactly one node. A command line with several nodes or `--file` and no `--tests` never reaches `run`: it is a usage error from [command-tree](./command-tree.md) (CL5). With `--tests`, `run` calls `tests_to_run` with `TestsFor::Nodes` or `TestsFor::File` | Command |
| CL47 | `neighbors` without `--direction` is called with the default `Direction` that [queries/budgets](../queries/budgets.md) states, put in place of `None` by `run`, because the use case takes a plain `Direction`. The value is open | Command |
| CL55 | `index --project <id>` with an id that is not the id of a project in the configuration returns `IndexError::UnknownProject { id, known }`, where `known` holds the configured project ids in configuration order. `run_index` checks it as soon as `IndexWorkspace::run` has returned the loaded configuration (its `config.projects`), before stage 1, and returns it as [CL50](#rules) says, so the writer is dropped and nothing is written. Without `--project` there is no check. The message is `no project named "<id>"`, a colon, and `projects are "billing-api", "ledger-api"` listing every configured id; the exit code is `1`, because the command line is well formed and the command cannot do what it names ([X3](../ground-rules/exit-codes.md)), as for a `<node>` that matches nothing | Command |

## Behaviour

**The quick start.** In an empty folder, `workbench init` exits `0`. With the Acme Shop configuration in place, `workbench check`, `workbench index`, `workbench status` and `workbench impact shared-api:shared_api.models.Invoice` each exit `0`. The impact's standard output names `shared-api`, `billing-api`, `ledger-api` and `web-app`.

**Finding the workspace from elsewhere.** From inside `~/acme/billing`, a project outside the workspace folder, `workbench status` with `WORKBENCH_WORKSPACE=~/acme/workspace` reports on the Acme Shop workspace (CL32). With neither the flag nor the variable, it exits `1` with `no workspace found: use "--workspace", set "WORKBENCH_WORKSPACE", or run inside a folder that holds ".workbench"`.

**An invalid configuration.** `workbench index` with a link to an unknown project prints `projects[0].links[0].project: no project named "ledger" (CF6)` on standard error and exits `1`. `IndexWorkspace::run` returns the problems before it writes anything, `run_index` drops the writer, and the previous graph stays (CL33, CL50).

**Never indexed.** `workbench impact shared-api:shared_api.models.Invoice` before the first index exits `1` with `no graph yet: run "workbench index"`. `workbench status` there prints `no graph yet: run "workbench index"` and exits `0` ([manage-output](./manage-output.md)).

**Ambiguous node.** `workbench node billing-api:api` matches Binary `api` of project `billing-api` and Service `api` of stack `billing-api`. It exits `1`, and standard error lists both as location lines (CL36).

**`init` twice.** A second `workbench init` in the same folder exits `1`, and `.workbench/config.yml` is unchanged ([configuration/init-files](../configuration/init-files.md)).

**Shared skills.** `workbench init --enable-shared-skills` in an empty folder writes the eight files and makes the four links, with the root `init` returned ([SK29](../skills/link-commands.md), CL38). Its tests, and those of `skills link`, are [skills/link-commands](../skills/link-commands.md)'.

**`manual` with a wrong mode.** `workbench manual --mode nonsense` exits `2` (CL46).

**A closed pipe.** `workbench files | head -1` exits `0`, with nothing on standard error (CL37).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A wrong command line | `Outcome::Usage`, see [command-tree](./command-tree.md) | `2` |
| No workspace from the flag, the variable or the folders | `LocateError` ([configuration/workspace-location](../configuration/workspace-location.md)): `no workspace found`, naming `--workspace` and `WORKBENCH_WORKSPACE` | `1` |
| `--workspace` names a folder with no `.workbench/` | `LocateError::NotAWorkspace`, naming the folder | `1` |
| `.workbench/config.yml` is missing | `ConfigError::Missing`, naming the path ([configuration/config-errors](../configuration/config-errors.md)) | `1` |
| The configuration cannot be parsed, such as an unknown field | `ConfigError` with the parser's message, line and column; an unknown field is named | `1` |
| The configuration breaks a rule | `ConfigError::Invalid(Vec<ConfigProblem>)`, every problem printed by `problems` | `1` |
| `init` where a configuration exists | `InitError::AlreadyInitialised` ([configuration/init-files](../configuration/init-files.md)); nothing is written | `1` |
| Linking skills fails | `SkillsError` ([skills/link-commands](../skills/link-commands.md)), with its message | `1` |
| A query other than `status` before the first index | `StoreError::NotIndexed` ([storage/opening-the-store](../storage/opening-the-store.md)): `no graph yet: run "workbench index"` | `1` |
| `status` before the first index | Not an error (CL45) | `0` |
| The store was written by another format version, or is not a store | `StoreError::WrongFormat { found }` ([storage/format-version](../storage/format-version.md)). The message is `store was written by another version: run "workbench index --force"`: the `StoreError` text, a colon, and the remedy | `1` |
| A second `index` while one runs | `StoreError::IndexRunning` ([storage/index-transaction](../storage/index-transaction.md)). The message is `an index is already running: wait for it to finish; queries still answer from the last graph`: the `StoreError` text, a colon, and the remedy | `1` |
| `index` stops on a configuration or graph rule | `IndexError` ([workspace-indexing/index-workspace-layer](../workspace-indexing/index-workspace-layer.md)), with its problems or violations; the writer is dropped (CL50) | `1` |
| `index --project` names no configured project | `IndexError::UnknownProject { id, known }` (CL55): `no project named "<id>": projects are "<id>", "<id>"`; the writer is dropped | `1` |
| `<node>` matches several nodes | `QueryError::Ambiguous(Vec<Location>)` ([queries/node-ref](../queries/node-ref.md)): the line `<n> nodes match: use a scope or an id to pick one`, then each candidate as a location line | `1` |
| `<node>` matches nothing | `QueryError::NotFound`: `no node matches "<asked>"` | `1` |
| A node or file reference is not well formed | `QueryError::BadReference`: `"<text>" is not a valid reference: write <form>` | `1` |
| Standard output closed by the reader | Not an error | `0` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `quick_start_runs_from_init_to_impact` | Binary | `init` in an empty folder, then with the Acme configuration: `check`, `index`, `status` and `impact shared-api:shared_api.models.Invoice` each exit `0` |
| `impact_names_all_four_projects` | Binary | Standard output of that `impact` holds `shared-api`, `billing-api`, `ledger-api` and `web-app` |
| `every_read_command_exits_0_on_the_indexed_fixture` | Binary | `explore`, `node`, `node --file`, `query`, `callers`, `callees`, `neighbors`, `files` and `deps`, each with an Acme argument, exit `0` with output on standard output |
| `workspace_variable_finds_the_workspace` | Binary | Run from a folder outside the workspace with `WORKBENCH_WORKSPACE` set: `status` exits `0` (CL32) |
| `workspace_path_with_spaces_works` | Binary | The fixture copied to a folder named `acme shop é`: `index` and `status` exit `0` (CL32) |
| `invalid_configuration_keeps_the_store` | Binary | After a good `index`, breaking the configuration: `index` exits `1`, and `status` still reports the previous counts (CL33) |
| `check_and_init_create_no_store` | Binary | After `init` and `check`: no `.workbench/graph.db` (CL34) |
| `wrong_format_store_says_to_force` | Binary | With `format_version` set to a value other than the current `FORMAT_VERSION` in the store: `status` exits `1`, and standard error holds `workbench index --force` (CL35) |
| `ambiguous_node_lists_the_candidates` | Binary | `node billing-api:api` exits `1`, and standard error lists both nodes (CL36) |
| `unknown_node_names_what_was_asked` | Binary | `node shared-api:shared_api.models.Nope` exits `1`, and standard error holds `shared_api.models.Nope` (CL36) |
| `init_twice_refuses_the_second_time` | Binary | Exit code `1`, and `.workbench/config.yml` is unchanged |
| [`init_enable_shared_skills_writes_and_links`](../skills/link-commands.md) | Binary | `init --enable-shared-skills` exits `0` and makes the four links ([SK29](../skills/link-commands.md), CL38) |
| [`skills_link_twice_changes_nothing`](../skills/link-commands.md) | Binary | `skills link` run twice: the links are kept ([skills/link-commands](../skills/link-commands.md)) |
| `status_before_index_exits_0` | Binary | In a workspace with no `graph.db`: `status` exits `0` and prints `no graph yet: run "workbench index"`; `deps` there exits `1` (CL45) |
| `unknown_mode_is_a_usage_error_through_run` | Unit | `run` on `Command::Manual { mode: Some("nonsense") }` gives `Outcome::Usage` (CL46) |
| `neighbors_without_direction_uses_the_default` | Binary | `neighbors` of Service `api` of stack `billing-api` with no `--direction` gives the same standard output as with the default named in [queries/budgets](../queries/budgets.md) (CL47) |
| `index_runs_the_stages_in_order` | Unit | `run_index` on Acme, over a `MemoryStore` wrapped to log every call, logs: `begin_index`, `rebuild_workspace_layer`, one or more `replace_file`, `clear_resolutions`, `graph`, `resolve` calls, `replace_analysis`, `graph`, `commit`, in that order, and `commit` once (CL49) |
| `index_error_before_commit_writes_nothing` | Unit | On the seeded `acme()`, `run_index` with an invalid configuration returns `IndexError::Problems`, and `counts()` and `meta().indexed_at` are those from before (CL50) |
| `index_error_in_stage_two_rolls_back` | Unit | On a store whose `replace_analysis` fails, `run_index` returns `IndexError::Store`, and `counts()` is as before the call, with no new `indexed_at` (CL50) |
| `index_unknown_project_is_an_error_and_writes_nothing` | Unit | On the seeded `acme()`, `run_index` with `IndexOptions { force: false, project: Some("nope") }` returns `IndexError::UnknownProject`, whose text is `no project named "nope": projects are "shared-api", "billing-api", "ledger-api", "web-app"` (project ids in configuration order); `counts()` and `meta().indexed_at` are those from before (CL55) |
| `index_summary_merges_code_and_layer` | Unit | On Acme into an empty `MemoryStore`: `files_read == 21`, `files_skipped == 0`, `nodes == 178`, `edges == 287`, `failed_files` empty, and `warnings` holds `StackNamedAfterFolder` and `HttpCallWithoutLink`, in that order (CL52) |
| `index_force_passes_no_known_files` | Unit | With `force: true` on the indexed fixture, stage 1 receives an empty `known` and reads all 21 files (CL49) |
| `impact_several_nodes_without_tests_is_a_usage_error_through_run` | Binary | `impact a b` exits `2`, and standard error holds `impact takes one node; several nodes or --file need --tests` (CL53) |
| `impact_tests_lists_pytest_ids` | Binary | `impact billing-api:billing.routes.invoices.get_invoice --tests` prints `tests/test_api.py::test_get_invoice` |
| `json_flag_prints_no_text` | Binary | `deps --json`: standard output parses as JSON and does not hold the text line `billing-api -> shared-api` (CL39) |
| [`closed_pipe_exits_quietly`](../ground-rules/output-streams.md) | Binary | `files` piped into a reader that closes at once: exit code `0`, and no panic text (CL37) |
| [`query_before_index_says_to_index`](../ground-rules/exit-codes.md) | Binary | Exit code `1`, and `workbench index` in the message ([X3](../ground-rules/exit-codes.md), CL35) |
| [`invalid_configuration_exits_1_and_lists_every_problem`](../ground-rules/exit-codes.md) | Binary | Exit code `1`, and both problems on standard error ([X3](../ground-rules/exit-codes.md), CL33) |
| [`no_workspace_exits_1_and_names_the_flag`](../configuration/workspace-location.md) | Binary | Exit code `1`, and the message holds `--workspace` (CL32) |
| [`queries_cannot_write`](../ground-rules/read-only-queries.md) | Binary | After running the twelve UTCP templates on the indexed fixture, the store file's content hash is unchanged ([X1](../ground-rules/read-only-queries.md), CL34) |
| [`second_index_exits_1_while_one_runs`](../ground-rules/one-index-at-a-time.md) | Binary | A second `index` exits `1` ([X5](../ground-rules/one-index-at-a-time.md), CL35) |
| `wrong_format_message_has_the_remedy` | Binary | With `format_version` set to `1`: standard error is exactly `store was written by another version: run "workbench index --force"` and a newline (CL35) |
| `index_running_message_has_the_remedy` | Binary | While one `index` runs, a second exits `1` with standard error exactly `an index is already running: wait for it to finish; queries still answer from the last graph` and a newline (CL35) |
| `unknown_node_message_is_exact` | Binary | `node shared-api:shared_api.models.Nope` exits `1`, standard error is `no node matches "shared-api:shared_api.models.Nope"` and a newline (CL36) |
| `ambiguous_node_message_is_exact` | Binary | `node billing-api:api` exits `1`; the first line of standard error is `2 nodes match: use a scope or an id to pick one`, followed by two location lines (CL36) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| What `-v` adds to messages, for commands other than `check` | [command-tree](./command-tree.md) help text |
| Is standard output empty on every failure? | CL35, [json-output](./json-output.md) |
| Does `index` stream its progress to standard error while it runs, or print only the summary at the end? `Output` as drafted is buffered | CL35, long runs on large workspaces |
