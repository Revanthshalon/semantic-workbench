# Feature: Files

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q11`
Depends on: [query-results](./query-results.md)

## Objective

`files` lists the indexed files by project, each with its language and parse status. It can list only the files that failed to parse, or only the files no binary, named module or test reaches. An unreached file may still run, through a call the graph could not resolve, so that list is a place to look, not proof of dead code. When it is done, `files` returns the file records the filter asks for.

## Interface

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct FileList { pub files: Vec<FileRecord> }

pub fn files<S: GraphStore, F: Files>(
    ctx: &QueryContext<S, F>, filter: FileFilter, unreached: bool,
) -> Result<Answer<FileList>, QueryError>;
```

`FileFilter { project: Option<ProjectId>, status: Option<ParseStatus> }` is the store's ([store-port](../storage/store-port.md)); `--failed` is a status filter for `Failed`. `unreached == true` is served by the store's `unreached_files` ([reading-records](../storage/reading-records.md)). `FileRecord` is [file-records](../graph-model/file-records.md)'.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY50 | `files` returns the file records that match `filter`, grouped by project and ordered by project id, then path ([QY3](./query-results.md#rules)). With `unreached`, only the files that no root reaches. A failed file carries its message in its `ParseStatus::Failed` | Command |

## Behaviour

**All files.** Acme Shop's files, grouped by project (QY50).

**Failed.** With the status filter `Failed`, on a fixture with one file that failed to parse, one file with its message (QY50).

**Unreached.** A file added to the test's fixture that nothing imports is listed; `services.py` is not (QY50).

**Nothing.** A filter that matches no file gives an empty list and no error ([QY4](./query-results.md#rules)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Never indexed | `QueryError::Store(StoreError::NotIndexed)` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `files_are_grouped_by_project_and_sorted` | Unit | The 21 files of `fixtures::acme()` come in this order (project, path): `billing-api` with `src/billing/__init__.py`, `src/billing/api.py`, `src/billing/db.py`, `src/billing/models.py`, `src/billing/outbox.py`, `src/billing/repo.py`, `src/billing/routes/__init__.py`, `src/billing/routes/invoices.py`, `src/billing/services.py`, `src/billing/settings.py`, `src/billing/worker.py`, `tests/conftest.py`, `tests/test_api.py`, `tests/test_services.py`; `ledger-api` with `src/ledger/__init__.py`, `src/ledger/api.py`, `src/ledger/clients.py`, `src/ledger/consumer.py`; `shared-api` with `src/shared_api/__init__.py`, `src/shared_api/models.py`; `web-app` with `projects/admin/src/main.ts` (QY50) |
| `failed_filter_gives_only_failed_files` | Unit | One file, with its message (QY50) |
| `files_unreached_lists_a_file_no_root_reaches` | Unit | A file added to the fixture that nothing imports is listed; `services.py` is not (QY50) |
| `files_filtered_by_project` | Unit | Project `ledger-api` gives only ledger's files (QY50) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| Whether `unreached` belongs in `FileFilter` instead of a separate argument | `files`'s signature, [store-port](../storage/store-port.md) |
| Whether `files` has a limit and a `truncated` note on a large workspace | QY2 for `files` |
