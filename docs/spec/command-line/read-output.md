# Feature: Read output

Status: draft
Module: [`command-line`](./README.md)
Capabilities: `U5`, `U6`
Depends on: none (within this module). Other modules: [queries/query-results](../queries/query-results.md), [queries/freshness](../queries/freshness.md), [queries/source-blocks](../queries/source-blocks.md), [queries/node-view](../queries/node-view.md), [queries/callers-callees](../queries/callers-callees.md), [queries/neighbors](../queries/neighbors.md), [queries/impact](../queries/impact.md), [queries/tests-to-run](../queries/tests-to-run.md), [queries/contracts](../queries/contracts.md), [queries/explore](../queries/explore.md), [queries/files](../queries/files.md), [queries/deps](../queries/deps.md)

## Objective

The read commands print their answer as text a person can scan: one location per line, source with its line numbers, and a footer that says how fresh the graph is and what a budget left out. Each renderer is a pure function from an `Answer` to a `String`, so it is tested by building a result by hand, without a store. When it is done, every read command prints the layout below, ends with the footer, and prints a path exactly as it is on disk.

## Interface

In `src/adapters/driving/cli/render/read.rs`. Every function returns the whole standard output of its command, ending in a newline.

```rust
pub fn search(answer: &Answer<SearchResult>) -> String;      // `query`
pub fn node(answer: &Answer<NodeView>) -> String;            // `node <node>`
pub fn file(answer: &Answer<FileView>) -> String;            // `node --file`
pub fn calls(answer: &Answer<CallList>) -> String;           // `callers`, `callees`
pub fn neighbors(answer: &Answer<NeighborsResult>) -> String;
pub fn impact(answer: &Answer<ImpactResult>) -> String;
pub fn tests(answer: &Answer<TestList>) -> String;           // `impact --tests`
pub fn explore(answer: &Answer<ExploreResult>) -> String;
pub fn files(answer: &Answer<FileList>) -> String;
pub fn deps(answer: &Answer<DependencyList>) -> String;
pub fn location(location: &Location) -> String;              // one location line
pub fn footer(freshness: &Freshness, truncated: Option<&str>) -> String;
```

`Answer<T>`, `Freshness`, `Location` and every result type are owned by [queries/query-results](../queries/query-results.md). `SourceBlock` and `SourceState` are owned by [queries/source-blocks](../queries/source-blocks.md).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CL10 | Every read renderer ends its text with `footer`. The footer says when the graph was indexed. When `changed_files` or `new_files` is above `0` it gives the counts and names `workbench index`. When `truncated` is `Some`, it prints that text | Command |
| CL11 | A location is printed as `<scope>:<qualified name>`, two spaces, then `<path>:<line>`, such as `shared-api:shared_api.models.Invoice  src/shared_api/models.py:4` | Command |
| CL12 | Source is printed one line of the file per line, each with its line number in front, numbered from the block's `start_line` | Command |
| CL13 | A source block whose state is `ChangedSinceIndex` has a heading that says the file changed since the last index. A block whose state is `Missing` says the file is missing and prints no lines | Command |
| CL14 | A result with nothing in it prints a line holding `No matches`, never an empty string. The footer still follows | Command |
| CL15 | Paths, names and source lines are printed as they are, with spaces and non-ASCII letters unchanged and nothing escaped | Command |
| CL16 | `deps` prints one line per dependency: the source project padded to the longest source project id, ` -> `, the target project, then the scope and the provenance in aligned columns, as in `billing-api -> shared-api    build   manifest (pyproject.toml)` | Command |
| CL17 | `impact` prints a heading for each group of `by_scope`, in its order: `project <id>`, `stack <name>` or `workspace`, and under it each entry with the chain of edges that led to it; each step shows its edge kind, its provenance and its `resolved_by`. A type-only step and a step that crosses a topic or queue are labelled. When `api_contract` or `event_contract` is `Some`, an **API contract** or **event contract** section follows | Command |
| CL18 | `impact --tests` prints one pytest node id per line, such as `tests/test_api.py::test_get_invoice`, in the order of the `TestList` | Command |
| CL19 | `explore` prints three parts in this order: **Source**, grouped by project and file; **Call flow**; **Blast radius**, as locations without source | Command |
| CL44 | When standard output is not a terminal (`Env.stdout_is_terminal == false`, set by [wiring](./wiring.md)), the text of every command, read or manage, holds no ANSI escape sequence | Command |

## Behaviour

**`query`.** `workbench query Invoice --kind class` on Acme Shop prints one location line, then the footer (CL11, CL10):

```
shared-api:shared_api.models.Invoice  src/shared_api/models.py:4
```

**`node`.** `workbench node shared-api:shared_api.models.Invoice` prints the node's kind, scope, origin and details, its source with line numbers (CL12), its direct callers and callees as location lines, and the details of its kind from [queries/node-view](../queries/node-view.md): `reached by` for a code node; `inferred` for a parameter, function, field or variable; a route's full paths, such as `GET /v1/invoices/{invoice_id}`, with a computed part shown as `{?}` and that path marked incomplete. `--no-source` leaves the source out.

**`node --file`.** `workbench node --file billing-api:src/billing/worker.py` prints the file's lines with their numbers, then the nodes it holds, such as `send_invoice`, as location lines.

**`callers` and `callees`.** `workbench callers shared-api:shared_api.models.Invoice` prints one entry per call: the caller's location, the file and line of the call, and how it was resolved, such as `flow` for a call carried from callers.

