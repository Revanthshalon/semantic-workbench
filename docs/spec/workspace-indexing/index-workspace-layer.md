# Feature: Index the workspace layer

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `U2` (the workspace layer of `index`), `W1` to `W9`, `W13`
Depends on: [workspace-layer](./workspace-layer.md), [project-checkouts](./project-checkouts.md)

## Objective

This feature is the use case that turns a workspace on disk into a stored workspace layer. It defines the `Files` port, through which every file is read, and `IndexWorkspace`, which loads the configuration, reads every manifest, compose file, Dockerfile, entry file and checkout, probes the entry files, builds the layer, validates it and writes it through the writer it is given. It opens no writer and commits none: `command-line` begins the index, runs this feature and then the code stages, and commits once ([command-line/wiring](../command-line/wiring.md)). A broken rule or an invalid graph stops it before it writes anything; a warning never does. Docker and `git` are never run. When it is done, running it on a writer over an empty `MemoryStore` for the Acme Shop fixture, then committing that writer, stores 27 nodes and 54 edges, its one warning and four checkouts, and running it again changes nothing.

## Interface

```rust
// src/ports/outbound/files.rs

/// Reading the files of the workspace.
pub trait Files {
    fn read(&self, path: &Path) -> Result<Vec<u8>, FilesError>;
    fn exists(&self, path: &Path) -> bool;
    /// Size and modification time, reading no content.
    fn stat(&self, path: &Path) -> Result<FileStat, FilesError>;
    /// The entries of a folder.
    fn list(&self, dir: &Path) -> Result<Vec<PathBuf>, FilesError>;
    /// Every file below `root` that `.gitignore`, the fixed skips and `exclude` leave in.
    /// Defined here; implemented by [file-walk](../code-indexing/file-walk.md).
    fn walk(&self, root: &Path, exclude: &[String]) -> Result<Vec<RelPath>, FilesError>;
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct FileStat { pub size: u64, pub mtime: i64 }   // mtime in nanoseconds since 1970 UTC

#[derive(Debug, Clone, PartialEq, Eq)]   // and `Display`, `Error`: text under Errors
pub enum FilesError {
    NotFound { path: PathBuf },
    Io { path: PathBuf, message: String },
    /// An `exclude` pattern that is not a valid glob. Raised by `walk`.
    Pattern { pattern: String, message: String },
}
```

```rust
// src/adapters/driven/fs/files.rs
/// The `Files` port on the real disk.
#[derive(Debug, Clone, Copy, Default)]
pub struct DiskFiles;
```

```rust
// src/use_cases/index/mod.rs

/// What the workspace layer's part of an index gives back, for the stages that follow.
#[derive(Debug, Clone, PartialEq)]
pub struct WorkspaceIndexed {
    pub config: Config,                      // validated; its `projects` are stage 1's `projects`
    pub warnings: Vec<Warning>,              // the layer's warnings, as written
    pub entry_files: BTreeSet<NodeId>,       // the targets of the layer's `EntryPoint` edges
    pub services: Vec<ServiceProgram>,       // for stage 2 ([command-matching](../code-indexing/command-matching.md))
    pub import_names: ImportNames,           // from the manifests ([cross-project-imports](../code-indexing/cross-project-imports.md))
}

#[derive(Debug)]   // and `Display`, `Error`: text under Errors
pub enum IndexError {
    /// The configuration could not be loaded, or broke a rule `validate` checks.
    Config(ConfigError),
    /// A rule from `CF11`, `CF14` to `CF19`, or `CF26` (WV7), is broken.
    Problems(Vec<ConfigProblem>),
    /// A `pyproject.toml` is not valid TOML. `path` is from the workspace root.
    Manifest { path: RelPath, error: ManifestError },
    /// A compose file is not valid YAML.
    Compose(ComposeError),
    /// A file cannot be read, other than a missing entry (CF19) or a missing Dockerfile (WE8).
    Files(FilesError),
    /// The built layer breaks a Graph rule.
    Invalid(Vec<RuleViolation>),
    /// `index --project <id>` names no configured project. Raised by `run_index` ([CL55](../command-line/wiring.md#rules)), not by `run`.
    UnknownProject { id: ProjectId, known: Vec<ProjectId> },
    Domain(DomainError),
    Store(StoreError),
}

pub struct IndexWorkspace<F: Files, G: Git> {
    pub files: F, pub git: G,
    pub probes: Vec<Box<dyn ProbeFramework>>,
}
impl<F: Files, G: Git> IndexWorkspace<F, G> {
    /// Loads the configuration, builds and validates the layer, and writes it with
    /// `writer.rebuild_workspace_layer`. It never calls `begin_index` or `commit`.
    pub fn run<W: IndexWriter>(&self, writer: &mut W, root: &WorkspaceRoot) -> Result<WorkspaceIndexed, IndexError>;
}
```

