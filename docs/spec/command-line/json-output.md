# Feature: JSON output

Status: draft
Module: [`command-line`](./README.md)
Capabilities: `U8`
Depends on: [command-tree](./command-tree.md). Other modules: [queries/query-results](../queries/query-results.md)

## Objective

`--json` gives a program the same answer a person reads, as one JSON document. The UTCP manual makes every tool call a `workbench` command with `--json`, so the field names printed here are the contract an AI tool relies on, and a UTCP client captures standard error with the result, so a successful `--json` query must keep standard error empty ([X2](../ground-rules/output-streams.md)). Every other command with `--json` prints one JSON object too: `index` its `IndexSummary`, `init` its `InitReport`, `check` its problems and notices, and `skills link` its `LinkReport`. `manual` ignores `--json`, because its output is already JSON. When it is done, every query command with `--json` prints exactly one pretty-printed JSON document of its `Answer`, with `result`, `freshness` and `truncated` at the top, and each of the other four prints its one JSON object.

## Interface

**Commands that print JSON** with `--json`: `status`, `explore`, `node`, `node --file`, `query`, `callers`, `callees`, `impact`, `impact --tests`, `neighbors`, `files`, `deps`, `index`, `init`, `check` and `skills link` (below). `manual` accepts `--json` and ignores it.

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

