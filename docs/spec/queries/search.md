# Feature: Search

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q1`
Depends on: [query-results](./query-results.md), [budgets](./budgets.md)

## Objective

`search` finds nodes by name, with filters for kind and project, and returns locations, not source. A route is found by its name, such as `GET /{invoice_id}`, and by any of its full paths, such as `/v1/invoices/{invoice_id}`. The command is `workbench query` and the UTCP tool is `search` (ADR 0009). When it is done, `search` returns ranked matches within its limit, and an empty list when nothing matches. How a text matches a node (token prefixes, case-insensitive, names split on `_`, `.` and camelCase) is [full-text-search](../storage/full-text-search.md)'s rule; this feature does not restate it.

## Interface

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct SearchResult { pub matches: Vec<Location> }

pub fn search<S: GraphStore, F: Files>(
    ctx: &QueryContext<S, F>, text: &str, filter: NodeFilter, limit: Option<u32>,
) -> Result<Answer<SearchResult>, QueryError>;
```

`NodeFilter { kinds: Vec<NodeKindName>, project: Option<ProjectId> }` is the store's ([store-port](../storage/store-port.md)). An empty `kinds` means every kind. The store's full-text search over `name`, `qualified_name`, `doc` and `signature`, and its match on route paths, serve it ([full-text-search](../storage/full-text-search.md)). `limit` is clamped as [budgets](./budgets.md) says: 10 by default, 1 to 100. `search` calls the store's `search` with a limit of `usize::MAX`, so the store returns every match; the use case ranks them and then cuts to `limit`. A store that cut first would keep arbitrary matches, because its result has no order ([QY2](./query-results.md#rules)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY21 | Matches are ranked: a node whose name equals the text first, then a node whose name starts with the text, then the rest. Within each group, matches are in the location order ([QY3](./query-results.md#rules)). The ranking is done before the cut to `limit`, on every match the store returned | Command |
| QY22 | `filter.kinds` keeps only nodes of those kinds. `filter.project` keeps only nodes in that project's scope, so a node in a `Stack` or `Workspace` scope never matches a project filter | Command |
| QY23 | A route matches by its name and by the full path of any of its route paths | Command |

## Behaviour

**A name.** `Invoice` with no kind filter and `limit = 100` ranks first the six nodes named exactly `Invoice`: five `Import` nodes and Class `Invoice` in `shared-api`. Many more nodes match by prefix, such as `InvoiceRow`, and follow them (QY21).

**A class.** `Invoice` with kind `Class` gives four matches, in this order: Class `Invoice` in `shared-api` (name equals), then `InvoiceRow`, `InvoiceIn` and `InvoiceRepo` of `billing-api` (name starts with).

**Kind and project.** `api` with kind `Service` gives two matches, the `api` services of stacks `billing-api` and `ledger`. Adding project `billing-api` gives none, since a service has a stack scope (QY22).

**Ranking.** For `api`, the four nodes named `api` come before `api.py` (QY21). Among them, the two Binaries come before the two Services, because project scopes sort before stack scopes ([QY3](./query-results.md#rules)).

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
| `search_finds_invoice` | Unit | `Invoice`, no kind filter, `limit = 100`: the first six matches are, in this order, `Import` `billing.outbox.Invoice` (`src/billing/outbox.py` line 7), `Import` `billing.routes.invoices.Invoice` (`src/billing/routes/invoices.py` line 8), `Import` `billing.worker.Invoice` (`src/billing/worker.py` line 9), `Import` `ledger.clients.Invoice` (`src/ledger/clients.py` line 3), `Import` `ledger.consumer.Invoice` (`src/ledger/consumer.py` line 5), Class `shared_api.models.Invoice` (`src/shared_api/models.py`). Every one of them has the name `Invoice`; `search` returns every kind by default, `Import` included (QY21) |
| `search_filters_by_kind_and_project` | Unit | `api` with kind `Service` gives two matches, Service `api` of stacks `billing-api` and `ledger`; adding project `billing-api` gives none (QY22) |
| `exact_name_comes_first` | Unit | For `api`, the nodes named `api` precede `api.py` (QY21) |
| `search_orders_a_group_by_location` | Unit | `Invoice` with kind `Class`: exactly four matches. Class `Invoice` of `shared-api` first (name equals); then `InvoiceRow` (`src/billing/models.py` line 7), `InvoiceIn` (line 15) and `InvoiceRepo` (`src/billing/repo.py`), in that order (name starts with); the order is not alphabetical (QY21) |
| `search_ranks_exact_matches_across_scopes_in_location_order` | Unit | `api` with kinds `Service` and `Binary`: Binary `api` of `billing-api`, Binary `api` of `ledger-api`, Service `api` of stack `billing-api`, Service `api` of stack `ledger`, in that order: project scopes before stack scopes (QY21, QY3) |
| `search_ranks_before_it_cuts` | Unit | `Invoice` with kind `Class` and `limit = 1`, on a `ReversedStore` ([queries/README](./README.md#testing-strategy)): the one match is Class `Invoice`, `truncated == Some("more than 1 matches")`, and the wrapper saw `limit == usize::MAX` (QY2, QY21) |
| `search_with_no_match_is_empty_not_an_error` | Unit | `matches` is empty and `truncated == None` (QY4) |
| `search_over_the_limit_is_truncated` | Unit | With `limit = 1` for `api` and kinds `Service` and `Binary`: one match, Binary `api` of `billing-api`, and `truncated == Some("more than 1 matches")` (QY2) |
| `search_finds_a_route_by_its_full_path` | Unit | `/v1/invoices` finds `GET /{invoice_id}` (QY23) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Search by meaning (`Q9`) | Later | Not designed |

## Open questions

| Question | Blocks |
|---|---|
| Whether "equals" and "starts with" in QY21 compare case-sensitively | QY21 for `invoice` against `Invoice` |