`run` takes no `IndexOptions`. It returns `entry_files` itself, built from the layer's `EntryPoint` edges, so no caller derives them ([PI10](../code-indexing/incremental-indexing.md)). `IndexOptions` and `IndexSummary` belong to [command-line/wiring](../command-line/wiring.md#interface), which merges this feature's results with the code stages'.

`WorkspaceRoot`, `ConfigError` and loading are defined by `configuration` ([workspace-location](../configuration/workspace-location.md), [loading](../configuration/loading.md)). `IndexWriter`, `rebuild_workspace_layer`, `FileRef` and `StoreError` are defined by `storage` ([store-port](../storage/store-port.md), [index-transaction](../storage/index-transaction.md)). `RuleViolation` and `Graph::validate` are in [graph-validation](../graph-model/graph-validation.md).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WX1 | `run` does, in order: load the configuration; read each Python project's manifest; find and read each stack's compose files; read the Dockerfile of each built service; check and read each binary's entry file, and probe it when its content hash changed since the last index, whose records `run` reads from `writer.graph()` ([WB7](./binary-frameworks.md#rules)); read each project's checkout; build the layer; run `Graph::validate`; then `writer.rebuild_workspace_layer` | Command |
| WX2 | A `ConfigError`, a `ConfigProblem`, a `ManifestError`, a `ComposeError`, a `FilesError` or a `RuleViolation` stops `run` before `rebuild_workspace_layer`, so `run` has written nothing. The caller drops the writer, and the store keeps the previous graph ([CL50](../command-line/wiring.md)) | Command |
| WX3 | A warning never stops `run`. Every warning of the layer is stored and returned in `IndexSummary::warnings` | Command |
| WX4 | Every file is read through the `Files` port, and `.git` through the `Git` port. `run` starts no program: Docker and `git` are never called | Command |
| WX5 | Each key in a stack's `skipped_keys` gives one log line, `skipped "<key>" in stack "<stack>": it is not followed`. Each network name taken from the configuration over a name the files state gives one log line, the one of [WN2](./networks.md#errors). Log lines go to standard error and are shown with `-v` ([output-streams](../ground-rules/output-streams.md)) | Command |
| WX6 | Running `run` on an unchanged workspace again gives the same nodes, with the same ids, and the same edges | Command |
| WX7 | Every run replaces the whole workspace layer: a node, edge or entry file record that the inputs no longer give is gone after it. The stored warnings are replaced too ([A3](../graph-model/warnings-and-checkouts.md#rules)) | Command |
| WX8 | Every index writes one checkout per project, read by the `Git` port ([P4](../graph-model/warnings-and-checkouts.md#rules)) | Command |
| WX9 | `WorkspaceIndexed::entry_files` is exactly the set of target ids of the `EntryPoint` edges of the layer `run` wrote: five for Acme Shop | Command |

## Behaviour

**Acme Shop.** `run` on the temporary copy that `fixtures::acme_checkout()` makes of `tests/fixtures/acme/` ([ground-rules](../ground-rules/README.md#testing-strategy)), with a writer from `begin_index(false)` on an empty store, loads the configuration, reads billing's, ledger's and shared-api's `pyproject.toml` (`web-app` is TypeScript, so none), finds `docker-compose.yml` at the workspace root and in `../billing-api` and `../ledger-api`, reads `../billing-api/Dockerfile` and `../ledger-api/Dockerfile`, reads the five entry files and probes the four Python ones, and reads four checkouts. The layer has 27 nodes and 54 edges and passes `validate`. After the test commits the writer, `counts()` gives 27 nodes and 54 edges, `warnings()` gives the one `StackNamedAfterFolder`, and `checkouts()` gives four rows, each with branch `main`. One log line, `network "backbone" of stack "ledger" takes the name "acme-backbone" from the configuration`, says ledger's network `backbone` took its name from the configuration (WX5).

**A broken rule.** With ledger's `consumer` entry removed from disk, `run` returns `IndexError::Problems` with one `CF19` problem, and the writer has received no write, and after the test drops it the store still holds the previous graph (WX2). The command line exits with `1` ([exit-codes](../ground-rules/exit-codes.md)).

**Removing a link.** Deleting ledger's subscribe link and indexing again leaves no `Subscribes` edge. The `Topic` remains, because billing still publishes to it (WX7).

**Together with the code.** `command-line` passes the same writer to `run`, then to the code stages, then commits ([command-line/wiring](../command-line/wiring.md), [analysis-pipeline](../code-indexing/analysis-pipeline.md)). This feature owns only the workspace layer's part of the index.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The configuration cannot be loaded, or breaks a rule `validate` checks | `IndexError::Config(ConfigError)` | `1` |
| A rule that needs the files is broken | `IndexError::Problems(Vec<ConfigProblem>)` | `1` |
| A `pyproject.toml` is not valid TOML | `IndexError::Manifest { path, error }` | `1` |
| A compose file is not valid YAML | `IndexError::Compose(ComposeError)` | `1` |
| The built layer breaks a Graph rule | `IndexError::Invalid(Vec<RuleViolation>)` | `1` |
| Another index is running | Raised by `begin_index`, which `command-line` calls before `run` ([one-index-at-a-time](../ground-rules/one-index-at-a-time.md)); `run` returns `IndexError::Store` only for a failed write | `1` |
| A file cannot be read, other than a missing entry or Dockerfile | `IndexError::Files(FilesError)` | `1` |
| `index --project` names no configured project | `IndexError::UnknownProject { id, known }`, raised by `run_index` ([CL55](../command-line/wiring.md#rules)) | `1` |

Texts. The command line prints an error on standard error ([exit-codes](../ground-rules/exit-codes.md)).

| Error | Text |
|---|---|
| `IndexError::Config(error)` | the text of the `ConfigError` ([config-errors](../configuration/config-errors.md)) |
| `IndexError::Problems(problems)` | each problem's text, `<field>: <message> (<rule id>)`, one per line, in order, joined by `\n` |
| `IndexError::Manifest { path, error }` | `cannot read "<path>": <error text>`, with `<path>` from the workspace root and the error text of [pyproject-manifest](./pyproject-manifest.md#errors) |
| `IndexError::Compose(error)` | the text of the `ComposeError` ([compose-files](./compose-files.md#errors)) |
| `IndexError::Files(error)` | the text of the `FilesError`, below |
| `IndexError::Invalid(violations)` | one line per violation, `rule <rule id>: <message>`, joined by `\n` |
| `IndexError::UnknownProject { id, known }` | `no project named "<id>"`, a colon, and `projects are ` followed by every id of `known` in double quotes, joined by `, ` |
| `IndexError::Domain(error)` | the text of the `DomainError` |
| `IndexError::Store(error)` | the text of the `StoreError` ([store-port](../storage/store-port.md)) |
| `FilesError::NotFound { path }` | `"<path>" does not exist` |
| `FilesError::Io { path, message }` | `cannot access "<path>": <message>` |
| `FilesError::Pattern { pattern, message }` | `invalid exclude pattern "<pattern>": <message>` |

A broken rule is reported as its problems, not as `Config`: for example `IndexError::Problems` with one `CF19` problem prints `projects[2].binaries[1].entry: entry file "src/ledger/consumer.py" does not exist in project "ledger-api" (CF19)`.
## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `acme_indexes_into_the_store` | Store | On a copy from `fixtures::acme_checkout()`, after `run` on a writer from `begin_index(false)` and `commit`, `counts()` gives 27 nodes and 54 edges. Like every Store test, it runs on `MemoryStore` and on SQLite; [workspace-layer in storage](../storage/workspace-layer.md) also has `workspace_layer_writes_27_and_54` |
| `acme_warning_is_stored` | Store | `warnings()` gives one `StackNamedAfterFolder` |
| `rule_wx2_invalid_configuration_writes_nothing` | Store | On the seeded `acme()` and a `fixtures::acme_checkout()` copy with ledger's `src/ledger/consumer.py` deleted, `run` returns `IndexError::Problems` that prints exactly `projects[2].binaries[1].entry: entry file "src/ledger/consumer.py" does not exist in project "ledger-api" (CF19)`, and after the writer is dropped the store still holds the previous graph |
| `rule_wx2_broken_compose_file_writes_nothing` | Store | On a `fixtures::acme_checkout()` copy with billing's compose file made invalid YAML, `run` returns `IndexError::Compose`, whose text starts with `"../billing-api/docker-compose.yml" is not a valid compose file: `, and after the writer is dropped the store is unchanged |
| `rule_wx4_nothing_is_run` | Store | With `Files` and `Git` stubs that record every call, `run` on Acme completes and reads only through them |
| `rule_wx5_skipped_compose_key_is_logged` | Store | On a `fixtures::acme_checkout()` copy where a compose file gains `include:`, one log line, exactly `skipped "include" in stack "billing-api": it is not followed` |
| `index_error_text` | Unit | `Manifest { path: "../billing-api/pyproject.toml", error: Syntax { message: "bad" } }` prints exactly `cannot read "../billing-api/pyproject.toml": not valid TOML: bad`; `Problems` of two problems prints their two lines joined by `\n`; `Invalid` of one violation with rule `E5` and message `m` prints `rule E5: m` |
| `files_error_text` | Unit | `NotFound { path: "a/b" }` prints `"a/b" does not exist`; `Io { path: "a/b", message: "denied" }` prints `cannot access "a/b": denied`; `Pattern { pattern: "[", message: "unclosed" }` prints `invalid exclude pattern "[": unclosed` |
| `rule_wx6_indexing_twice_changes_nothing` | Store | On a `fixtures::acme_checkout()` copy, `run` and `commit`, then `run` and `commit` again on a new writer: the node ids and the edges are the same |
| `rule_wx7_removing_a_link_removes_its_edge` | Store | After deleting ledger's link and running again with a new writer, then `commit`: no `Subscribes` edge, and the `Topic` remains |
| `rule_wx8_checkouts_are_stored_per_project` | Store | On a copy from `fixtures::acme_checkout()`: four rows, one per project, each with branch `main` and a commit that is 40 hexadecimal characters; the commit ids are the ones the helper made, which differ from the made-up ones of `examples/acme-shop/out/workspace.json` |
| `rule_wx9_entry_files_are_the_entrypoint_targets` | Store | On Acme, `entry_files` holds five ids, equal to the targets of the five `EntryPoint` edges of `acme_workspace_layer()` |
| `disk_files_reads_and_stats` | Unit | In a temporary folder, `read` gives the bytes and `stat` the size of a written file |
| `disk_files_lists_a_folder` | Unit | `list` gives the entries of a folder |
| `disk_files_missing_file_is_not_found` | Unit | `read` of a missing path gives `FilesError::NotFound` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Stages 1 and 2: parsing code and analysing it | [analysis-pipeline](../code-indexing/analysis-pipeline.md) | This module parses no code |
| `begin_index`, the order of the stages, `commit` and the merged `IndexSummary` | [command-line/wiring](../command-line/wiring.md) | This feature writes the layer through a writer it is given |
| `walk`'s implementation | [file-walk](../code-indexing/file-walk.md) | It selects source files |
| The `workbench index` command, its flags and its output | `command-line` | This feature is the use case |

## Open questions

| Question | Blocks |
|---|---|
| Is a missing compose file named in the configuration an `IndexError`, and which? | WX1 |
