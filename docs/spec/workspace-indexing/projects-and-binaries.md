# Feature: Projects and binaries

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `W1`
Depends on: [binary-frameworks](./binary-frameworks.md), [compose-files](./compose-files.md)

## Objective

The workspace layer starts with the workspace itself, each project the configuration lists, and each binary it declares. A binary starts at its entry file, so this feature also gives each entry file a `File` node and a file record, even when its language is not parsed yet, so that `EntryPoint` has a target. It checks the two configuration rules that need those files on disk: an entry must exist, and must not be excluded. When it is done, Acme Shop has one workspace node, four projects, five binaries, five entry files with five records, and five `EntryPoint` edges.

## Interface

```rust
// src/use_cases/index/workspace_layer.rs (part of build_workspace_layer's input)

/// What the use case read of one binary's entry file.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct EntryFile {
    pub project: ProjectId,
    pub path: RelPath,          // the configured `entry`, from the project
    pub text: String,           // read once; also given to the probe
    pub stat: FileStat,         // size and mtime, from the `Files` port
}

/// CF17 and CF19 for every binary. `existing` holds the entries found on disk.
pub fn check_entries(config: &Config, existing: &BTreeSet<(ProjectId, RelPath)>) -> Vec<ConfigProblem>;
```

`FileStat` is defined in [index-workspace-layer](./index-workspace-layer.md). `ProjectData`, `BinaryData` and the `File` kind's data are defined in [node-data](../graph-model/node-data.md) and [node-kinds](../graph-model/node-kinds.md); `FileRecord` and `ParseStatus` in [file-records](../graph-model/file-records.md).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WP1 | There is one `Workspace` node, built by `Node::workspace` with the name of the workspace root's folder | Indexer |
| WP2 | Each configured project gives one `Project` node: `Declared`, in the `Workspace` scope, with its id as name and qualified name, and the configured `language` as its data | Indexer |
| WP3 | Each configured binary gives one `Binary` node through `Node::binary`, in its project's scope, with its name as name and qualified name, and the data of [WB8](./binary-frameworks.md#rules) | Indexer |
| WP4 | Each distinct entry of a project gives one `File` node: `Parsed` from the entry, with the whole span of its text ([WC11](./compose-files.md#rules)) and `ParsedFrom::Source` of the language its extension shows, in the project's scope, with the last segment of the path as name, the path as qualified name, ordinal `0`, and no doc | Indexer |
| WP5 | Each such `File` node has a file record in `WorkspaceLayer::files` ([workspace-layer in storage](../storage/workspace-layer.md)), one per entry, five for Acme: its project and path, the `ContentHash` of its bytes, its size and modification time, the language its extension shows, and status `GrammarUnavailable` until `code-indexing` parses the file. `code-indexing` then replaces the node and the record; its record replaces the Python ones | Indexer |
| WP7 | An entry `File` node belongs to the workspace layer: a rebuild deletes the ones no binary names any more | Indexer |
| WP6 | Each binary gives one `EntryPoint` edge from the binary to its entry's `File` node, with `Declared` | Indexer |
| CF17 | No `exclude` pattern of a project matches one of its binaries' `entry`. A pattern is a glob relative to the project, where `**` matches any number of folders, matched as [file-walk](../code-indexing/file-walk.md) matches it. One that matches gives a `ConfigProblem` with `ConfigRule::Cf17` | Indexer |
| CF19 | Every binary's `entry` file exists. One that does not gives a `ConfigProblem` with `ConfigRule::Cf19` | Indexer |

CF17 and CF19 are the configuration guide's rules 17 and 19, checked here because they need the files on disk. The tests of WP1 to WP7 run through `build_workspace_layer` ([workspace-layer](./workspace-layer.md)). [E9](../graph-model/graph-validation.md#edge-rules) and [F1](../graph-model/file-records.md#rules) hold for what this feature gives.

## Behaviour

**Acme Shop.** The workspace root's folder is `workspace`, so the root is `Workspace` `workspace`, id `cf04ba99fe901113`. Projects: `shared-api` (`189316d1b5c4fe84`), `billing-api` (`4df6a64e2a4a7034`), `ledger-api` (`539630d30abf2407`), `web-app` (`c6efaec5439c6eb6`), each with its language.

| Binary | Entry `File` node | Span | Language | File id |
|---|---|---|---|---|
| `api` of `billing-api` | `src/billing/api.py`, name `api.py` | 1:0 to 6:49 | Python | `490b14abc230906b` |
| `worker` of `billing-api` | `src/billing/worker.py` | 1:0 to 34:10 | Python | `efecff7698d9c906` |
| `api` of `ledger-api` | `src/ledger/api.py` | 1:0 to 16:7 | Python | `3ba86308bed32821` |
| `consumer` of `ledger-api` | `src/ledger/consumer.py` | 1:0 to 33:10 | Python | `b6edd93e26b5fbb6` |
| `admin` of `web-app` | `projects/admin/src/main.ts`, name `main.ts` | 1:0 to 4:35 | TypeScript | `11d84b299f4fc64d` |

Each has a record with `GrammarUnavailable`. `main.ts` is 155 bytes with the content hash `a2088a685fa36d76996bcf88a2ccfd5d368f7bd2781ab505be28a484bc3fd0fb`. TypeScript is not parsed in Release 1, so `main.ts` keeps this node and record after a full index. The four Python files are parsed by `code-indexing`, which replaces their nodes and records. Five `EntryPoint` edges, each `Declared`.

**A missing entry.** Ledger's `consumer` with `entry: src/ledger/missing.py` gives one `ConfigProblem` for `CF19`, and the index stops (CF19).

**An excluded entry.** Billing with `exclude: ["src/billing/worker.py"]` gives one `ConfigProblem` for `CF17`.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| An `exclude` pattern matches a binary's entry | `ConfigProblem { rule: ConfigRule::Cf17, .. }`, text below | `n/a` |
| A binary's entry file does not exist | `ConfigProblem { rule: ConfigRule::Cf19, .. }`, text below | `n/a` |

A problem prints as `<field>: <message> (<rule id>)`. `<i>`, `<j>` and `<k>` are indexes in the configuration: the project, the binary and the `exclude` pattern.

| Rule | Field | Message |
|---|---|---|
| CF17 | `projects[<i>].exclude[<k>]` | `pattern "<pattern>" excludes the entry "<entry>" of binary "<binary>": narrow the pattern` |
| CF19 | `projects[<i>].binaries[<j>].entry` | `entry file "<entry>" does not exist in project "<project>"` |

Each pair of a pattern and a binary entry it matches is one problem. For example, billing with `exclude: ["src/billing/worker.py"]` prints `projects[1].exclude[0]: pattern "src/billing/worker.py" excludes the entry "src/billing/worker.py" of binary "worker": narrow the pattern (CF17)`, and ledger's `consumer` with `entry: src/ledger/missing.py` prints `projects[2].binaries[1].entry: entry file "src/ledger/missing.py" does not exist in project "ledger-api" (CF19)`.
## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_wp1_workspace_node` | Unit | Through `build_workspace_layer`: one `Workspace` node, name `workspace`, id `cf04ba99fe901113` |
| `rule_wp2_project_nodes_carry_their_language` | Unit | Four `Project` nodes with the ids above; `web-app` has `TypeScript`, the others `Python` |
| `rule_wp3_binary_nodes` | Unit | Five `Binary` nodes, each in its project's scope |
| `rule_wp4_entry_files_get_a_node` | Unit | The five `File` nodes of the Acme table, with their spans and ids |
| `rule_wp5_entry_files_get_a_grammar_unavailable_record` | Unit | Five records with `GrammarUnavailable`; `main.ts` has size 155 and the content hash above |
| `rule_wp6_entry_point_edges` | Unit | Five `EntryPoint` edges, each `Declared`, each to a `File` of the binary's project |
| `rule_wp7_unnamed_entry_file_is_deleted_on_rebuild` | Store | After a rebuild where a binary has left the configuration, its entry `File` node and record are gone |
| `rule_cf17_excluded_entry` | Unit | One problem, `ConfigRule::Cf17`, printing exactly `projects[1].exclude[0]: pattern "src/billing/worker.py" excludes the entry "src/billing/worker.py" of binary "worker": narrow the pattern (CF17)` |
| `rule_cf19_missing_entry` | Unit | One problem, `ConfigRule::Cf19`, printing exactly `projects[2].binaries[1].entry: entry file "src/ledger/missing.py" does not exist in project "ledger-api" (CF19)` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Parsing TypeScript entry files | R2 | `main.ts` keeps `GrammarUnavailable` in Release 1 |
| Parsing the Python entry files and replacing their nodes and records | `code-indexing`, [incremental-indexing](../code-indexing/incremental-indexing.md) | This module parses no code |

## Open questions

| Question | Blocks |
|---|---|
| The language of an entry whose extension is neither `.py` nor `.ts`, such as `.pyw`, `.js` or none | WP4, WP5 |
