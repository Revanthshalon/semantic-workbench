# Feature: File selection and failures

Status: approved
Module: [`ground-rules`](./README.md)
Capabilities: `X4`, `X10`
Depends on: none

## Objective

`index` reads only the files a project means to keep: it skips what `.gitignore` excludes, four fixed folders, and what a project's `exclude` patterns match. A file it does read but cannot parse does not stop the run: it is recorded as `Failed` and the rest of the workspace is indexed. When it is done, ignored files never reach the graph, and one bad file costs one `Failed` record and one warning, not the whole index.

## Interface

| Path | Rule |
|---|---|
| `.git`, `node_modules`, `.venv`, `.workbench` | Never read by `index`, with or without a `.gitignore` |

The types named under Success criteria, such as `ParseError` and `failed_files`, belong to the indexing and `storage` modules. This feature fixes only the outcome: the record, the line on standard error and the exit code.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| X4 | `index` skips what `.gitignore` excludes, plus `.git`, `node_modules`, `.venv` and `.workbench`, and anything a project's `exclude` patterns match. A `.gitignore` in a subfolder applies below it | Indexer |
| X10 | A file that fails to parse is skipped and logged. Indexing continues and still ends in success. The file gets a `File` node, a file record with status `Failed` and the parser's message, and no nodes below it. A file that is not UTF-8 is recorded as `Failed` the same way. Logged means the `Failed` record and one line on standard error. With `--json` there is no such line: the failure appears only in the JSON result | Indexer |

## Behaviour

**`index`.** `workbench index` skips ignored files, the four fixed folders and what each project's `exclude` patterns match (X4). A Python file in `billing-api` that fails to parse gets a `File` node and a `Failed` record with the parser's message, and one line on standard error; the other files are indexed, and the command exits `0` (X10). With `--json`, no line is written: the failed file appears only in the JSON result.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A file fails to parse during `index` | Not an error: the file record has status `Failed` and the parser's message | `0` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `gitignored_file_is_skipped` | Unit | With `build/` in `.gitignore`, `build/x.py` is absent (X4) |
| `fixed_folders_are_skipped` | Unit | `.git`, `node_modules`, `.venv` and `.workbench` are absent with no `.gitignore` (X4) |
| `nested_gitignore_is_honoured` | Unit | A `.gitignore` in a subfolder applies below it (X4) |
| `exclude_pattern_is_skipped` | Unit | `**/*_pb2.py` removes `a/b_pb2.py` and keeps `a/b.py` (X4) |
| `failed_parse_is_recorded_and_the_run_succeeds` | Unit | The file's record has status `Failed` with the message; the run returns `Ok`; the file is in `failed_files` (X10) |
| `failed_parse_writes_one_line_to_standard_error` | Binary | `index` on a fixture with one file that fails to parse: exit `0`, and exactly one line on standard error naming the file (X10) |
| `bytes_that_are_not_utf8_are_a_parse_error` | Unit | Bytes that are not UTF-8 give `Err(ParseError)`, so the file is recorded as `Failed` (X10) |

The `--json` case of X10, no line on standard error, is proven by `json_success_writes_nothing_to_standard_error` in [output-streams](./output-streams.md).

## Out of scope (deferred)

None.

## Open questions

None.
