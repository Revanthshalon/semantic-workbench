# Feature: Replacing a file

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S1`
Depends on: [index-transaction](./index-transaction.md)

## Objective

When a file has changed, the indexer hands the store the file's new parse, and the store replaces the old one. Ids are computed, so a node that kept its name keeps its id, and the edges from other files that end at it are valid again. A file that referred to something removed or renamed needs no new parse: its references are kept ([resolving-references](./resolving-references.md)), and stage 2a resolves every reference again at every index, so the edge it lost is rebuilt, or the reference stays unresolved. A change to a file therefore costs one parse and no other. When this feature is done, `replace_file` and `remove_file` do the steps below on both stores, and the transaction can commit once the index has run 2a and stage 2.

## Interface

```rust
fn replace_file(&mut self, parsed: ParsedFile) -> Result<(), StoreError>;
fn remove_file(&mut self, file: &FileRef) -> Result<(), StoreError>;
```

Neither returns files: no other file is read again.

`replace_file(parsed)`, for the file `FileRef { project: parsed.record.project, path: parsed.record.path }`:

1. Delete the file's nodes: every node whose scope is `Project(project)` and whose origin's path is `path`. The edges that start at them, and the references, call sites, bindings and returns they hold, go with them ([ST13](./sqlite-schema.md#rules)). The edges that end at them stay ([ST12](./sqlite-schema.md#rules)).
2. Delete the edges with `stage` `1` that end at those nodes. The only one that does not start in the file is the `Contains` edge from the `Project` node to the `File` node.
3. Insert the nodes, edges, references, call sites, bindings and returns of `parsed`, and write `parsed.record` in place of the file's record.

`remove_file(file)`, for a file that is gone from disk or newly excluded: steps 1 and 2, and delete the file's record. It refuses a file whose `File` node ends an `EntryPoint` edge, a binary's entry file, with `StoreError::EntryFile { path }` and changes nothing. The workspace layer removes that file when its binary goes ([ST43](./workspace-layer.md#rules)).

**Which edges can end in a deleted node.** A stage `1` edge is a `Contains` edge ([PP6](../code-indexing/python-parser.md#rules)). One starts at a node of its own file, or at the `Project` node and ends at the `File` node, so no stage `1` edge crosses from another file into the replaced one. The edges from other files into the file's nodes are stage `2a` (resolved references) and stage `2b`, `2d` and `2f` (stage 2). The workspace layer's edges, such as `EntryPoint`, are the third kind. Step 2 covers stage `1`; `replace_file` leaves the others where they are.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST33 | `replace_file` deletes the replaced file's nodes, the edges that start at them, their references, call sites, bindings and returns, and every `stage` `1` edge that ends at them, then inserts the new parse and its record. It returns nothing. It does not delete an edge of stage `2a`, `2b`, `2d`, `2f` or `workspace` that ends at a deleted node: `clear_resolutions` and `replace_analysis` of the same index delete those, and the commit is refused while one is left ([ST12](./sqlite-schema.md#rules)) | Indexer |
| ST34 | `remove_file` deletes the file's nodes, what hangs from them, the `stage` `1` edges that end at them, and its record, as `replace_file` does, and returns nothing. On a binary's entry `File` node it returns `StoreError::EntryFile { path }` and writes nothing: `rebuild_workspace_layer` removes that node with its binary ([ST43](./workspace-layer.md#rules)) | Indexer |
| ST35 | A node of the new parse with the id of a deleted node takes its place, and a `workspace`-stage edge that ends at that id is kept, unchanged. So is a `2a` edge, until `clear_resolutions` | Indexer |

## Behaviour

**Unchanged names.** Billing's `worker.py` is edited inside `send_invoice`. Its nodes are deleted and inserted again with the same ids. The `EntryPoint` edge from Binary `worker` to the `File` node of `worker.py` ends at the same id again and stays (ST35). The `Contains` edge from `billing-api` is stage `1`, so step 2 deletes it and the new parse inserts it again, once.

**A renamed class.** In a two-file graph, `a.py` defines Class `Invoice` and `b.py` calls it, so `b.py` holds an `Instantiates` reference, resolved. `a.py` is changed to define `Bill` instead. `replace_file` of `a.py` deletes `Invoice` and inserts `Bill`. The `Instantiates` edge from `b.py` still ends at the old id, as a `2a` edge (ST33). In the same index, `clear_resolutions` deletes it and marks `b.py`'s reference unresolved, and 2a finds no `Invoice`, so the reference stays unresolved and the commit succeeds. `b.py` is not read again.

**Acme Shop.** Renaming `Invoice` in `shared-api`'s `src/shared_api/models.py` reads that one file. The references of billing's `worker.py` and `api.py` and ledger's files that import it are kept, and 2a gives them an edge again or leaves them unresolved.

**A removed file.** `remove_file` of billing's `src/billing/services.py` deletes its nodes and record. `worker.py`'s call to `process` is a kept reference, and its `2a` edge into `services.py` is deleted by `clear_resolutions` (ST34).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A row of the new parse is refused by the schema | `StoreError::Backend`, `store failed: <message>` | `n/a` |
| `remove_file` of a binary's entry `File` node | `StoreError::EntryFile { path }`, `"<path>" is a binary's entry file: it is removed with its binary` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `replace_file_keeps_ids_of_unchanged_nodes` | Store | On the seeded `acme()`, `replace_file` of `worker.py` with its own parse returns `Ok`, and the `EntryPoint` edge from `worker` to it is still there (ST35) |
| `replace_file_replaces_the_project_contains_edge` | Store | After `replace_file` of `worker.py` with its own parse, the `Contains` edge from `billing-api` to its `File` node is there once, with `stage` `1` (ST33) |
| `renamed_class_leaves_the_reference_for_2a` | Store | In the two-file graph with `b.py`'s reference resolved, `replace_file` of `a.py` with `Bill` keeps `b.py`'s reference row, and after `clear_resolutions` `unresolved()` holds it and `edges(&[b.py nodes], Out, &[Instantiates])` is empty (ST33) |
| `replace_file_leaves_no_stage_one_edge_without_a_target` | Store | After the rename, every edge ending at a missing node has `stage` `2a`, and after `clear_resolutions`, `commit` succeeds (ST33, ST12) |
| `replace_file_replaces_records_and_flow_facts` | Store | After `replace_file` with one call site instead of two, `call_sites()` holds the new one only, and `files` holds the new record (ST33) |
| `remove_file_refuses_an_entry_file` | Store | After the Acme layer and every Acme file are written, `remove_file` of billing's `src/billing/api.py`, which is Binary `api`'s entry file, gives `StoreError::EntryFile`, its message is `"src/billing/api.py" is a binary's entry file: it is removed with its binary`, and `nodes_of_file` and `files` still hold it (ST34) |
| `remove_file_deletes_nodes_and_record` | Store | `remove_file` of a file: `nodes_of_file` is empty, `files` has no record for it, no `stage` `1` edge ends in it, and the references of other files that named it are still stored (ST34) |

The indexer's own test that no other file is parsed again belongs to `code-indexing` ([incremental-indexing](../code-indexing/incremental-indexing.md)).

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Deciding which files changed | `code-indexing` ([incremental-indexing](../code-indexing/incremental-indexing.md)) | The indexer's loop |

## Open questions

| Question | Blocks |
|---|---|
| A file whose content is unchanged but whose size or mtime changed needs only its record rewritten. Which operation does that? See [store-port](./store-port.md#open-questions) | Touched files in `code-indexing` |
| Does `replace_file` refuse a `ParsedFile` holding a node that is not of that file (another scope or path)? | ST33 on bad input |
| The `File` node of an entry file is also written by the workspace layer. When `replace_file` inserts it again, is that an insert or an update in place? | [workspace-layer](./workspace-layer.md), ST35 |
