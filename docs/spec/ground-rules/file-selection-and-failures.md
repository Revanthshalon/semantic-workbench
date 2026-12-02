# Feature: File selection and failures

Status: approved
Module: [`ground-rules`](./README.md)
Capabilities: `X4`, `X10`
Depends on: none

## Objective

`index` reads only the files a project means to keep: it skips what the project's own `.gitignore` files exclude, four fixed folders, and what a project's `exclude` patterns match. The walk is strict and repo-local: only files inside the project folder decide what is skipped, so the same files give the same graph on every machine. A file it does read but cannot parse does not stop the run: it is recorded as `Failed` and the rest of the workspace is indexed. When it is done, ignored files never reach the graph, and one bad file costs one `Failed` record and one warning, not the whole index.

## Interface

| Path | Rule |
|---|---|
| `.git`, `node_modules`, `.venv`, `.workbench` | Never read by `index`, at any depth inside a project, with or without a `.gitignore` |
| `.gitignore` files inside the project folder | Applied, whether or not the project is a git repository |
| Global gitignore (`core.excludesFile`), `.git/info/exclude`, `.ignore` files, `.gitignore` files above the project root | Never read |

The types named under Success criteria, such as `ParseError` and `failed_files`, belong to the indexing and `storage` modules. This feature fixes only the outcome: the record, the line on standard error and the exit code.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| X4 | `index` skips what the project's own `.gitignore` files exclude, plus `.git`, `node_modules`, `.venv` and `.workbench`, and anything a project's `exclude` patterns match. The four folders are skipped at any depth inside a project, not only at its root. Only `.gitignore` files inside the project folder apply (the project root and its subfolders, each below its own folder), whether or not the project is a git repository. The global gitignore (`core.excludesFile`), `.git/info/exclude`, `.ignore` files and `.gitignore` files in folders above the project root are never read. Reason: the same files give the same graph on every machine | Indexer |
| X10 | A file that fails to parse is skipped and logged. Indexing continues and still ends in success. The file gets a `File` node, a file record with status `Failed` and the parser's message, and no nodes below it. A file that is not UTF-8 is recorded as `Failed` the same way. Logged means the `Failed` record and one line on standard error. `--json` does not change this: `index --json` still writes the line to standard error, and the file also appears in `failed_files` of the JSON summary on standard output | Indexer |

## Behaviour

**`index`.** `workbench index` skips what the project's own `.gitignore` files exclude, the four fixed folders and what each project's `exclude` patterns match (X4). A Python file in `billing-api` that fails to parse gets a `File` node and a `Failed` record with the parser's message, and one line on standard error; the other files are indexed, and the command exits `0` (X10). With `--json`, the line is still written to standard error, and the file is also listed in `failed_files` of the summary on standard output ([json-output](../command-line/json-output.md)).

**The walk is repo-local.** The walk of `billing-api` reads `billing-api/.gitignore` and any `.gitignore` below it. It does not read a `.gitignore` in the workspace folder above `billing-api`, the user's global gitignore, `.git/info/exclude` or a `.ignore` file, so a file such as `billing-api/scratch/x.py` is indexed on a machine whose global gitignore lists `scratch/` (X4). A `node_modules` folder at `billing-api/web/node_modules` is skipped as well as one at `billing-api/node_modules`. A project that is not a git repository still honours its `.gitignore` files.

**Builder settings.** If the walk uses the `ignore` crate, these `ignore::WalkBuilder` settings give this behaviour: `git_ignore(true)`, `git_global(false)`, `git_exclude(false)`, `ignore(false)`, `parents(false)` and `require_git(false)`. The four folders are skipped by a filter on every entry's name, at any depth.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A file fails to parse during `index` | Not an error: the file record has status `Failed` and the parser's message | `0` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `gitignored_file_is_skipped` | Unit | With `build/` in `.gitignore`, `build/x.py` is absent (X4) |
| `fixed_folders_are_skipped` | Unit | `.git`, `node_modules`, `.venv` and `.workbench` are absent with no `.gitignore` (X4) |
| `nested_gitignore_is_honoured` | Unit | A `.gitignore` in a subfolder applies below it, and not beside it (X4) |
| `x4_skips_fixed_folder_at_any_depth` | Unit | `node_modules/a.py` and `web/node_modules/a.py` are both absent, and so are `a/.venv/b.py`, `a/.workbench/c.py` and `a/.git/d.py`; `web/app.py` is present (X4) |
| `x4_reads_gitignore_outside_a_git_repo` | Unit | In a temporary project folder with no `.git`, `.gitignore` holding `build/`: `build/x.py` is absent and `src/x.py` is present (X4) |
| `x4_ignores_global_gitignore` | Unit | With a global gitignore file listing `scratch/`, set as `core.excludesFile` through `GIT_CONFIG_GLOBAL`, `scratch/x.py` is present in the walk (X4) |
| `x4_ignores_git_info_exclude` | Unit | With `scratch/` in `.git/info/exclude` of a project that is a git repository, `scratch/x.py` is present (X4) |
| `x4_ignores_parent_gitignore` | Unit | With `scratch/` in a `.gitignore` in the folder above the project root, `scratch/x.py` below the project root is present (X4) |
| `x4_ignores_dot_ignore` | Unit | With `scratch/` in a `.ignore` file in the project root, `scratch/x.py` is present (X4) |
| `exclude_pattern_is_skipped` | Unit | `**/*_pb2.py` removes `a/b_pb2.py` and keeps `a/b.py` (X4) |
| `failed_parse_is_recorded_and_the_run_succeeds` | Unit | The file's record has status `Failed` with the message; the run returns `Ok`; the file is in `failed_files` (X10) |
| `failed_parse_writes_one_line_to_standard_error` | Binary | `index` on a fixture with one file that fails to parse: exit `0`, and exactly one line on standard error naming the file (X10) |
| `index_json_keeps_failed_file_line_on_standard_error` | Binary | `index --json` on the same fixture: exit `0`, exactly one line on standard error naming the file, and `failed_files` of the summary on standard output has one entry with that path (X10) |
| `bytes_that_are_not_utf8_are_a_parse_error` | Unit | Bytes that are not UTF-8 give `Err(ParseError)`, so the file is recorded as `Failed` (X10) |

## Out of scope (deferred)

None.

## Open questions

None.
