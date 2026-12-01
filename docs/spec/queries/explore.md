# Feature: Explore

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q5`
Depends on: [search](./search.md), [source-blocks](./source-blocks.md), [impact](./impact.md)

## Objective

`explore` answers a free-text question in one call. It is the command an AI tool uses most, because one answer replaces a search and many file reads. It finds the nodes the question names, in every project, and returns their complete source as written, the flow among them, including runtime links such as a topic between a publisher and a subscriber, and their blast radius as locations, all within a size budget. A file changed since the index is marked. When it is done, one `explore` about `Invoice` returns its source, the flow from billing's worker to ledger's consumer, and a blast radius that names all four projects.

## Interface

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct ExploreResult { pub sources: Vec<SourceBlock>, pub flow: Vec<Edge>, pub blast_radius: Vec<ImpactSummary> }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct ImpactSummary { pub node: Location, pub projects: Vec<ProjectId>, pub binaries: Vec<Location>, pub caller_files: Vec<Location> }

pub async fn explore<S: GraphStore, F: Files>(
    ctx: &QueryContext<S, F>, question: &str, project: Option<ProjectId>, max_files: Option<u32>,
) -> Result<Answer<ExploreResult>, QueryError>;
```

`max_files` is 8 by default, 1 to 20; the source budgets are 6,500 characters per file and 24,000 in all, fixed ([budgets](./budgets.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY46 | The entry nodes come from the words of the question that look like names: anything in backticks, anything with `_`, `.` or a capital letter inside it, and every other word of four letters or more. Each is searched as [search](./search.md) does, filtered to `project` when given. A node whose name equals a word exactly is an exact match and ranks first | Command |
| QY47 | The flow: walk one step out from the entry nodes over `Calls`, `Instantiates`, `Imports`, `Publishes`, `Subscribes` and `ConnectsTo`, and keep each edge whose two ends are both entry nodes or reached from one. `project` limits only the entry nodes; the flow and the blast radius cross projects | Command |
| QY48 | The source: nodes are taken by rank, exact matches, then other entry nodes, then nodes the flow added, and each one's source is read ([source-blocks](./source-blocks.md)) until `max_files` files, the budget per file or the budget in all is reached. `truncated` names the files left out. The blocks that are kept are returned in `sources` grouped by project, then by file, and within a file by line | Command |
| QY49 | The blast radius: `impact` runs on the five highest-ranked nodes, and keeps from each the projects and binaries reached and the first four caller files, as locations without source | Command |

## Behaviour

**Invoice.** A question naming `Invoice` gives a source block for Class `Invoice`, lines as written (QY48), and a blast radius naming `shared-api`, `billing-api`, `ledger-api` and `web-app` (QY49).

**A flow across a topic.** "how does `send_invoice` reach the ledger consumer" gives a flow holding `Publishes` and `Subscribes` on `kafka/invoice.created` (QY47).

**Ranking.** `Invoice` is read before `invoice_total` (QY46, QY48), so a budget cuts `invoice_total` first.

**Order of `sources`.** Blocks of one file are in line order, files of one project are together, and projects follow one another, as the usage guide shows (QY48). Rank decides what is kept, not where it stands.

**Limited to a project.** With `project = billing-api`, the entry nodes are billing's, and the flow still reaches `ledger-api` (QY47).

**Few files.** With `max_files = 1`: one file's source, and `truncated` names the files left out (QY48).

**Nothing found.** A question that matches nothing gives empty `sources`, `flow` and `blast_radius`, and `truncated == None` ([QY4](./query-results.md#rules)).

**Changed file.** A source block of a file edited since the index is `ChangedSinceIndex` ([QY15](./source-blocks.md#rules)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Never indexed | `QueryError::Store(StoreError::NotIndexed)` | `n/a` |
| The store fails | `QueryError::Store(error)` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `question_naming_invoice_returns_its_source` | Unit | A source block for Class `Invoice`, lines as written (QY48) |
| `flow_runs_from_worker_to_consumer_through_the_topic` | Unit | For "how does `send_invoice` reach the ledger consumer": the flow holds `Publishes` and `Subscribes` on `kafka/invoice.created` (QY47) |
| `blast_radius_names_all_four_projects` | Unit | For a question about `Invoice`, the blast radius names `shared-api`, `billing-api`, `ledger-api` and `web-app` (QY49) |
| `exact_match_ranks_before_a_partial_one` | Unit | With `max_files = 1`, the kept source is `Invoice`'s, not `invoice_total`'s (QY46, QY48) |
| `sources_are_grouped_by_project_then_file_then_line` | Unit | Blocks of `billing-api` stand together, those of one file together in line order, and the order of projects and files is the same on a second run (QY48) |
| `project_option_limits_the_entry_nodes_only` | Unit | With `project = billing-api`, the entry nodes are billing's, and the flow still reaches `ledger-api` (QY47) |
| `max_files_limits_the_source` | Unit | With `max_files = 1`: one file, and `truncated` names the files left out (QY48) |
| `question_that_matches_nothing_says_so` | Unit | Empty `sources`, and `truncated == None` (QY4) |
| `changed_file_is_marked_in_its_block` | Unit | `ChangedSinceIndex` (QY15) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| Whether `flow_runs_from_worker_to_consumer_through_the_topic` holds under QY47: the question names `send_invoice` and `consumer`, but Binary `worker`, the source of `Publishes`, is neither an entry node nor one step out from one | QY47 or the test |
| What "a capital letter inside it" means: anywhere, or not as the first letter | QY46's word extraction |
| Which words are never names (such as "does", "from"), if any | QY46 on common words |
| `invoice_total` is not in Acme Shop; the test needs it added to its fixture, or another partial match | `exact_match_ranks_before_a_partial_one` |
| What happens to a node whose source would cross the per-file budget: cut, or left out | QY48 |
| The order of `flow` and `blast_radius`, and whether the five nodes of QY49 count only nodes that have source | QY3 for `explore`, QY49 |
| The fields of `ImpactSummary`: the sources name what it keeps, not its type | `ImpactSummary` |
