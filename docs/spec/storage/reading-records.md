# Feature: Reading records

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S2`
Depends on: [store-port](./store-port.md), [memory-store](./memory-store.md)

## Objective

These reads give the state of the graph rather than its shape: the file records, the files no root reaches, the warnings and checkouts of the last index, the counts, and the `meta` values. `status`, `files` and every answer's freshness are built from them, and `index` reads the file records to decide what to read again. When this feature is done, each read below answers as described on both stores.

## Interface

```rust
fn files(&self, filter: &FileFilter) -> Result<Vec<FileRecord>, StoreError>;
fn unreached_files(&self, filter: &FileFilter) -> Result<Vec<FileRecord>, StoreError>;
fn warnings(&self) -> Result<Vec<Warning>, StoreError>;
fn checkouts(&self) -> Result<Vec<ProjectCheckout>, StoreError>;
fn counts(&self) -> Result<Counts, StoreError>;
fn meta(&self) -> Result<StoreMeta, StoreError>;
```

| Operation | Returns |
|---|---|
| `files(filter)` | Every file record, of `filter.project` when set, with `filter.status` when set |
| `unreached_files(filter)` | The records `files(filter)` gives whose `File` node has no reach record: no root reaches the file |
| `warnings()` | Every warning of the last index |
| `checkouts()` | One checkout per project of the last index |
| `counts()` | `Counts { nodes, edges, files }`: the number of rows of `nodes`, `edges` and `files` |
| `meta()` | `StoreMeta { format_version, workbench_version, indexed_at }` ([format-version](./format-version.md)) |

Every list is a set: no order is promised. The caller sorts: files by project then path, warnings by subject location then kind, checkouts by project id, as the `queries` module does ([store-port](./store-port.md#behaviour)).

A `FileFilter`'s `status` matches on the variant: `Some(ParseStatus::Failed { .. })` matches every failed record, whatever its message.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST27 | `unreached_files` returns exactly the file records, narrowed by its filter, whose `File` node (same project scope and path) is the `node` of no reach record | Indexer |

## Behaviour

**Files.** `files(&FileFilter { project: Some(web-app), status: None })` on the seeded `acme_workspace_layer()` gives the record of `projects/admin/src/main.ts` with `GrammarUnavailable`.

**Failed files.** `files` with `status: Some(Failed { message: String::new() })` gives every failed record. `status` lists these.

**Unreached files.** On the seeded `acme()`, every file that no binary, module or test reaches is returned by `unreached_files`; `routes/invoices.py` and `services.py` of `billing-api`, which are reached, are not.

**Warnings.** On the seeded `acme()`, `warnings()` holds the one `HttpCallWithoutLink` warning about ledger's `fetch_invoice`.

**Checkouts.** On the seeded `acme()`, `checkouts()` gives the checkouts `acme()` holds, one per project.

**Counts.** On the seeded `acme_workspace_layer()`, `counts()` gives 27 nodes, 54 edges and 5 files.

**A new store.** `counts()` gives zeros; `warnings()` and `checkouts()` are empty; `meta()` gives format version `2` and `indexed_at` `None`.

## Errors

None beyond the reads' common errors in [store-port](./store-port.md#errors).

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `files_filter_by_project` | Store | `files` with project `web-app` on `acme_workspace_layer()` is exactly `projects/admin/src/main.ts` |
| `files_filter_by_status` | Store | `files` with status `GrammarUnavailable` on `acme_workspace_layer()` is exactly that record; a record with `Failed { message: "unexpected indent" }` is found by status `Failed { message: "" }` |
| `unreached_files_skips_reached_files` | Store | On `acme()`, `unreached_files` holds neither `src/billing/routes/invoices.py` nor `src/billing/services.py` of `billing-api` (ST27) |
| `unreached_files_finds_a_file_no_root_reaches` | Store | A file record whose `File` node has no reach record is returned (ST27) |
| `warnings_of_acme` | Store | On `acme()`, `warnings()` holds exactly one `HttpCallWithoutLink`, the warning about ledger's `fetch_invoice` |
| `checkouts_of_acme` | Store | On `acme()`, `checkouts()` equals `acme()`'s checkouts, as a set, with at most one per project |
| `counts_of_the_workspace_layer` | Store | On `acme_workspace_layer()`, `Counts { nodes: 27, edges: 54, files: 5 }` |
| `new_store_reads_empty` | Store | On a new store: zero counts, no warnings, no checkouts, `indexed_at` `None` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Whether a recorded file has changed since the index | `code-indexing` ([incremental-indexing](../code-indexing/incremental-indexing.md)) | It reads the file through the `Files` port |
| Not counting references with `flow_resolved` as unresolved | `queries` ([status](../queries/status.md)) | `counts` does not count references |

## Open questions

| Question | Blocks |
|---|---|
| Does `unreached_files` include records with `GrammarUnavailable` or `Failed`, whose files hold no reachable code? | ST27 |
| graph-validation does not say which checkouts `fixtures::acme()` holds (SCHEMA.md's branch `main` and computed commits are illustrative). Which, so `checkouts_of_acme` can assert exact values? | `checkouts_of_acme` |
| `FileFilter`'s `status` is a whole `ParseStatus`, message included. Is matching on the variant only the intent, or should the filter take a fieldless status? | `files_filter_by_status` |
