# Feature: Full-text search

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S1`
Depends on: [node-lookup](./node-lookup.md)

## Objective

`search` finds nodes by text: through the full-text index over each node's name, qualified name, doc string and signature, and through the full paths of routes. It serves `workbench query` and the first step of `explore`. When this feature is done, `search` returns the matching nodes as an unordered set, narrowed by kind and project, and never more than its limit, on both stores.

## Interface

```rust
fn search(&self, text: &str, filter: &NodeFilter, limit: usize) -> Result<Vec<Node>, StoreError>;
```

| Input | Meaning |
|---|---|
| `text` | What to find |
| `filter.kinds` | When not empty, only nodes of these kinds |
| `filter.project` | When set, only nodes whose scope is `Project` of that id |
| `limit` | A bound on the matches the store collects. It is not the cut the user sees: see below |

The text is matched by token prefix, case-insensitively, as the first rule below says. Served by `nodes_fts` for names, qualified names, doc strings and signatures, and by `route_paths_path` for full paths.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST50 | Matching is by token prefix and case-insensitive. The indexed text of a node is split into tokens on `_`, `.` and case changes ([ST49](./sqlite-schema.md#rules)): `InvoiceRow` gives `invoice` and `row`, `invoice_repo` gives `invoice` and `repo`. A word of `text` matches a token when it is a prefix of it. Every word of `text` must match, in any column and in any order (implicit AND). Words are separated by whitespace | Indexer |
| ST51 | SQLite builds the FTS5 query from `text` by quoting each word as a phrase with a `*` suffix, such as `"invoice"*`, joined by spaces, and doubling any `"` inside a word. `text` is never FTS5 syntax, so `"`, `*`, `NEAR(`, `AND` and `-` in it are plain characters of a word and never an error. A `text` with no word returns an empty `Vec`. `MemoryStore` splits the stored text with the same rule as ST49 and matches words as ST50 says | Indexer |
| ST25 | `search` returns the nodes whose name, qualified name, doc string or signature match `text` in the full-text index, and the routes that have a route path whose full path holds `text` in any part. Each node at most once, narrowed by `filter`, at most `limit`. The result has no set order ([store-port](./store-port.md#behaviour)) | Indexer |

## Behaviour

**By name.** `search("Invoice", &NodeFilter::default(), 20)` on the seeded `acme()` holds Class `Invoice` of `shared-api`.

**By kind.** With `filter.kinds` `[Function]`, the same text gives no class.

**By project.** With `filter.project` `billing-api`, a node of `shared-api` is not returned.

**By full path.** `search("/v1/invoices", ..)` holds billing's route `GET /{invoice_id}`, whose route path is `GET /v1/invoices/{invoice_id}`. A route whose local path alone does not hold the text is still found through its full path.

**No order, and the bound.** `search` returns a set of nodes: no order is promised. The `queries` module ranks them (exact name match first, then location order) and cuts to its own limit after ranking, so it must not ask for the cut it shows. It passes `limit` `usize::MAX`, which asks for every match (the SQLite adapter clamps it to `i64::MAX` for `LIMIT`), and the store keeps no match back. A smaller `limit` is a hard cap on the store's result, applied to an arbitrary subset of the matches, and a caller that passes one accepts that the cut is unranked. With `limit` `1`, at most one node is returned.

**No match.** An empty `Vec`, not an error.

## Errors

None beyond the reads' common errors in [store-port](./store-port.md#errors).

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `search_matches_token_prefixes` | Store | On a store holding Class `Invoice`, Class `InvoiceRow` and Function `invoice_repo`, `search("Invoice", default, 20)` holds all three, and `search("invoice", ..)` holds the same three (ST50) |
| `search_does_not_match_inside_a_token` | Store | On the same store, `search("voice", default, 20)` is empty (ST50) |
| `search_requires_every_word` | Store | On the same store, `search("invoice row", default, 20)` holds exactly Class `InvoiceRow`, and `search("invoice zzzz", ..)` is empty (ST50) |
| `search_treats_text_as_plain_words` | Store | `search("a\"b", ..)`, `search("inv*", ..)`, `search("NEAR(a b)", ..)` and `search("\"", ..)` each return `Ok` (an empty `Vec` or matches, never an error) (ST51) |
| `search_finds_by_name` | Store | `search("Invoice", default, 20)` holds Class `Invoice` (ST25) |
| `search_finds_by_doc` | Store | A function whose doc string holds `idempotent` is found by `search("idempotent", ..)` (ST25) |
| `search_filters_by_kind` | Store | With `kinds` `[Function]`, `search("Invoice", ..)` holds no `Class` (ST25) |
| `search_filters_by_project` | Store | With `project` `billing-api`, every node returned has scope `Project(billing-api)` (ST25) |
| `search_finds_route_by_full_path` | Store | `search("/v1/invoices", default, 20)` holds billing's route `GET /{invoice_id}` (ST25) |
| `search_respects_the_limit` | Store | `search("invoice", default, 1)` has at most one node (ST25) |
| `search_with_unbounded_limit_returns_every_match` | Store | `search("invoice", default, usize::MAX)` holds every node of `acme()` whose name, qualified name, doc string or signature matches, compared as a set, so that ranking can run before any cut (ST25) |
| `search_returns_each_node_once` | Store | A route found by both its name and its full path appears once (ST25) |
| `search_without_match_is_empty` | Store | `search("zzzz", default, 20)` is empty |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Ranking for an AI tool, budgets, and what `query` prints | `queries` ([search](../queries/search.md)) | The store returns nodes |

## Open questions

| Question | Blocks |
|---|---|
| Does a full-path match honour `filter.kinds` when the kinds do not include `Route`? | ST25 |
