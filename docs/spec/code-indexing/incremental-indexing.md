# Feature: Incremental indexing

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I2`, `I3`, `I4`
Depends on: [python-parser](./python-parser.md), [file-walk](./file-walk.md)

## Objective

An index reads a file only when it may have changed. This feature owns the one function that decides whether a recorded file has changed, `check_file`, with the racy-file rule that keeps a fast check from missing a save. It also owns which files an index reads, how `--force` and `--project` change that, and what happens to a file that is gone. `queries` reuses `check_file` for the freshness of every answer ([freshness](../queries/freshness.md)). When it is done, a workspace where nothing changed is indexed without reading a file, and a change to one file costs one read, plus one for each file that referred to something the change removed.

## Interface

```rust
// src/use_cases/file_change.rs
pub const RACY_WINDOW_NS: i64 = 2_000_000_000;

pub enum FileChange {
    Unchanged,                                                     // stat trusted and equal: nothing read
    Touched { stat: FileStat },                                    // same hash, new stat: refresh the record
    Changed { stat: FileStat, bytes: Vec<u8>, hash: ContentHash }, // the bytes, so they are not read twice
    Gone,
}

/// `indexed_at` is `meta`'s, in nanoseconds since 1970 UTC.
pub fn check_file<F: Files>(files: &F, path: &Path, record: &FileRecord, indexed_at: i64, force: bool)
    -> Result<FileChange, FilesError>;

