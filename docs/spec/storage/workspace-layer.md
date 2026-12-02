# Feature: Workspace layer

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S1`
Depends on: [index-transaction](./index-transaction.md)

## Objective

The workspace layer, the projects, binaries, stacks, services, networks and their links, is built again on every index from the configuration, the manifests, the compose files and the Dockerfiles. The store writes it inside the index's transaction. A workspace node that is already there is updated in place, so the edges that touch it, including the code edges that end at a project or a binary, stay. When this feature is done, `rebuild_workspace_layer` does the six steps below on both stores, and the warnings and checkouts in the store are those of the last index.

## Interface

```rust
fn rebuild_workspace_layer(&mut self, layer: WorkspaceLayer) -> Result<(), StoreError>;
```

`WorkspaceLayer { nodes, edges, warnings, checkouts, files }` ([store-port](./store-port.md)). `nodes` holds the entry `File` node of every binary, and `files` holds one record for each of them (five for Acme Shop). Inside the index's transaction:

1. Write every node of `layer.nodes`, by id. A node that is already there is updated in place.
2. Delete every workspace node that `layer.nodes` does not hold. Delete too every `File` node that ends an `EntryPoint` edge and that `layer.nodes` does not hold, with its file record: the entry `File` nodes belong to the workspace layer.
3. Delete every edge whose `stage` is `workspace`. Insert `layer.edges`, each with `stage` `workspace`. An edge of another stage, such as an `Invokes` edge, which stage 2 writes with stage `2f`, is not touched. The stage is a column of `edges` ([sqlite-schema](./sqlite-schema.md)), set by this operation and not a field of `Edge`.
4. Delete every warning. Insert `layer.warnings`.
5. Write each checkout of `layer.checkouts`, replacing the row of its project.
6. Write every record of `layer.files`, replacing the stored record of the same project and path.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST38 | A node written by `rebuild_workspace_layer` whose id is already stored is updated in place, never deleted and inserted, so no edge that starts or ends at it is lost | Indexer |
| ST39 | After `rebuild_workspace_layer`, the workspace nodes in the store are exactly those of the layer, and the edges with `stage` `workspace` exactly those of the layer, each once, however many times the layer is rebuilt. This holds for the layer's `Contains` edges of provenance `TreeSitter` as for the others. Edges of any other stage, `Invokes` among them, are left alone ([stage-two-results](./stage-two-results.md)) | Indexer |
| ST40 | `rebuild_workspace_layer` replaces every stored warning with the layer's warnings, and each project's checkout with the layer's checkout of it | Indexer |
| ST43 | `rebuild_workspace_layer` writes every record of `layer.files`, and deletes the entry `File` node, and its record, of a binary that the layer no longer names. A record it wrote is replaced when `replace_file` later writes a record for the same project and path, as it does for a Python entry file | Indexer |
| ST48 | The layer holds the `Contains` edge from a project to each entry `File` node, an entry `File` node being one that ends an `EntryPoint` edge of the layer. Those edges have `stage` `workspace`, whatever their provenance. `replace_file` never writes a `Contains` edge that ends at an entry `File` node: the edge is the layer's, and a `stage` `1` copy would repeat its identity (E6). It refuses one with `StoreError::EntryFile { path }`. Every other `Contains` edge from a project to a file is written by `replace_file`, with `stage` `1` | Indexer |

The rule that every index replaces all stored warnings with those it raised is [A3](../graph-model/warnings-and-checkouts.md#rules), kept by the indexer. ST40 is the store's part of it.

## Behaviour

**The second index of an unchanged workspace.** Every node of the layer is already stored and is updated in place. The edges that start or end at a workspace node and do not have stage `workspace`, such as a `Contains` edge from a `Project` to a file written by that file's parse, stay (ST38). The 54 edges with stage `workspace`, the 5 `Contains` edges from a project to its entry file among them (ST48), are deleted and inserted again, so each is there once. The counts stay 27 nodes and 54 edges for the workspace layer (ST39).

**A service removed from a compose file.** The next layer does not hold Service `api` of stack `ledger`. Step 2 deletes it, and the edges that start at it go with it ([ST13](./sqlite-schema.md#rules)). An edge that ends at it has stage `workspace` and is deleted by step 3 (ST39).

**A link removed from the configuration.** The declared `ConnectsTo` edge is not in the next layer, and step 3 has deleted it (ST39).

**Warnings.** The layer's `NetworkNameUnknown` and `StackNamedAfterFolder` warnings replace every warning of the previous index (ST40).

**Checkouts.** Billing moves from commit `a…` to commit `b…` on `main`. Its row holds `b…` after the index (ST40).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A node or edge of the layer is refused by the schema | `StoreError::Backend`, `store failed: <message>` | `n/a` |
| `replace_file` is given a `Contains` edge that ends at an entry `File` node ([ST48](#rules)) | `StoreError::EntryFile { path }`, `"<path>" is a binary's entry file: it is removed with its binary` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `workspace_layer_writes_27_and_54` | Store | On a new store, `rebuild_workspace_layer` of `acme_workspace_layer()` and `commit`: `counts()` gives 27 nodes and 54 edges |
| `rebuild_twice_keeps_one_copy_of_each_layer_edge` | Store | On a new store, `rebuild_workspace_layer` of `acme_workspace_layer()` twice, with a `commit` after each: `counts()` gives 27 nodes and 54 edges, and each of the 54 edges, the 5 `Contains` edges of provenance `TreeSitter` from a project to its entry file included, is read back by `edges` exactly once (ST39) |
| `entry_file_contains_edges_are_workspace_stage` | Store | After `rebuild_workspace_layer` of `acme_workspace_layer()` and `replace_file` of every Acme file, the `Contains` edges into `File` nodes are 21: the 5 into entry files have `stage` `workspace` and the 16 others `stage` `1`, read by `SELECT stage, count(*) FROM edges WHERE kind = 'contains' AND target IN (SELECT id FROM nodes WHERE kind = 'file') GROUP BY stage` (ST48) |
| `replace_file_refuses_a_contains_into_an_entry_file` | Store | After the layer is written, `replace_file` of `worker.py` with the `Contains` edge from `billing-api` to its entry `File` node among its edges gives `StoreError::EntryFile`, with the message `"src/billing/worker.py" is a binary's entry file: it is removed with its binary`, and writes nothing (ST48) |
| `rebuild_keeps_code_edges_into_workspace_nodes` | Store | On the seeded `acme()`, a second `rebuild_workspace_layer` with the same layer keeps every edge of `acme()` (ST38) |
| `removed_service_is_deleted` | Store | A layer without Service `api` of stack `ledger`: `node` of it is `None`, and no edge starts or ends at it (ST39) |
| `removed_link_is_deleted` | Store | A layer without the declared `ConnectsTo` from `admin`: `edges(&[admin], Out, &[ConnectsTo])` is empty (ST39) |
| `rebuild_leaves_invokes` | Store | On the seeded `acme()`, `rebuild_workspace_layer` keeps the `Invokes` edge from `consumer` to `ledger-consumer run` (ST39) |
| `rebuild_replaces_warnings` | Store | A layer with one warning, written over a store with three: `warnings()` is that one (ST40) |
| `rebuild_writes_the_entry_file_records` | Store | On a new store, `rebuild_workspace_layer` of `acme_workspace_layer()` with its five entry file records, then `files` gives five records. The record of `web-app`'s `main.ts` has status `GrammarUnavailable` (ST43) |
| `rebuild_deletes_a_removed_entry_file` | Store | A layer without Binary `worker` and its entry `File` node: `node` of that file is `None` and `files` holds no record for its path (ST43) |
| `replace_file_replaces_an_entry_record` | Store | After the layer is written, `replace_file` of `worker.py` with its own record leaves one record for that path, the replacing one (ST43) |
| `rebuild_replaces_a_checkout` | Store | A layer with billing on another commit: `checkouts()` holds the new commit for billing and the others unchanged (ST40) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Building the workspace layer, and `validate` before writing it | `workspace-indexing` ([workspace-layer](../workspace-indexing/workspace-layer.md), [index-workspace-layer](../workspace-indexing/index-workspace-layer.md)) | The store writes what it is given |

## Open questions

| Question | Blocks |
|---|---|
| Step 4 deletes every warning, and `replace_analysis` adds stage 2's warnings without deleting. A3 holds only if the workspace layer is written before stage 2 in every index. Is that order a rule of the indexer, or should `replace_analysis` delete the stage 2 codes itself? | ST40, A3, [stage-two-results](./stage-two-results.md) |
| Does step 5 delete the checkout of a project that is no longer in the configuration? | ST40 |
