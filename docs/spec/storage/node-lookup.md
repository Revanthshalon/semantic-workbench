# Feature: Node lookup

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S2`
Depends on: [store-port](./store-port.md), [memory-store](./memory-store.md)

## Objective

Three reads find nodes without a search: one node by id, the nodes with a qualified name in a scope, and every node of one file. Every query starts from one of them or from [full-text-search](./full-text-search.md). When this feature is done, `node`, `nodes_named` and `nodes_of_file` answer as below on both stores.

## Interface

```rust
async fn node(&self, id: &NodeId) -> Result<Option<Node>, StoreError>;
async fn nodes_named(&self, scope: Option<&Scope>, qualified_name: &str) -> Result<Vec<Node>, StoreError>;
async fn nodes_of_file(&self, file: &FileRef) -> Result<Vec<Node>, StoreError>;
```

| Operation | Returns | Served by |
|---|---|---|
| `node(id)` | The node with that id, or `None` | The primary key of `nodes` |
| `nodes_named(Some(scope), q)` | Every node whose scope is `scope` and whose qualified name is `q` | `nodes_qualified_name` |
| `nodes_named(None, q)` | Every node whose qualified name is `q`, in any scope | `nodes_qualified_name` |
| `nodes_of_file(file)` | Every node whose scope is `Project(file.project)` and whose origin's path is `file.path` | `nodes_file` |

## Rules

None.

## Behaviour

**One node.** `node(cf04ba99fe901113)` on the seeded Acme Shop gives the workspace node. An id that no node has gives `Ok(None)`, not an error.

**Naming a node.** `nodes_named(Some(&Scope::Project(shared-api)), "shared_api.models.Invoice")` gives Class `Invoice`. `nodes_named(None, "api")` gives every node whose qualified name is `api`: the two `api` services, in stacks `billing-api` and `ledger`, and the `api` binaries. Choosing among them is the `queries` module's ([node-ref](../queries/node-ref.md)).

**Every node of a file.** `nodes_of_file(FileRef { project: billing-api, path: src/billing/worker.py })` gives the `File` node of `worker.py` and every code node in it. Nodes of a compose file have a workspace path, not a project path, and are not returned.

**Empty answers.** A qualified name or a file that holds no node gives an empty `Vec`.

## Errors

None beyond the reads' common errors in [store-port](./store-port.md#errors).

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `node_by_id_finds_the_root` | Store | On the seeded `acme()`, `node(cf04ba99fe901113)` is the workspace node |
| `node_by_unknown_id_is_none` | Store | `node(0000000000000000)` is `Ok(None)` |
| `nodes_named_in_a_scope` | Store | `nodes_named(Some(Project(shared-api)), "shared_api.models.Invoice")` is exactly Class `Invoice` |
| `nodes_named_in_any_scope` | Store | `nodes_named(None, "api")` holds Service `api` of stack `billing-api` and Service `api` of stack `ledger` |
| `nodes_named_unknown_is_empty` | Store | `nodes_named(None, "no.such.name")` is empty |
| `nodes_of_file_gives_its_nodes` | Store | `nodes_of_file` of billing's `src/billing/worker.py` holds its `File` node and Function `send_invoice`, and no node of another file |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Parsing `scope:qualified name` and choosing among several nodes | `queries` ([node-ref](../queries/node-ref.md)) | The store answers one lookup |

## Open questions

| Question | Blocks |
|---|---|
| The order of `nodes_of_file`'s result. `nodes_file` is ordered by start line, which suggests that order, but no source sets it | `node --file`'s output order |
| `nodes_named` takes the qualified name as `&str`, not `QualifiedName`. Is text that is not a valid qualified name an error, or simply no match? | `nodes_named` on bad input |