// src/use_cases/index/code.rs
pub struct IndexCode<F, P> { /* files, parsers by extension */ }
impl<F: Files, P: LanguageParser> IndexCode<F, P> {
    pub async fn run<W: IndexWriter>(&self, writer: &mut W, projects: &[Project], known: &[FileRecord],
        names: &ImportNames, options: &IndexOptions) -> Result<CodeSummary, IndexError>;
}
pub struct IndexOptions { pub force: bool, pub project: Option<ProjectId> }
pub struct CodeSummary { pub files_read: u64, pub files_skipped: u64, pub failed_files: Vec<FileRef> }
```

`FileStat` and `Files` are `workspace-indexing`'s port types. `IndexWriter` is the store's write side ([index-transaction](../storage/index-transaction.md)). `ImportNames` is defined in [cross-project-imports](./cross-project-imports.md).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| PI1 | `check_file` stats the file first. A file that is gone gives `Gone`. A size or mtime that differs from the record goes to hashing | Indexer |
| PI2 | A size and mtime equal to the record give `Unchanged` without reading the file, unless the file is racy: its recorded mtime is not at least `RACY_WINDOW_NS` (2 seconds) older than `indexed_at`. A racy file goes to hashing | Indexer |
| PI3 | Hashing reads the bytes once. A hash equal to the record gives `Touched` with the new stat. A different hash gives `Changed` with the stat, the bytes and the hash. With `force`, the stat steps are skipped and the file is always hashed | Indexer |
| PI4 | `check_file` writes nothing. `index` writes the new size and mtime of a `Touched` file into its record and keeps its nodes; a query writes nothing | Indexer |
| PI5 | `index` parses a file when it has no record, when `check_file` gives `Changed`, when its record is `GrammarUnavailable` ([F4](../graph-model/file-records.md)), when `--force` is given, or when replacing or removing another file returned it. A file returned by a replacement is parsed again once in the same run | Indexer |
| PI6 | A `Changed` file is parsed from the bytes `check_file` returned; it is not read a second time | Indexer |
| PI7 | A record whose file is gone, or newly excluded, is removed with its nodes ([replacing-a-file](../storage/replacing-a-file.md)) | Indexer |
| PI8 | With `--project <id>`, only that project's files are walked and checked. The other projects' files, nodes and records are left as they are | Indexer |
| PI9 | An index of a workspace where nothing changed reads no file, parses no file and leaves the graph equal | Indexer |

## Behaviour

**The racy-file rule, by example.** On a disk that keeps whole seconds:

| Time | What happens | `services.py` on disk | Its record |
|---|---|---|---|
| 10:00:00.2 | You save `services.py` | 1,200 bytes, mtime 10:00:00, hash A | none |
| 10:00:00.5 | `index` starts, so `indexed_at` is 10:00:00.5. It hashes the file | the same | 1,200 bytes, mtime 10:00:00, hash A |
| 10:00:00.8 | You change `<` to `>` and save | 1,200 bytes, mtime 10:00:00, hash B | the same |
| 10:20:00 | You run `workbench impact process` | the same | the same |

The recorded mtime 10:00:00 is not 2 seconds older than `indexed_at` 10:00:00.5, so the file is racy. It is hashed, hash B differs, and the answer reports one changed file; the next `index` parses it. After a later index at 10:25 the stat is trusted again. A file system clock that runs behind the machine's defeats the rule; `--force` is the way out.

**Replacing a file.** A `Changed` file is replaced as [replacing-a-file](../storage/replacing-a-file.md) sets out: its nodes and what hangs from them go, the new parse goes in, and every file whose edge now ends at a node that is gone is parsed again in the same run, so each lost edge becomes an unresolved reference.

**`--force`.** The store is emptied and created again ([format-version](../storage/format-version.md)), and every file is parsed.

**After reading.** Once every file is in, every unresolved reference is tried by 2a, then stage 2 runs in full ([analysis-pipeline](./analysis-pipeline.md)).

**A failure.** A file that fails to parse is listed in `failed_files` and does not stop the run ([X10](../ground-rules/file-selection-and-failures.md)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A file cannot be stat'ed or read for a reason other than being gone | `FilesError`, through `IndexError` | `1` ([exit-codes](../ground-rules/exit-codes.md)) |
| A file fails to parse | Not an error: listed in `failed_files` | `0` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_pi1_gone_file_is_gone` | Unit | A deleted file gives `Gone` |
| `rule_pi2_unchanged_stat_is_not_read` | Unit | Equal size and mtime, mtime 10 s before `indexed_at`: a counting `Files` sees no `read`, result `Unchanged` |
| `rule_pi2_racy_file_is_hashed_again` | Unit | Equal size and mtime, mtime 1 s before `indexed_at`, new bytes: `Changed` |
| `rule_pi3_touched_file_is_not_parsed` | Unit | A newer mtime and the same bytes: `Touched`; after `index`, no parse and the record holds the new mtime |
| `rule_pi3_force_skips_the_stat` | Unit | With `force`, equal stat, same bytes: the file is read and hashed |
| `rule_pi4_check_writes_nothing` | Unit | `check_file` on a `Touched` file leaves the store unchanged |
| `rule_pi5_unchanged_file_is_skipped` | Unit | The parser is called once over two runs |
| `rule_pi5_changed_file_is_read_again` | Unit | Changed bytes: the parser is called twice over two runs |
| `rule_pi5_force_reads_everything` | Unit | With `--force` and no change: the parser is called twice |
| `rule_pi5_grammar_unavailable_is_read_again` | Unit | A `GrammarUnavailable` record with an unchanged hash: the parser is called |
| `rule_pi5_dependent_file_is_read_again_when_its_target_goes` | Unit | Renaming a class in `a.py` makes `b.py`, which called it, be parsed again, once |
| `rule_pi5_reference_resolves_once_its_target_arrives` | Unit | `b.py` indexed before `a.py`: after the run the edge exists and the reference is gone |
| `rule_pi6_changed_bytes_are_read_once` | Unit | A counting `Files` sees one `read` for a changed file |
| `rule_pi7_deleted_file_is_removed` | Unit | Its record and nodes are gone |
| `rule_pi8_project_option_limits_the_run` | Unit | Files of the other project are not walked |
| `rule_pi9_indexing_twice_changes_nothing` | Store | Acme Shop indexed twice: equal graphs, and the second run reads no file |
| `failed_parse_does_not_stop_the_run` | Unit | One file gives `ParseError`: the run returns `Ok`, the file is in `failed_files` (X10's own test is `failed_parse_is_recorded_and_the_run_succeeds`) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Keeping the graph current with a file watcher (`X9`) | Later | Not designed |

## Open questions

| Question | Blocks |
|---|---|
| Is a file that is newly excluded by `exclude` or `.gitignore` removed only when its project is walked, or also under `--project` for another project? | `rule_pi7_deleted_file_is_removed` for excluded files |
