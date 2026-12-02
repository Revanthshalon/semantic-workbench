# Feature: JSON output

Status: draft
Module: [`command-line`](./README.md)
Capabilities: `U8`
Depends on: [command-tree](./command-tree.md). Other modules: [queries/query-results](../queries/query-results.md)

## Objective

`--json` gives a program the same answer a person reads, as one JSON document. The UTCP manual makes every tool call a `workbench` command with `--json`, so the field names printed here are the contract an AI tool relies on, and a UTCP client captures standard error with the result, so a successful `--json` query must keep standard error empty ([X2](../ground-rules/output-streams.md)). `index --json` prints its summary as a JSON object. When it is done, every query command with `--json` prints exactly one pretty-printed JSON document of its `Answer`, with `result`, `freshness` and `truncated` at the top, and `index --json` prints one JSON object of its `IndexSummary`.

## Interface

**Commands that print JSON** with `--json`: `status`, `explore`, `node`, `node --file`, `query`, `callers`, `callees`, `impact`, `impact --tests`, `neighbors`, `files`, `deps`, and `index` (below).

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
  "freshness": { "indexed_at": "…", "changed_files": 0, "new_files": 0 },
  "truncated": null
}
```

**`index --json`** prints the `IndexSummary` of [workspace-indexing/index-workspace-layer](../workspace-indexing/index-workspace-layer.md) as one pretty-printed JSON object, with the field names of the type: `files_read`, `files_skipped`, `nodes`, `edges`, `warnings` (each a `Warning` with `code`, `subject` and `message`) and `failed_files` (each a `FileRef` with `project` and `path`). It has no `result`, `freshness` or `truncated`, because it is not an `Answer`. On Acme Shop, after the workspace layer is indexed:

```json
{
  "files_read": 0,
  "files_skipped": 0,
  "nodes": 27,
  "edges": 54,
  "warnings": [
    { "code": "…", "subject": "…", "message": "…" }
  ],
  "failed_files": []
}
```

The values of `warnings` are shown as `…`: how a `WarningCode` and a `NodeId` are written is an open question below.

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
| CL48 | With `--json`, `index` writes its `IndexSummary` to standard output as one pretty-printed JSON object followed by one newline, and nothing else to standard output. Standard error keeps the progress lines and messages, as without `--json`. On a configuration failure it writes the problems to standard error, writes nothing to standard output and exits `1` | Command |

## Behaviour

**`impact`.** `workbench impact shared-api:shared_api.models.Invoice --json` on Acme Shop prints one JSON document. Parsed, it has `result.by_project` with four entries, `freshness.changed_files == 0`, and `truncated == null`. Standard error is empty ([X2](../ground-rules/output-streams.md)) (CL28, CL29).

**`impact --tests`.** `workbench impact billing-api:billing.routes.invoices.get_invoice --tests --json` prints a document whose `result.tests[0].id` is `tests/test_api.py::test_get_invoice`.

**A cut answer.** `workbench query a --limit 1 --json` on Acme Shop prints a document whose `truncated` is a string saying what was left out (CL29).

**Never indexed.** `workbench status --json` before the first index prints a document with `freshness.indexed_at == null`, exit `0` (CL31). `workbench impact x --json` there exits `1` ([wiring](./wiring.md)).

**`index`.** `workbench index --json` on Acme Shop writes one JSON object on standard output, with `nodes` and `edges` and the other fields of `IndexSummary`, and the progress lines on standard error, and exits `0` (CL48). With a configuration that breaks a rule, it writes the problems to standard error, nothing to standard output, and exits `1`.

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
| `index_json_prints_summary_on_stdout` | Binary | `index --json` on a copy of the Acme Shop fixture: exit `0`, standard output parses as one JSON object whose keys are exactly `files_read`, `files_skipped`, `nodes`, `edges`, `warnings` and `failed_files`, and `nodes` and `edges` equal the counts of the stored graph (CL48) |
| `index_json_keeps_progress_on_standard_error` | Binary | The same run: standard output holds only the JSON object, and standard error is not empty (CL48) |
| `index_json_config_failure_writes_nothing_to_stdout` | Binary | `index --json` on a fixture whose `.workbench/config.yml` breaks a rule: exit `1`, standard output is empty, standard error names the problem (CL48) |
| [`json_success_writes_nothing_to_standard_error`](../ground-rules/output-streams.md) | Binary | Each query command with `--json`, without `-v`: standard error is empty ([X2](../ground-rules/output-streams.md)) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| What `--json` does on `init`, `skills link`, `check` and `manual`: print a JSON report, be accepted and ignored, or be refused? (`index` is decided: CL48. `manual` already prints JSON.) | CL28 for those commands, [wiring](./wiring.md) |
| On a failure of a query command with `--json`, is standard output empty and the message on standard error only, or is there a JSON error document? (`index` is decided: standard output empty, CL48.) | Exit-1 behaviour of every `--json` query call, the UTCP manual |
| How enums and ids are written in JSON: storage names in snake_case (`tree_sitter`), or Rust variant names (`TreeSitter`); a `NodeId` as 16 hex characters | CL30, the UTCP manual's tool descriptions |
| `IndexSummary` does not yet include `CodeSummary` (files parsed, failed files); the feature that owns the full index run adds those fields | `index --json` field list |
