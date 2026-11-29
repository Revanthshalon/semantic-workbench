# Feature: Search

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q1`
Depends on: [query-results](./query-results.md), [budgets](./budgets.md)

## Objective

`search` finds nodes by name, with filters for kind and project, and returns locations, not source. A route is found by its name, such as `GET /{invoice_id}`, and by any of its full paths, such as `/v1/invoices/{invoice_id}`. The command is `workbench query` and the UTCP tool is `search` (ADR 0009). When it is done, `search` returns ranked matches within its limit, and an empty list when nothing matches. How the full-text index tokenises the text is [full-text-search](../storage/full-text-search.md)'s.

## Interface

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct SearchResult { pub matches: Vec<Location> }

pub async fn search<S: GraphStore, F: Files>(
    ctx: &QueryContext<S, F>, text: &str, filter: NodeFilter, limit: Option<u32>,
) -> Result<Answer<SearchResult>, QueryError>;
```

`NodeFilter { kinds: Vec<NodeKindName>, project: Option<ProjectId> }` is the store's ([store-port](../storage/store-port.md)). An empty `kinds` means every kind. The store's full-text search over `name`, `qualified_name`, `doc` and `signature`, and its match on route paths, serve it ([full-text-search](../storage/full-text-search.md)). `limit` is clamped as [budgets](./budgets.md) says: 10 by default, 1 to 100.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY21 | Matches are ranked: a node whose name equals the text first, then a node whose name starts with the text, then the rest. Within each group, matches are ordered by qualified name | Command |
| QY22 | `filter.kinds` keeps only nodes of those kinds. `filter.project` keeps only nodes in that project's scope, so a node in a `Stack` or `Workspace` scope never matches a project filter | Command |
| QY23 | A route matches by its name and by the full path of any of its route paths | Command |

## Behaviour

**A class.** `Invoice` gives one match, Class `Invoice` in `shared-api`.

**Kind and project.** `api` with kind `Service` gives two matches, the `api` services of stacks `billing-api` and `ledger`. Adding project `billing-api` gives none, since a service has a stack scope (QY22).

**Ranking.** For `api`, the nodes named `api` come before `api.py` (QY21).

**A route by full path.** `/v1/invoices` with kind `Route` finds `GET /{invoice_id}`, through its route path `GET /v1/invoices/{invoice_id}` (QY23).

**Nothing.** A text no node matches gives empty `matches`, `truncated == None`, and no error ([QY4](./query-results.md#rules)).

**Over the limit.** More matches than `limit`: the first `limit` in rank order, and `truncated` is `more than <limit> matches` ([QY2](./query-results.md#rules)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Never indexed | `QueryError::Store(StoreError::NotIndexed)` ([QY5](./query-results.md#rules)) | `n/a` |
| The store fails | `QueryError::Store(error)` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `search_finds_invoice` | Unit | One match, Class `Invoice` in `shared-api` |
| `search_filters_by_kind_and_project` | Unit | `api` with kind `Service` gives two matches, Service `api` of stacks `billing-api` and `ledger`; adding project `billing-api` gives none (QY22) |
| `exact_name_comes_first` | Unit | For `api`, the nodes named `api` precede `api.py` (QY21) |
| `search_with_no_match_is_empty_not_an_error` | Unit | `matches` is empty and `truncated == None` (QY4) |
| `search_over_the_limit_is_truncated` | Unit | With `limit = 1` for `api`: one match, and `truncated == Some("more than 1 matches")` (QY2) |
| `search_finds_a_route_by_its_full_path` | Unit | `/v1/invoices` finds `GET /{invoice_id}` (QY23) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Search by meaning (`Q9`) | Later | Not designed |

## Open questions

| Question | Blocks |
|---|---|
| Whether "equals" and "starts with" in QY21 compare case-sensitively | QY21 for `invoice` against `Invoice` |