**`impact`.** `workbench impact shared-api:shared_api.models.Invoice` prints headings `project billing-api`, `project ledger-api`, `project shared-api`, `project web-app`, in that order, then headings for the stack scopes that hold entries. Under `ledger-api`, Binary `consumer` is reached through `Imports`, `EntryPoint`, `Publishes`, `Subscribes`, each step with its provenance, such as `tree_sitter` for `Imports` and `declared` for `Publishes`. An API contract section names `GET /v1/invoices/{invoice_id}` and its callers; an event contract section names `kafka/invoice.created`, sent by `send_invoice` and handled by `run_consume` (CL17).

**`impact --tests`.** `workbench impact billing-api:billing.routes.invoices.get_invoice --tests` prints (CL18):

```
tests/test_api.py::test_get_invoice
```

**`explore`.** `workbench explore "how does an invoice get from billing to the ledger?"` prints the source of `Invoice`, `send_invoice` and `run_consume`, then the flow through `kafka/invoice.created`, then the blast radius naming the four projects (CL19). A block from a file changed since the index carries the changed heading (CL13).

**`files`.** `workbench files` lists the files by project, each with its language and whether it was parsed. `--failed` shows each failed file with its message.

**`deps`.** `workbench deps` on Acme Shop prints (CL16):

```
billing-api -> shared-api    build   manifest (pyproject.toml)
ledger-api  -> shared-api    build   manifest (pyproject.toml)
```

**Footer.** With `changed_files == 3`, the footer holds `3` and `workbench index`. With `truncated == Some("12 more callers")`, it holds `12 more callers` (CL10).

**Empty.** `workbench query Nonexistent` prints a line holding `No matches`, then the footer, and exits `0` (CL14).

**Paths as they are.** A file at `src/billing/my worker é.py` is printed as `src/billing/my worker é.py:3` (CL15).

## Errors

None. A renderer cannot fail; errors are mapped in [wiring](./wiring.md).

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `footer_names_changed_files_and_says_to_index` | Unit | With `changed_files == 3`: the footer holds `3` and `workbench index` (CL10) |
| `footer_names_new_files_and_says_to_index` | Unit | With `new_files == 2` and `changed_files == 0`: the footer holds `2` and `workbench index` (CL10) |
| `footer_shows_what_was_left_out` | Unit | With `truncated == Some("12 more callers")`: the footer holds `12 more callers` (CL10) |
| `every_read_renderer_ends_with_the_footer` | Unit | For each renderer, the text ends with `footer(...)` of its answer (CL10) |
| `location_line_has_scope_name_path_and_line` | Unit | `shared-api:shared_api.models.Invoice  src/shared_api/models.py:4` (CL11) |
| `source_lines_are_numbered_from_the_span` | Unit | A block with `start_line == 3`: the first printed line starts with `3` (CL12) |
| `changed_source_block_is_marked` | Unit | A `ChangedSinceIndex` block's heading says the file changed since the last index (CL13) |
| `missing_source_block_is_marked` | Unit | A `Missing` block says the file is missing, and has no numbered lines (CL13) |
| `empty_result_says_so` | Unit | An empty `SearchResult`: the text holds `No matches` (CL14) |
| `path_with_spaces_and_accents_is_printed_as_is` | Unit | `src/billing/my worker é.py` appears unchanged (CL15) |
| `deps_line_matches_the_usage_guide` | Unit | The two Acme lines, byte for byte as in Behaviour (CL16) |
| `impact_is_grouped_by_scope_with_provenance` | Unit | A heading per scope, `project billing-api`, `stack billing-api`, `workspace`, in the order of `by_scope`; each step shows its kind, provenance and `resolved_by` (CL17) |
| `impact_labels_type_only_and_topic_steps` | Unit | A type-only step and a topic-crossing step each carry their label (CL17) |
| `impact_shows_its_contracts` | Unit | With both contracts `Some`: an API contract section and an event contract section (CL17) |
| `tests_prints_one_pytest_id_per_line` | Unit | `tests/test_api.py::test_get_invoice` on its own line (CL18) |
| `explore_has_three_parts_in_order` | Unit | Source, then call flow, then blast radius (CL19) |
| `piped_text_has_no_ansi_escapes` | Binary | `status`, `impact shared-api:shared_api.models.Invoice` and `deps` on the indexed fixture, standard output captured (not a terminal): no byte `0x1b` in it (CL44) |
| `node_shows_its_details_by_kind` | Unit | A route's full path `GET /v1/invoices/{invoice_id}`, a parameter's inferred type `InvoiceRepo`, and `reached by` |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| The exact text of the footer: the wording around `indexed_at`, the changed-files and new-files sentences, and where `truncated` goes | Exact-output tests of CL10 |
| How a location with no path (a declared node, such as a `Project` or a `Topic`) or no line is printed | CL11 |
| The width and separator of the line-number column in source | CL12 |
| The exact heading text of a `ChangedSinceIndex` and a `Missing` source block | CL13 |
| Whether the empty-result line is exactly `No matches` or a longer sentence | CL14 |
| The exact column widths of `deps` after the target project (the sample shows four spaces, then three) | CL16 for other workspaces |
| The exact layout of `node`, `node --file`, `callers`, `callees`, `neighbors`, `files`, the `impact` entries and its two contract sections, and the three parts of `explore`: labels, indentation and order of fields. The sources give their content, not their layout | Exact-output tests of CL17, CL19 and the other renderers |
| How `neighbors` prints an edge: its kind, direction and provenance | `neighbors` renderer |
| Is colour used when standard output is a terminal, and which? Only its absence off a terminal is decided (CL44) | Terminal output |
