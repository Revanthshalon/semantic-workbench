# Feature: Index the workspace layer

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `U2` (the workspace layer of `index`), `W1` to `W9`, `W13`
Depends on: [workspace-layer](./workspace-layer.md), [project-checkouts](./project-checkouts.md)

## Objective

This feature is the use case that turns a workspace on disk into a stored workspace layer. It defines the `Files` port, through which every file is read, and `IndexWorkspace`, which loads the configuration, reads every manifest, compose file, Dockerfile, entry file and checkout, probes the entry files, builds the layer, validates it and writes it in one transaction. A broken rule or an invalid graph stops it before anything is written; a warning never does. Docker and `git` are never run. When it is done, indexing the Acme Shop fixture into a `MemoryStore` stores 27 nodes and 54 edges, its one warning and four checkouts, and indexing it again changes nothing.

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

#[derive(Debug, Clone, PartialEq, Eq)]   // and `Display`, `Error`: text open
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

#[derive(Debug, Clone, PartialEq, Eq, Default)]
pub struct IndexOptions { pub force: bool, pub project: Option<ProjectId> }

#[derive(Debug, Clone, PartialEq, Eq)]
/// The workspace layer's part of `run` leaves `files_read`, `files_skipped` and
/// `failed_files` at 0 and empty: it parses no file. `code-indexing` fills them.
pub struct IndexSummary {
    pub files_read: u64, pub files_skipped: u64,
    pub nodes: u64, pub edges: u64,
    pub warnings: Vec<Warning>,
    pub failed_files: Vec<FileRef>,
}

#[derive(Debug)]   // and `Display`, `Error`: text open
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
    Domain(DomainError),
    Store(StoreError),
}

