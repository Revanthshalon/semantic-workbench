# Feature: JSON output

Status: draft
Module: [`command-line`](./README.md)
Capabilities: `U8`
Depends on: [command-tree](./command-tree.md). Other modules: [queries/query-results](../queries/query-results.md)

## Objective

`--json` gives a program the same answer a person reads, as one JSON document. The UTCP manual makes every tool call a `workbench` command with `--json`, so the field names printed here are the contract an AI tool relies on, and a UTCP client captures standard error with the result, so a successful `--json` run must keep standard error empty ([X2](../ground-rules/output-streams.md)). When it is done, every query command with `--json` prints exactly one pretty-printed JSON document of its `Answer`, with `result`, `freshness` and `truncated` at the top.

## Interface

**Commands that print JSON** with `--json`: `status`, `explore`, `node`, `node --file`, `query`, `callers`, `callees`, `impact`, `impact --tests`, `neighbors`, `files`, `deps`.

| Command | JSON of |
|---|---|
| `query` | `Answer<SearchResult>` |
| `node` | `Answer<NodeView>` |
| `node --file` | `Answer<FileView>` |
| `callers`, `callees` | `Answer<CallList>` |
| `neighbors` | `Answer<NeighborsResult>` |
| `impact` | `Answer<ImpactResult>` |
| `impact --tests` | `Answer<TestList>` |
| `explore` | `Answer<ExploreResult>` |
| `files` | `Answer<FileList>` |
| `deps` | `Answer<DependencyList>` |
| `status` | `Answer<StatusReport>` |

The top level of every document:

```json
{
  "result": { },
  "freshness": { "indexed_at": "…", "changed_files": 0, "moved_projects": [] },
  "truncated": null
}
```

Every type is owned by [queries/query-results](../queries/query-results.md) and derives `serde::Serialize`; this feature prints it and adds no field.

```rust
/// The JSON text of an answer: `serde_json::to_string_pretty`, then a newline.
pub fn json<T: serde::Serialize>(answer: &Answer<T>) -> Result<String, serde_json::Error>;
```

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CL28 | With `--json`, a query command writes to standard output exactly one JSON document: `serde_json::to_string_pretty` of its `Answer`, followed by one newline, and no text output | Command |
| CL29 | The document's top-level keys are `result`, `freshness` and `truncated`. `truncated` is `null` for a complete answer and a string otherwise | Command |
| CL30 | The JSON field names are the field names of the result types, unchanged. Renaming one is a breaking change to the UTCP manual and is made in the same change as the manual | Review |
| CL31 | `status --json` on a store that was never indexed prints its `Answer<StatusReport>` with `freshness.indexed_at` `null`, and exits `0` | Command |

## Behaviour

**`impact`.** `workbench impact shared-api:shared_api.models.Invoice --json` on Acme Shop prints one JSON document. Parsed, it has `result.by_project` with four entries, `freshness.changed_files == 0`, and `truncated == null`. Standard error is empty ([X2](../ground-rules/output-streams.md)) (CL28, CL29).

**`impact --tests`.** `workbench impact billing-api:billing.routes.invoices.get_invoice --tests --json` prints a document whose `result.tests[0].id` is `tests/test_api.py::test_get_invoice`.

**A cut answer.** `workbench query a --limit 1 --json` on Acme Shop prints a document whose `truncated` is a string saying what was left out (CL29).

**Never indexed.** `workbench status --json` before the first index prints a document with `freshness.indexed_at == null`, exit `0` (CL31). `workbench impact x --json` there exits `1` ([wiring](./wiring.md)).

**`-v`.** `workbench files --json -v` prints the same standard output as without `-v`; it may write messages to standard error ([X2](../ground-rules/output-streams.md)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Serialising the answer fails | `Outcome::Failed` with `serde_json`'s message | `1` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `json_output_parses_and_has_freshness` | Binary | `impact shared-api:shared_api.models.Invoice --json` on the indexed fixture: standard output parses as one JSON value with keys `result`, `freshness` and `truncated` (CL28, CL29) |
| `json_is_pretty_and_ends_in_a_newline` | Unit | `json` of a hand-built `Answer` equals `serde_json::to_string_pretty` of it plus `"\n"` (CL28) |
| `complete_answer_has_null_truncated` | Unit | `truncated == None` gives `"truncated": null` (CL29) |
| `every_query_command_prints_one_json_document` | Binary | Each of the twelve forms in the table, with `--json`, on the indexed fixture: standard output parses as exactly one JSON value (CL28) |
| `tests_json_lists_pytest_ids` | Binary | `impact billing-api:billing.routes.invoices.get_invoice --tests --json`: `result.tests[0].id == "tests/test_api.py::test_get_invoice"` |
| `status_json_before_index_is_not_an_error` | Binary | Exit `0`, and `freshness.indexed_at` is `null` (CL31) |
| [`json_success_writes_nothing_to_standard_error`](../ground-rules/output-streams.md) | Binary | Each query command with `--json`, without `-v`: standard error is empty ([X2](../ground-rules/output-streams.md)) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| What `--json` does on `init`, `skills link`, `check`, `index` and `manual`: print a JSON report, be accepted and ignored, or be refused? A ground-rules test runs `index --json`, so it is at least accepted there | CL28 for those commands, [wiring](./wiring.md) |
| On a failure with `--json`, is standard output empty and the message on standard error only, or is there a JSON error document? | Exit-1 behaviour of every `--json` call, the UTCP manual |
| How enums and ids are written in JSON: storage names in snake_case (`tree_sitter`), or Rust variant names (`TreeSitter`); a `NodeId` as 16 hex characters | CL30, the UTCP manual's tool descriptions |
