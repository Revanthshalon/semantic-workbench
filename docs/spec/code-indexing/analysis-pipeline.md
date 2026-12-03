# Feature: Analysis pipeline

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I1`
Depends on: [incremental-indexing](./incremental-indexing.md), [name-lookup](./name-lookup.md), [cross-project-imports](./cross-project-imports.md), [re-exports](./re-exports.md), [receiver-resolution](./receiver-resolution.md), [class-hierarchy](./class-hierarchy.md), [stub-files](./stub-files.md), [pytest-fixtures](./pytest-fixtures.md), [framework-probe](./framework-probe.md), [flow-types](./flow-types.md), [flow-text](./flow-text.md), [route-paths](./route-paths.md), [http-call-matching](./http-call-matching.md), [reach](./reach.md), [message-matching](./message-matching.md), [command-matching](./command-matching.md)

## Objective

An index reads files in stage 1 and then analyses the finished graph in stage 2, inside one transaction. This feature fixes the order of the steps, what runs again at every index, what stage 2 hands the store, and how the module keeps the Indexer rules graph-model defines for stage 2 results. Its tests are where those rules are proven. When it is done, every index runs 2a to 2f in order over the whole graph, writes their results in place of the last index's, and gives the same output for the same files.

## Interface

```rust
// src/use_cases/index/analysis.rs
pub struct StageTwoInput<'a> {
    pub graph: &'a Graph,                               // from `IndexWriter::graph()`: every node, edge, reference and record, including stage 1's uncommitted writes
    pub services: &'a [ServiceProgram],                 // from workspace-indexing, see command-matching
    pub import_names: &'a ImportNames,
    pub flow_rounds: FlowRounds,                        // analysis.flow_rounds
}

pub struct StageTwoOutput {
    pub resolved: Vec<(ReferenceId, Edge)>,             // 2a: each resolved reference and the edge it gives
    pub dropped: Vec<ReferenceId>,                      // 2a: Overrides references with no target: marked resolved, no edge (R4)
    pub flow_edges: Vec<Edge>,
    pub flow_resolved: Vec<ReferenceId>,
    pub inferred_types: Vec<InferredType>,
    pub route_paths: Vec<RoutePath>,
    pub requests: Vec<Edge>,
    pub unmatched_http_calls: Vec<UnmatchedHttpCall>,
    pub reach: Vec<Reach>,
    pub message_edges: Vec<Edge>,                       // Sends and Receives
    pub unmatched_messages: Vec<UnmatchedMessage>,
    pub payloads: Vec<MessagePayload>,
    pub invokes: Vec<Edge>,
    pub warnings: Vec<Warning>,
}