pub struct IndexWorkspace<S: GraphStore, F: Files, G: Git> {
    pub store: S, pub files: F, pub git: G,
    pub probes: Vec<Box<dyn ProbeFramework>>,
}
impl<S: GraphStore, F: Files, G: Git> IndexWorkspace<S, F, G> {
    pub async fn run(&self, root: &WorkspaceRoot, options: IndexOptions) -> Result<IndexSummary, IndexError>;
}
```

`WorkspaceRoot`, `ConfigError` and loading are defined by `configuration` ([workspace-location](../configuration/workspace-location.md), [loading](../configuration/loading.md)). `GraphStore`, `begin_index`, `rebuild_workspace_layer`, `commit`, `FileRef` and `StoreError` are defined by `storage` ([store-port](../storage/store-port.md), [index-transaction](../storage/index-transaction.md)). `RuleViolation` and `Graph::validate` are in [graph-validation](../graph-model/graph-validation.md).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WX1 | `run` does, in order: load the configuration; read each Python project's manifest; find and read each stack's compose files; read the Dockerfile of each built service; check and read each binary's entry file, and probe it when its content hash changed since the last index ([WB7](./binary-frameworks.md#rules)); read each project's checkout; build the layer; run `Graph::validate`; then `begin_index`, `rebuild_workspace_layer` and `commit` | Command |
| WX2 | A `ConfigError`, a `ConfigProblem`, a `ManifestError`, a `ComposeError`, a `FilesError` or a `RuleViolation` stops `run` before `begin_index`, so the store keeps the previous graph | Command |
| WX3 | A warning never stops `run`. Every warning of the layer is stored and returned in `IndexSummary::warnings` | Command |
| WX4 | Every file is read through the `Files` port, and `.git` through the `Git` port. `run` starts no program: Docker and `git` are never called | Command |
| WX5 | Each key in a stack's `skipped_keys` gives one log line naming the key and the stack. Each network name taken from the configuration over a name the files state gives one log line. Log lines go to standard error and are shown with `-v` ([output-streams](../ground-rules/output-streams.md)) | Command |
| WX6 | Indexing an unchanged workspace again gives the same nodes, with the same ids, and the same edges | Command |
| WX7 | Every index replaces the whole workspace layer: a node, edge or entry file record that the inputs no longer give is gone after it. The stored warnings are replaced too ([A3](../graph-model/warnings-and-checkouts.md#rules)) | Command |
| WX8 | Every index writes one checkout per project, read by the `Git` port ([P4](../graph-model/warnings-and-checkouts.md#rules)) | Command |

## Behaviour

**Acme Shop.** `run` on `tests/fixtures/acme/` loads the configuration, reads billing's, ledger's and shared-api's `pyproject.toml` (`web-app` is TypeScript, so none), finds `docker-compose.yml` at the workspace root and in `../billing-api` and `../ledger-api`, reads `../billing-api/Dockerfile` and `../ledger-api/Dockerfile`, reads the five entry files and probes the four Python ones, and reads four checkouts. The layer has 27 nodes and 54 edges and passes `validate`. After `commit`, `counts()` gives 27 nodes and 54 edges, `warnings()` gives the one `StackNamedAfterFolder`, and `checkouts()` gives four rows, each with branch `main`. One log line says ledger's network `backbone` took its name `acme-backbone` from the configuration (WX5).

**A broken rule.** With ledger's `consumer` entry removed from disk, `run` returns `IndexError::Problems` with one `CF19` problem, and the store still holds the previous graph (WX2). The command line exits with `1` ([exit-codes](../ground-rules/exit-codes.md)).

**Removing a link.** Deleting ledger's subscribe link and indexing again leaves no `Subscribes` edge. The `Topic` remains, because billing still publishes to it (WX7).

**Together with the code.** When `code-indexing` is built, its stages run inside the same writer, after `rebuild_workspace_layer` and before `commit` ([analysis-pipeline](../code-indexing/analysis-pipeline.md)). This feature owns only the workspace layer's part of `run`.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The configuration cannot be loaded, or breaks a rule `validate` checks | `IndexError::Config(ConfigError)` | `1` |
| A rule that needs the files is broken | `IndexError::Problems(Vec<ConfigProblem>)` | `1` |
| A `pyproject.toml` is not valid TOML | `IndexError::Manifest { path, error }` | `1` |
| A compose file is not valid YAML | `IndexError::Compose(ComposeError)` | `1` |
| The built layer breaks a Graph rule | `IndexError::Invalid(Vec<RuleViolation>)` | `1` |
| Another index is running | `IndexError::Store(StoreError::IndexRunning)` ([one-index-at-a-time](../ground-rules/one-index-at-a-time.md)) | `1` |
| A file cannot be read, other than a missing entry or Dockerfile | `IndexError::Files(FilesError)` | `1` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `acme_indexes_into_the_store` | Store | `counts()` gives 27 nodes and 54 edges. Like every Store test, it runs on `MemoryStore` and on SQLite; [workspace-layer in storage](../storage/workspace-layer.md) also has `workspace_layer_writes_27_and_54` |
| `acme_warning_is_stored` | Store | `warnings()` gives one `StackNamedAfterFolder` |
| `rule_wx2_invalid_configuration_writes_nothing` | Store | With `CF19` broken, `run` returns `IndexError::Problems` and the store still holds the previous graph |
| `rule_wx2_broken_compose_file_writes_nothing` | Store | With billing's compose file made invalid YAML, `run` returns `IndexError::Compose` and the store is unchanged |
| `rule_wx4_nothing_is_run` | Store | With `Files` and `Git` stubs that record every call, `run` on Acme completes and reads only through them |
| `rule_wx5_skipped_compose_key_is_logged` | Store | A compose file with `include:` gives one log line naming `include` |
| `rule_wx6_indexing_twice_changes_nothing` | Store | The node ids and the edges are the same after a second run |
| `rule_wx7_removing_a_link_removes_its_edge` | Store | After deleting ledger's link and indexing again: no `Subscribes` edge, and the `Topic` remains |
| `rule_wx8_checkouts_are_stored_per_project` | Store | Four rows, each with the fixture's branch |
| `disk_files_reads_and_stats` | Unit | In a temporary folder, `read` gives the bytes and `stat` the size of a written file |
| `disk_files_lists_a_folder` | Unit | `list` gives the entries of a folder |
| `disk_files_missing_file_is_not_found` | Unit | `read` of a missing path gives `FilesError::NotFound` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Stages 1 and 2 of `run`: parsing code and analysing it | [analysis-pipeline](../code-indexing/analysis-pipeline.md) | This module parses no code |
| `walk`'s implementation | [file-walk](../code-indexing/file-walk.md) | It selects source files |
| The `workbench index` command, its flags and its output | `command-line` | This feature is the use case |

## Open questions

| Question | Blocks |
|---|---|
| What `force` changes for the workspace layer, which is rebuilt in full at every index anyway | `IndexOptions` |
| The text of each `IndexError` and `FilesError`, and of the log lines of WX5 | WX5, Errors |
| Is a missing compose file named in the configuration an `IndexError`, and which? | WX1 |
