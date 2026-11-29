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
    pub graph: &'a Graph,                               // every node, edge, reference and record after stage 1
    pub services: &'a [ServiceProgram],                 // from workspace-indexing, see command-matching
    pub import_names: &'a ImportNames,
    pub flow_rounds: FlowRounds,                        // analysis.flow_rounds
}

pub struct StageTwoOutput {
    pub resolved: Vec<(ReferenceId, Edge)>,             // 2a: each resolved reference and the edge that replaces it
    pub dropped: Vec<ReferenceId>,                      // 2a: Overrides references removed with no edge (R4)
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

The store writes the output as [stage-two-results](../storage/stage-two-results.md) and [resolving-references](../storage/resolving-references.md) set out, inside the index's one transaction ([index-transaction](../storage/index-transaction.md), [X5](../ground-rules/one-index-at-a-time.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| SP1 | An index runs in this order: the workspace layer; stage 1 for every file to be read ([PI5](./incremental-indexing.md)); then stage 2: 2a (resolve every unresolved reference), the app check ([FW4](./framework-probe.md)), 2b (types and text), 2c (route paths), 2d (HTTP calls), 2e (reach), 2f (messages, then commands). Each step uses the output of the steps before it | Indexer |
| SP2 | 2a tries every unresolved reference in the store, including those of files not read in this run, after every file is in (storage-model.md: stage 2 runs "after every file is in and every reference has been tried"). 2b to 2f run in full at every index, over the whole graph | Indexer |
| SP3 | Stage 2 reads no file. Everything it needs is in the graph and the services' command lines and programs | Indexer |
| SP4 | Stage 2's results replace the last index's: every inferred type, reach record, route path, unmatched HTTP call, unmatched message, payload and every edge with `resolved_by` `Flow`, `RouteMatch`, `MessageMatch` or `CommandMatch` is deleted, `flow_resolved` is cleared on every reference, and then the new results are written. This keeps [Y4](../graph-model/analysis-records.md), [H3](../graph-model/analysis-records.md), [U4](../graph-model/analysis-records.md), [M3](../graph-model/analysis-records.md), [G3](../graph-model/analysis-records.md) and [D3](../graph-model/analysis-records.md) | Indexer |
| SP5 | Each resolved reference is replaced by exactly one edge, an `Overrides` reference with no target is removed, and a `Flow`-resolved reference is kept and marked, as [R4](../graph-model/unresolved-references.md) says | Indexer |
| SP6 | Every warning stage 2 raises is added to the warnings of the index, which replace the last index's ([A3](../graph-model/warnings-and-checkouts.md)) | Indexer |
| SP7 | The same graph and inputs give an equal `StageTwoOutput`, whatever order nodes, edges, references and records are stored in | Indexer |

## Behaviour

| Step | Runs again | Cost |
|---|---|---|
| Stage 1 | Per file, by [PI5](./incremental-indexing.md) | One read per changed file |
| 2a | Over every unresolved reference | Linear in references |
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
| `rule_sp3_stage_two_reads_no_file` | Unit | A counting `Files` sees no read during `analyse` |
| `rule_sp4_stage_two_is_replaced` | Store | The "Stage 2 is replaced" steps above, on SQLite: evidence 2 then 1, reach of `services.py` from `test_services.py` gone, then no inferred type and no `Flow` edge (Y4, H3) |
| `rule_sp4_route_paths_are_replaced` | Store | Changing the `/v1` prefix to `/v2` and indexing again leaves only `/v2/...` route paths (U4) |
| `rule_sp4_requests_are_replaced` | Store | Removing `fetch_invoice`'s call and indexing again leaves one `Requests` edge (M3) |
| `rule_sp4_messages_are_replaced` | Store | Removing the send leaves no `Sends` edge and one payload (G3, D3) |
| `rule_sp5_resolved_reference_is_replaced_by_one_edge` | Unit | Each id in `resolved` is gone from the store and its edge has the reference's `from`, kind and site (R4) |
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