pub fn analyse(input: StageTwoInput<'_>) -> StageTwoOutput;
```

`StageTwoInput.graph` is filled by `IndexWriter::graph`, which reads inside the open index transaction and so sees stage 1's writes before they are committed ([store-port](../storage/store-port.md)). The store writes the output as [stage-two-results](../storage/stage-two-results.md) and [resolving-references](../storage/resolving-references.md) set out, inside the index's one transaction ([index-transaction](../storage/index-transaction.md), [X5](../ground-rules/one-index-at-a-time.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| SP1 | An index runs in this order: the workspace layer; stage 1 for every file to be read ([PI5](./incremental-indexing.md)); then stage 2: 2a (clear every earlier resolution, then resolve every stored reference again), the app check ([FW4](./framework-probe.md)), 2b (types and text), 2c (route paths), 2d (HTTP calls), 2e (reach), 2f (messages, then commands). Each step uses the output of the steps before it | Indexer |
| SP2 | 2a runs over every reference in the store at every index, those of files not read in this run included, after every file is in. It starts with `IndexWriter::clear_resolutions()`, which deletes every edge with `stage = '2a'` and marks every reference unresolved again, so a change to one file can change the resolution of a reference in another. `clear_resolutions()` runs before `IndexWriter::graph()` fills `StageTwoInput.graph`, so `graph.references` holds every reference. 2b to 2f run in full at every index, over the whole graph | Indexer |
| SP3 | Stage 2 reads no file. Everything it needs is in the graph and the services' command lines and programs | Indexer |
| SP4 | Stage 2's results replace the last index's: every inferred type, reach record, route path, unmatched HTTP call, unmatched message, payload and every edge with `resolved_by` `Flow`, `RouteMatch`, `MessageMatch` or `CommandMatch` is deleted, `flow_resolved` is cleared on every reference, and then the new results are written. This keeps [Y4](../graph-model/analysis-records.md), [H3](../graph-model/analysis-records.md), [U4](../graph-model/analysis-records.md), [M3](../graph-model/analysis-records.md), [G3](../graph-model/analysis-records.md) and [D3](../graph-model/analysis-records.md) | Indexer |
| SP5 | Each `resolved` pair is written with `IndexWriter::resolve(reference, edge)`: the edge is inserted with `stage` `2a` and the reference keeps its row, marked resolved, so it is tried again at the next index. Each id in `dropped` is written with `IndexWriter::drop_reference(id)`: the row stays, marked resolved, with no edge. `unresolved()` returns only the references not marked resolved, so after 2a it holds what no rule resolved. A `Flow`-resolved reference is marked with `flow_resolved` by `replace_analysis` and stays in `unresolved()` ([resolving-references](../storage/resolving-references.md)). Exactly one edge, with the reference's `from`, kind and site, comes from each resolved reference | Indexer |
| SP6 | Every warning stage 2 raises is added to the warnings of the index, which replace the last index's ([A3](../graph-model/warnings-and-checkouts.md)) | Indexer |
| SP7 | The same graph and inputs give an equal `StageTwoOutput`, whatever order nodes, edges, references and records are stored in | Indexer |

## Behaviour

| Step | Runs again | Cost |
|---|---|---|
| Stage 1 | Per file, by [PI5](./incremental-indexing.md) | One read per changed file |
| 2a | Over every reference, after `clear_resolutions` | Linear in references |
| 2b | In full | Linear in call sites, bindings and returns, times at most `analysis.flow_rounds` rounds |
| 2c | In full | Linear in routes, times the depth of their mounts |
| 2d | In full | Linear in HTTP call sites, times the candidate routes |
| 2e | In full | Linear in edges, times the number of roots |
| 2f | In full | Linear in message call sites and command lines, times their candidates |

**Stage 2 is replaced.** Index Acme Shop, remove `test_process`'s call to `process`, and index again: the inferred type of `r` stays (the worker's call remains), with evidence 1, and `test_services.py` no longer reaches `services.py`. Add a call that passes another class: the inferred type and its `Flow` edge are gone.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The store fails while stage 2's results are written | The store's error; the transaction rolls back and the graph is as it was ([X5](../ground-rules/one-index-at-a-time.md)) | `1` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_sp1_steps_run_in_order` | Unit | A graph whose HTTP call needs a route path built from a prefix carried by 2b gives its `Requests` edge in one index |
| `rule_sp2_reference_of_an_unread_file_resolves` | Unit | `b.py` unchanged with an unresolved reference to a name that a changed `a.py` now defines: the edge exists after the run |
| `rule_sp2_every_reference_is_resolved_again` | Store | After an index, `a.py` is changed so that the name `b.py` calls resolves to another definition: after the next index `b.py`'s one `Calls` edge ends at the new definition, and no `stage` `2a` edge of the first index remains |
| `rule_sp3_stage_two_reads_no_file` | Unit | A counting `Files` sees no read during `analyse` |
| `rule_sp4_stage_two_is_replaced` | Store | The "Stage 2 is replaced" steps above, on SQLite: evidence 2 then 1, reach of `services.py` from `test_services.py` gone, then no inferred type and no `Flow` edge (Y4, H3) |
| `rule_sp4_route_paths_are_replaced` | Store | Changing the `/v1` prefix to `/v2` and indexing again leaves only `/v2/...` route paths (U4) |
| `rule_sp4_requests_are_replaced` | Store | Removing `fetch_invoice`'s call and indexing again leaves one `Requests` edge (M3) |
| `rule_sp4_messages_are_replaced` | Store | Removing the send leaves no `Sends` edge and one payload (G3, D3) |
| `rule_sp5_resolved_reference_keeps_its_row` | Store | After 2a, each id in `resolved` is not in `unresolved()` but its row is stored, and its edge has the reference's `from`, kind, site and `stage` `2a` (R4) |
| `rule_sp5_dropped_reference_keeps_its_row` | Store | A reference in `dropped` has no edge, is not in `unresolved()`, and its row is stored |
| `incremental_index_equals_fresh_index` | Store | Index Acme Shop with two added files: `billing/audit_base.py` with `class Base` and `class Mid(Base)` with no `save`, and `billing/audit.py` with `class Leaf(Mid)` that defines `save`. `Leaf.save`'s `Overrides` reference is dropped. Add `def save(self)` to `Mid` in `audit_base.py` only and index again: the graph, every edge with its `stage` included, equals a fresh index of the edited files, and holds an `Overrides` edge from `Leaf.save` to `Mid.save` with `resolved_by` `Inherited` |
| `rule_sp5_flow_reference_is_kept` | Store | After indexing Acme Shop, the reference `r.save` is in the store with `flow_resolved == true` (R4) |
| `rule_sp6_stage_two_warnings_replace_the_last` | Store | Declaring ledger's `http` link and indexing again removes `HttpCallWithoutLink` (A3) |
| `rule_sp7_order_does_not_matter` | Unit | `analyse` on the Acme graph with its vectors reversed gives an equal output |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Running 2b to 2f only from the changed nodes outward | Later | A speed-up that gives the same graph |
| How the rows are deleted and written | `storage` ([stage-two-results](../storage/stage-two-results.md)) | The store's job |

## Open questions

| Question | Blocks |
|---|---|
| Where `FrameworkAppNotFound` sits in the order is not given; SP1 places it after 2a, when the app's node is resolved | SP1 |
