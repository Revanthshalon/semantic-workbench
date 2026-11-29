# Feature: Full-text search

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S1`
Depends on: [node-lookup](./node-lookup.md)

## Objective

`search` finds nodes by text: through the full-text index over each node's name, qualified name, doc string and signature, and through the full paths of routes. It serves `workbench query` and the first step of `explore`. When this feature is done, `search` returns the matching nodes, narrowed by kind and project, and never more than its limit, on both stores.

## Interface

```rust
async fn search(&self, text: &str, filter: &NodeFilter, limit: usize) -> Result<Vec<Node>, StoreError>;
```

| Input | Meaning |
|---|---|
| `text` | What to find |
| `filter.kinds` | When not empty, only nodes of these kinds |
| `filter.project` | When set, only nodes whose scope is `Project` of that id |
| `limit` | The most nodes returned |

Served by `nodes_fts` for names, qualified names, doc strings and signatures, and by `route_paths_path` for full paths.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST25 | `search` returns the nodes whose name, qualified name, doc string or signature match `text` in the full-text index, and the routes that have a route path whose full path holds `text` in any part. Each node at most once, narrowed by `filter`, at most `limit` | Indexer |

## Behaviour

**By name.** `search("Invoice", &NodeFilter::default(), 20)` on the seeded `acme()` holds Class `Invoice` of `shared-api`.

**By kind.** With `filter.kinds` `[Function]`, the same text gives no class.

**By project.** With `filter.project` `billing-api`, a node of `shared-api` is not returned.

**By full path.** `search("/v1/invoices", ..)` holds billing's route `GET /{invoice_id}`, whose route path is `GET /v1/invoices/{invoice_id}`. A route whose local path alone does not hold the text is still found through its full path.

**Limit.** With `limit` `1`, at most one node is returned.

**No match.** An empty `Vec`, not an error.

## Errors

None beyond the reads' common errors in [store-port](./store-port.md#errors).

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `search_finds_by_name` | Store | `search("Invoice", default, 20)` holds Class `Invoice` (ST25) |
| `search_finds_by_doc` | Store | A function whose doc string holds `idempotent` is found by `search("idempotent", ..)` (ST25) |
| `search_filters_by_kind` | Store | With `kinds` `[Function]`, `search("Invoice", ..)` holds no `Class` (ST25) |
| `search_filters_by_project` | Store | With `project` `billing-api`, every node returned has scope `Project(billing-api)` (ST25) |
| `search_finds_route_by_full_path` | Store | `search("/v1/invoices", default, 20)` holds billing's route `GET /{invoice_id}` (ST25) |
| `search_respects_the_limit` | Store | `search("invoice", default, 1)` has at most one node (ST25) |
| `search_returns_each_node_once` | Store | A route found by both its name and its full path appears once (ST25) |
| `search_without_match_is_empty` | Store | `search("zzzz", default, 20)` is empty |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Ranking for an AI tool, budgets, and what `query` prints | `queries` ([search](../queries/search.md)) | The store returns nodes |

## Open questions

| Question | Blocks |
|---|---|
| What "match" means: FTS5's tokens, case, prefix matching (`Inv` finding `Invoice`), and how `process_invoice` is split. `MemoryStore` must behave the same, so it must be written down | ST25, every `search` test on `MemoryStore` |
| How `text` is passed to FTS5: quoted as one phrase, split into tokens, or passed as a query with FTS5 operators? Unquoted user text can be an FTS5 syntax error | ST25 |
| The order of the result, which decides which nodes a `limit` keeps: FTS5's `bm25` rank, then what? Full-path matches before or after? | ST25, `search_respects_the_limit` |
| Does a full-path match honour `filter.kinds` when the kinds do not include `Route`? | ST25 |
