# Feature: Replacing a file

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S1`
Depends on: [index-transaction](./index-transaction.md)

## Objective

When a file has changed, the indexer hands the store the file's new parse, and the store replaces the old one. Ids are computed, so a node that kept its name keeps its id, and the edges from other files that end at it are valid again. An edge from another file that now ends at a node that is gone belongs to a file that referred to something removed or renamed: the store deletes that edge and returns that file, so the indexer reads it again in the same run and the lost edge becomes an unresolved reference. A change to a file therefore costs one parse, plus one for each file that referred to what the change removed. When this feature is done, `replace_file` and `remove_file` do the steps below on both stores, and the transaction can always commit afterwards.

## Interface

```rust
async fn replace_file(&mut self, parsed: ParsedFile) -> Result<Vec<FileRef>, StoreError>;
async fn remove_file(&mut self, file: &FileRef) -> Result<Vec<FileRef>, StoreError>;
```

Both return the files to read again: those that held an edge that ended at a node now gone.

`replace_file(parsed)`, for the file `FileRef { project: parsed.record.project, path: parsed.record.path }`:

1. Delete the file's nodes: every node whose scope is `Project(project)` and whose origin's path is `path`. The edges that start at them, and the references, call sites, bindings and returns they hold, go with them ([ST13](./sqlite-schema.md#rules)). The edges that end at them stay ([ST12](./sqlite-schema.md#rules)).
2. Insert the nodes, edges, references, call sites, bindings and returns of `parsed`, and write `parsed.record` in place of the file's record.
3. Find the edges that end at a node that no longer exists.
4. Delete those edges, and return the file of each one's source node, each file once.

`remove_file(file)`, for a file that is gone from disk or newly excluded: steps 1, 3 and 4, and delete the file's record.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST33 | `replace_file` deletes the file's nodes, inserts the new parse and its record, then deletes every edge left ending at a node that does not exist, and returns the files those edges started in, each once. After it, no edge ends at a missing node | Indexer |
| ST34 | `remove_file` deletes the file's nodes and its record, then deletes every edge left ending at a missing node and returns their files, as `replace_file` does | Indexer |
| ST35 | A node of the new parse with the id of a deleted node takes its place, and an edge from another file that ends at that id is kept, unchanged | Indexer |

## Behaviour

**Unchanged names.** Billing's `worker.py` is edited inside `send_invoice`. Its nodes are deleted and inserted again with the same ids. The `EntryPoint` edge from Binary `worker` to the `File` node of `worker.py` ends at the same id again and stays (ST35). `replace_file` returns an empty `Vec`.

**A renamed class.** In a two-file graph, `a.py` defines Class `Invoice` and `b.py` calls it. `a.py` is changed to define `Bill` instead. `replace_file` of `a.py` deletes `Invoice`, inserts `Bill`, finds the `Instantiates` edge from `b.py` to the old id, deletes it, and returns `b.py` (ST33). The indexer reads `b.py` again, and its call becomes an unresolved reference.

**Acme Shop.** Renaming `Invoice` in `shared-api`'s `src/shared_api/models.py` returns billing's `worker.py` and `api.py` and ledger's files that import it.

**A removed file.** `remove_file` of billing's `src/billing/services.py` deletes its nodes and record, and returns `worker.py`, whose call to `process` ended in it (ST34).

**The file itself is not returned.** The edges that started in the replaced file were deleted with its nodes, so the file is never in its own list.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A row of the new parse is refused by the schema | `StoreError::Backend` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `replace_file_keeps_ids_of_unchanged_nodes` | Store | On the seeded `acme()`, `replace_file` of `worker.py` with its own parse returns `[]`, and the `EntryPoint` edge from `worker` to it is still there (ST35) |
| `renamed_class_returns_the_file_that_used_it` | Store | In the two-file graph, `replace_file` of `a.py` with `Bill` returns `[b.py]`, and `edges(&[b.py nodes], Out, &[Instantiates])` is empty (ST33) |
| `replace_file_leaves_no_edge_without_a_target` | Store | After the rename, `commit` succeeds (ST33, ST12) |
| `replace_file_replaces_records_and_flow_facts` | Store | After `replace_file` with one call site instead of two, `call_sites()` holds the new one only, and `files` holds the new record (ST33) |
| `remove_file_deletes_nodes_and_record` | Store | `remove_file` of a file: `nodes_of_file` is empty, `files` has no record for it, and the files whose edges ended in it are returned (ST34) |
| `returned_files_are_each_listed_once` | Store | A file with two edges into the renamed class is returned once (ST33) |

The indexer's own test that the returned file is read again belongs to `code-indexing` ([incremental-indexing](../code-indexing/incremental-indexing.md)).

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Deciding which files changed, and reading the returned files again | `code-indexing` ([incremental-indexing](../code-indexing/incremental-indexing.md)) | The indexer's loop |

## Open questions

| Question | Blocks |
|---|---|
| A stage 2 edge that ends at a deleted node (a `Flow` edge into a renamed method, a `Requests` edge into a removed route) is deleted at every index anyway. Is it deleted without returning its file, so the file is not read again for nothing? | ST33 |
| A workspace edge that ends at a deleted node, such as `EntryPoint` into a removed entry file, starts at a workspace node, which belongs to no file. Is it deleted and nothing returned? | ST33, ST34 |
| A file whose content is unchanged but whose size or mtime changed needs only its record rewritten. Which operation does that? See [store-port](./store-port.md#open-questions) | Touched files in `code-indexing` |
| Does `replace_file` refuse a `ParsedFile` holding a node that is not of that file (another scope or path)? | ST33 on bad input |
| The `File` node of an entry file is also written by the workspace layer. When `replace_file` inserts it again, is that an insert or an update in place? | [workspace-layer](./workspace-layer.md), ST35 |