**`index --json`** prints the merged `IndexSummary` of [wiring](./wiring.md#interface) as one pretty-printed JSON object, with the field names of the type: `files_read`, `files_skipped`, `nodes`, `edges`, `warnings` (each a `Warning` with `code`, `subject` and `message`) and `failed_files` (each a `FileRef` with `project` and `path`). It has no `result`, `freshness` or `truncated`, because it is not an `Answer`. On Acme Shop, indexed fresh into an empty store (CL52):

```json
{
  "files_read": 21,
  "files_skipped": 0,
  "nodes": 178,
  "edges": 287,
  "warnings": [
    { "code": "…", "subject": "…", "message": "…" }
  ],
  "failed_files": []
}
```

The values of `warnings` are shown as `…`: each is written as [How each type is written](#how-each-type-is-written) says.

**`init --json`** prints its `InitReport` as one pretty-printed JSON object followed by one newline. Its fields are `root`, `written` and `kept`. Each path is a string with `/` separators: `root` is the absolute workspace folder, and `written` and `kept` are relative to it. With `--enable-shared-skills`, the object also holds `skills`, the `LinkReport` of `skills link` below, and without it `skills` is `null`. On Acme Shop, in an empty folder `/home/you/acme/workspace`:

```json
{
  "root": "/home/you/acme/workspace",
  "written": [
    ".workbench/config.yml",
    ".workbench/.gitignore",
    ".workbench/skills/workbench/SKILL.md",
    ".workbench/skills/python/SKILL.md",
    ".workbench/ops/config.yml",
    ".workbench/ops/contexts/testing.yml",
    ".workbench/ops/contexts/staging.yml",
    ".workbench/ops/contexts/production.yml"
  ],
  "kept": [],
  "skills": null
}
```

**`check --json`** prints `{ "problems": [...], "notices": [...] }`. `notices` is the `Config.notices` strings. `problems` holds each `ConfigProblem` as `{"rule": "CF6", "field": "..", "message": ".."}`, but `check` reports problems only by failing, and a failure prints no JSON ([CL54](#rules)), so on exit `0` `problems` is always `[]`. The key stays so that the shape does not change if a later release reports problems and exits `0`. On Acme Shop: `{ "problems": [], "notices": [] }`. On `templates/config.yml`, `notices` holds the three notices of [reserved-sections](../configuration/reserved-sections.md#errors).

**`skills link --json`** prints its `LinkReport` as `{ "linked": [...], "kept": [...], "conflicts": [...] }`, each path a string relative to the workspace root, with `/` separators. On Acme Shop after `init`:

```json
{
  "linked": [
    ".claude/skills/python",
    ".claude/skills/workbench",
    ".github/skills/python",
    ".github/skills/workbench"
  ],
  "kept": [],
  "conflicts": []
}
```

Every result type is owned by the `queries` feature that returns it and derives `serde::Serialize`; the domain types they hold are owned by [graph-model](../graph-model/README.md) and derive it too. This feature prints them, adds no field, and owns the one table of how each is written.

### How each type is written

Field names are the Rust field names. The encodings follow `examples/acme-shop/SCHEMA.md`, so `examples/acme-shop/site/graph.json` is the reference output. A struct is a JSON object with all its fields, in the order declared; an `Option` is `null` when absent, never left out; a `Vec` is an array; a `u32`, `u64` or `i64` is a JSON number.

| Type | JSON |
|---|---|
| Every fieldless enum: `NodeKindName`, `EdgeKindName`, `Provenance`, `Resolution`, `HttpMethod`, `Language`, `DependencyManager`, `DependencyScope`, `Protocol`, `Visibility`, `ParamSource`, `FrameworkSource`, `MessageDirection`, `WarningCode`, `SourceState`, `Side` | The snake-case storage name, a string: `"tree_sitter"`, `"external_service"`, `"type_alias"`, `"cross_project"`, `"self_member"`, `"get"`. One name is not the plain snake case of its variant: `HttpMethod::WebSocket` is `"websocket"` |
| `NodeId`, `ReferenceId` | A string of 16 lowercase hex characters: `"9f2c41d07ab35e18"` |
| `ContentHash` | A string of 64 lowercase hex characters |
| `ProjectId`, `ComposeName`, `Name`, `QualifiedName`, `CommitId` | A string, as held |
| `RelPath` | A string with `/` separators, as held: `"src/billing/api.py"`, `"../billing-api/docker-compose.yml"` |
| `Line` | A number from 1. `Column`: a number from 0 |
| `Span` | `{"start_line": 14, "start_column": 0, "end_line": 15, "end_column": 70}` |
| `Site` | `{"path": "src/billing/worker.py", "line": 9, "column": 0}` |
| `Scope` | `{"type": "project", "name": "billing-api"}`, `{"type": "stack", "name": "ledger"}`, and for the workspace `{"type": "workspace", "name": null}` |
| `Origin` | `{"type": "parsed", "path": <RelPath>, "span": <Span>}` or `{"type": "declared"}` |
| `Template` | `{"parts": [{"text": "/v1/invoices/"}, {"hole": "invoice_id"}, {"unknown": true}]}` |
| `Node` | `{"id", "kind", "name", "qualified_name", "scope", "origin", "data"}`. `kind` is the `NodeKindName`. It has no `ordinal` and no `layer`: `graph.json` has them, a `Node` does not |
| `Node` `data` | `null` for a kind with none: `Import`, `EnumMember`, `Export`, `Workspace`, `Stack`, `Network`, `Topic`, `Queue`. `File`, `Module`, `Namespace`: `{"doc": null}`. A type kind: `{"doc", "signature", "visibility", "is_abstract", "is_exported", "decorators", "type_parameters", "role"}`. `Function`, `Method`, `Property`: `{"doc", "signature", "visibility", "is_async", "is_static", "is_abstract", "is_exported", "decorators", "type_parameters", "return_type", "role"}`. `Field`, `Variable`, `Constant`: `{"visibility", "is_static", "is_exported", "declared_type", "default", "role"}`. `Parameter`: `{"member": {as a field}, "source": null or "path", ...}`. `Route`: `{"method": "get", "path": <Template>, "status_code": 201 or null, "tags": []}`. `Command`: `{"program", "path": [..], "help", "options": [..]}`. `Project`: `{"language": "python"}`. `Binary`: `{"framework": {"type": "fastapi", "app": "billing.api.app"} or {"type": "vanilla"} or {"type": "angular"}, "framework_source": "dockerfile"}`. `Service`, `ExternalService`: `{"hosts": [..], "aliases": {"<network qualified name>": [..]}}` |
| `FrameworkRole` (`role`) | `null`, `{"type": "app"}`, `{"type": "router", "prefix": <Template> or null, "tags": []}`, `{"type": "fixture"}`, `{"type": "model"}`, and `"middleware"`, `"exception_handler"`, `"lifecycle_hook"` written the same way, as `{"type": ".."}` |
| `Edge` | `{"source": <NodeId>, "target": <NodeId>, "kind", "data", "site", "provenance", "note", "resolved_by"}`. `kind` is the `EdgeKindName`; `site` is a `Site` or `null`; `resolved_by` a `Resolution` or `null`. `note` is the note of a `Declared` provenance, else `null`. It has no `stage`: the store keeps it, an `Edge` does not |
| `Edge` `data` | `null` for a kind with none. `Imports`: `{"specifier", "alias", "type_only"}`. `DependsOn`: `{"scope": "build"}`. `ConnectsTo`: `{"protocol": "http"}`. `Mounts`: `{"prefix": <Template> or null, "tags": []}`. `Requests`: `{"method": "get", "path": "/v1/invoices/{invoice_id}"}`. `Sends`: `{"name": ..}`. `Invokes`: `{"words": [..]}` |
| `Provenance` on its own | The snake-case name as a string. `Declared` is `"declared"`; its note is not part of it, only an `Edge` writes `note` |
| `FileRecord` | `{"project", "path", "content_hash", "size", "mtime", "indexed_at", "language", "status"}`; `mtime` and `indexed_at` in nanoseconds since 1970 UTC. `examples/acme-shop/SCHEMA.md` has no `indexed_at` yet: it must gain it, with the fixture value of [value-encoding](../storage/value-encoding.md) |
| `ParseStatus` | `{"type": "parsed"}`, `{"type": "grammar_unavailable"}`, `{"type": "failed", "message": ".."}` |
| `Root` | `{"type": "binary", "node": <NodeId>}`; the type is `"module"` or `"test"` for those roots |
| `RoutePath` | `{"route", "binary", "method", "full_path", "uses_defaults", "providers", "tags"}`. It has no `complete`: `is_complete` is a method, not a field |
| `InferredType` | `{"node", "class", "evidence"}` |
| `UnmatchedHttpCall`, `UnmatchedMessage`, `MessagePayload` | An object of the fields of the type, `candidates` a list of `NodeId`s |
| `InitReport`, `LinkReport` | An object of their fields. A `PathBuf` is a string with `/` separators, relative to the workspace root, except `InitReport.root`, which is absolute |
| `Warning` | `{"code": "stack_named_after_folder", "subject": <NodeId> or null, "message": ".."}` |
| `ProjectCheckout` | `{"project": "billing-api", "head": {"commit": "<40 hex>", "branch": "main"} or null}` |
| `FileRef`, `Counts`, `SourceBlock`, `FileView`, and every other struct of a result | An object of the fields of the type, each written as this table says: `{"project": "billing-api", "path": "src/billing/api.py"}`, `{"nodes": 178, "edges": 287, "files": 21}` |
| `Location` | `{"node", "kind", "scope", "qualified_name", "path", "line"}`; `path` and `line` are `null` for a declared node |
| `Answer`, `Freshness` | As the top level above |
| A tuple, as `(Location, Location)` in a contract channel | A two-element array |
| An enum with data that is not listed above: `ImpactStep`, `Consumer`, `HttpCall`, `NodeDetails` | An object with one key, the variant's name in snake case, holding the variant's fields: `{"edge": {"edge": <Edge>, "type_only": false}}`, `{"crosses_topic": {"send": .., "topic": .., "receive": ..}}`, `{"declared_link": {"from": <Location>}}`. These enums derive `Serialize` with `#[serde(rename_all = "snake_case")]` |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CL28 | With `--json`, a query command writes to standard output exactly one JSON document: `serde_json::to_string_pretty` of its `Answer`, followed by one newline, and no text output | Command |
| CL29 | The document's top-level keys are `result`, `freshness` and `truncated`. `truncated` is `null` for a complete answer and a string otherwise | Command |
| CL30 | The JSON field names are the field names of the result types, unchanged. Renaming one is a breaking change to the UTCP manual and is made in the same change as the manual | Review |
| CL31 | `status --json` on a store that was never indexed prints its `Answer<StatusReport>` with `freshness.indexed_at` `null`, and exits `0` | Command |
| CL54 | With `--json`, `init`, `check` and `skills link` each write exactly one pretty-printed JSON object and a newline to standard output on success: `InitReport`, `{ "problems", "notices" }` and `LinkReport`, written as above. `manual` ignores `--json`. On any failure, with or without `--json`, the problems or the message go to standard error as text, exactly as without `--json`, the exit code is the same, and standard output is empty | Command |
| CL48 | With `--json`, `index` writes its `IndexSummary` to standard output as one pretty-printed JSON object followed by one newline, and nothing else to standard output. Standard error keeps the progress lines and messages, as without `--json`. On a configuration failure it writes the problems to standard error, writes nothing to standard output and exits `1` | Command |

## Behaviour

**`impact`.** `workbench impact shared-api:shared_api.models.Invoice --json` on Acme Shop prints one JSON document. Parsed, it has `result.by_scope` whose first four entries have scopes `{"type": "project", "name": "billing-api"}`, `ledger-api`, `shared-api` and `web-app`, in that order, `freshness.changed_files == 0`, and `truncated == null`. Standard error is empty ([X2](../ground-rules/output-streams.md)) (CL28, CL29).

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
| `json_encoding_matches_reference_schema` | Unit | Owned by [graph-model](../graph-model/graph-validation.md#success-criteria): every node and edge of `fixtures::acme()` serialises to its object in `graph.json`, without `ordinal`, `layer` and `stage` |
| `answer_encodes_a_location_as_the_table_says` | Unit | `serde_json::to_value` of `Location::of` Class `Invoice` is `{"node": "e25afd6a464c86c0", "kind": "class", "scope": {"type": "project", "name": "shared-api"}, "qualified_name": "shared_api.models.Invoice", "path": "src/shared_api/models.py", "line": 4}`, and of Binary `api` of `billing-api` has `"path": null` and `"line": null` |
| `warning_and_checkout_encode_as_the_table_says` | Unit | The Acme `HttpCallWithoutLink` warning gives `{"code": "http_call_without_link", "subject": "21e04330c4d5d00a", "message": ..}`; the `shared-api` checkout gives `{"project": "shared-api", "head": {"commit": "e5324bd04b43bd22932e2bc555f6e86d8a1cb8b8", "branch": "main"}}` |
| `json_is_pretty_and_ends_in_a_newline` | Unit | `json` of a hand-built `Answer` equals `serde_json::to_string_pretty` of it plus `"\n"` (CL28) |
| `complete_answer_has_null_truncated` | Unit | `truncated == None` gives `"truncated": null` (CL29) |
| `every_query_command_prints_one_json_document` | Binary | Each of the twelve forms in the table, with `--json`, on the indexed fixture: standard output parses as exactly one JSON value (CL28) |
| `tests_json_lists_pytest_ids` | Binary | `impact billing-api:billing.routes.invoices.get_invoice --tests --json`: `result.tests[0].id == "tests/test_api.py::test_get_invoice"` |
| `status_json_before_index_is_not_an_error` | Binary | Exit `0`, and `freshness.indexed_at` is `null` (CL31) |
| `index_json_prints_summary_on_stdout` | Binary | `index --json` on a copy of the Acme Shop fixture: exit `0`, standard output parses as one JSON object whose keys are exactly `files_read`, `files_skipped`, `nodes`, `edges`, `warnings` and `failed_files`, and `nodes` and `edges` equal the counts of the stored graph (CL48) |
| `index_json_keeps_progress_on_standard_error` | Binary | The same run: standard output holds only the JSON object, and standard error is not empty (CL48) |
| `index_json_config_failure_writes_nothing_to_stdout` | Binary | `index --json` on a fixture whose `.workbench/config.yml` breaks a rule: exit `1`, standard output is empty, standard error names the problem (CL48) |
| [`json_success_writes_nothing_to_standard_error`](../ground-rules/output-streams.md) | Binary | Each query command with `--json`, without `-v`: standard error is empty ([X2](../ground-rules/output-streams.md)) |
| `init_json_prints_its_report` | Binary | `init --json` in an empty temporary folder: exit `0`, standard output parses as one object with keys `root`, `written`, `kept`, `skills`; `written` is the eight paths above in that order, `kept` is `[]`, `skills` is `null`, and `root` is absolute (CL54) |
| `init_json_with_shared_skills_holds_the_link_report` | Binary | `init --enable-shared-skills --json`: `skills.linked` is the four links above (CL54) |
| `check_json_prints_problems_and_notices` | Binary | `check --json` on Acme: exit `0`, standard output is `{"problems": [], "notices": []}` pretty-printed; on `templates/config.yml` copied in, `notices` has three strings (CL54) |
| `skills_link_json_prints_its_report` | Binary | `skills link --json` after `init` on Acme: `linked` is the four links above, `kept` and `conflicts` are `[]`; a second run has them in `kept` (CL54) |
| `manual_ignores_json` | Binary | `manual --json` prints the same standard output as `manual` (CL54) |
| `json_failure_prints_text_on_stderr_and_nothing_on_stdout` | Binary | `check --json` on a configuration with a link to an unknown project: exit `1`, standard output empty, standard error is `projects[0].links[0].project: no project named "ledger" (CF6)` and a newline, the same as without `--json`; `impact x --json` before an index: exit `1`, standard output empty, standard error `no graph yet: run "workbench index"` (CL54) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
