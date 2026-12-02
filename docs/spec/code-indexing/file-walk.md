# Feature: File walk

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I10`
Depends on: none

## Objective

Before any file is read, `index` lists the files of each project. The walk returns every file below the project's root that a project means to keep, as sorted paths relative to the root. What it skips is ground rule [X4](../ground-rules/file-selection-and-failures.md): the project's own `.gitignore` files (no global gitignore, no `.git/info/exclude`, no `.ignore`, no `.gitignore` above the project root), the four fixed folders at any depth, and the project's `exclude` patterns. This feature fixes everything else about the list: its order, its paths, symbolic links, bad patterns, and which listed files a parser takes. When it is done, the walk of a project returns the same sorted list on every run and never loops.

## Interface

The `Files` port and its error `FilesError`, including `FilesError::Pattern`, are defined by `workspace-indexing` ([index-workspace-layer](../workspace-indexing/index-workspace-layer.md)). This feature implements `walk` for the disk.

```rust
// the port, for reference
fn walk(&self, root: &Path, exclude: &[String]) -> Result<Vec<RelPath>, FilesError>;

// src/adapters/driven/fs/walk.rs
impl Files for DiskFiles { fn walk(&self, root: &Path, exclude: &[String]) -> Result<Vec<RelPath>, FilesError>; /* ... */ }
```

`exclude` holds the project's `exclude` patterns from the configuration ([project-list](../configuration/project-list.md)), as glob patterns matched against paths relative to the project root.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| PW1 | `walk` returns every file below `root` that X4 does not skip, as `RelPath` values relative to `root`, with `/` as separator, sorted by `RelPath`'s order | Indexer |
| PW2 | Symbolic links are not followed. A link that points back into its own folder does not make the walk loop | Indexer |
| PW3 | An `exclude` pattern that is not a valid glob gives `FilesError::Pattern` naming the pattern, and the walk returns no list | Indexer |
| PW4 | A listed file is read only when a parser claims its extension. A file no parser claims gets no node and no record, unless it is a binary's entry file, which keeps the `File` node and `GrammarUnavailable` record of the workspace layer | Indexer |

## Behaviour

- In `billing-api`, the walk returns `Dockerfile`, `docker-compose.yml`, `src/billing/__init__.py`, ..., `tests/test_services.py`, sorted. Only the `.py` files are read (PW4, [PP7](./python-parser.md)).
- `web-app/projects/admin/src/main.ts` is claimed by no parser in Release 1. It is a binary's entry, so it keeps its `File` node and `GrammarUnavailable` record ([F4](../graph-model/file-records.md)).
- With `exclude: ["**/*_pb2.py"]`, `a/b_pb2.py` is not listed and `a/b.py` is.
- `exclude: ["[a-"]` gives `FilesError::Pattern { pattern: "[a-", .. }`.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| An invalid `exclude` pattern | `FilesError::Pattern { pattern, message }`, printed as `invalid exclude pattern "<pattern>": <message>` (the `FilesError` type is workspace-indexing's; this is the text `index` prints for it) | `1`, through `index` ([exit-codes](../ground-rules/exit-codes.md)) |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_pw1_result_is_sorted_and_relative` | Unit | A temp folder with `pkg/b.py` and `a.py` gives `["a.py", "pkg/b.py"]` |
| `rule_pw2_link_into_its_own_folder_does_not_loop` | Unit | A folder holding a link to itself: the walk ends and lists each real file once |
| `rule_pw3_invalid_exclude_pattern_is_an_error` | Unit | `FilesError::Pattern` naming `[a-` |
| `rule_pw4_unclaimed_file_gets_no_record` | Unit | `README.md` beside `a.py` gives no node and no record; `a.py` gets both |
| `rule_pw4_unclaimed_entry_keeps_its_file_node` | Unit | A binary entry `main.ts` keeps its `File` node and `GrammarUnavailable` record |
| `rule_pw_invalid_pattern_text` | Unit | The pattern `[` gives `FilesError::Pattern` whose text starts `invalid exclude pattern "[": ` |

The X4 tests (`gitignored_file_is_skipped`, `fixed_folders_are_skipped`, `nested_gitignore_is_honoured`, `x4_skips_fixed_folder_at_any_depth`, `x4_reads_gitignore_outside_a_git_repo`, `x4_ignores_global_gitignore`, `x4_ignores_git_info_exclude`, `x4_ignores_parent_gitignore`, `x4_ignores_dot_ignore`, `exclude_pattern_is_skipped`) are owned by [file-selection-and-failures](../ground-rules/file-selection-and-failures.md) and run against this walk.

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| The text of `FilesError::Pattern::message`, and the message `index` prints for it, are not given | `rule_pw3_invalid_exclude_pattern_is_an_error` beyond the pattern |
