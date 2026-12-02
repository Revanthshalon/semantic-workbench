# Module: Queries: R1

Status: draft
Module id: `queries`
Capabilities: `Q1` to `Q7`, `Q10` to `Q14` (`Q8` and `Q9` are deferred to Later)
Depends on: `storage`; also `graph-model` (types), `code-indexing` (`check_file`) and `workspace-indexing` (the `Files` port). See [What the module uses from others](#what-the-module-uses-from-others)
Consolidates: [usage-guide.md](../../usage-guide.md) ("Asking the graph" and each query command), [graph-model.md](../../graph-model.md#walking-the-graph) ("Walking the graph"), [storage-model.md](../../storage-model.md#how-the-store-is-read) ("How the store is read", the query side), [python-parsing.md](../../python-parsing.md) ("Tests to run for a change", "API contracts", "Event contracts", and what `node`, `search`, `files` and `impact` show from stage 2), [example-workspace.md](../../example-workspace.md#what-this-gives-an-ai) ("What this gives an AI"), [capability map §Q](../../capability-map.md#q-queries), ADRs [0005](../../adrs/0005-source-is-read-from-files-not-stored.md), [0007](../../adrs/0007-walks-run-above-the-store-port.md), [0009](../../adrs/0009-flat-commands-one-mcp-tool-each.md), and the query side of [0003](../../adrs/0003-the-graph-changes-only-on-index.md)

## Objective

This module answers every question the command line and the UTCP manual can ask of the graph: `explore`, `node`, `search`, `callers`, `callees`, `impact` (with the tests to run and the API and event contracts), `neighbors`, `files`, `deps` and `status`. Each question is one use case. It reads the store and the workspace's files through their ports and returns an `Answer<T>`: a plain result, the freshness of the graph, and a note of anything a budget left out. No use case prints anything or knows who called it, so `workbench query ... --json` and the UTCP tool `search` give the same answer. Walks run here, one step at a time, never inside the store. When the module is done, every query answers on `MemoryStore` seeded with `fixtures::acme()`: `impact` on `Invoice` gives the six steps of the graph-model walk with its API and event contracts, `impact` on billing's `get_invoice` names Service `api` and not `worker` with `tests/test_api.py::test_get_invoice` to run, and one `explore` about `Invoice` returns its source, the flow from billing's worker to ledger's consumer, and all four projects.

## Features

| Feature | Covers | Rules | Depends on |
|---|---|---|---|
| [query-results](./query-results.md) | `Answer<T>`, `Freshness`, `Location`, `QueryContext`, `QueryError`, `truncated` | QY1 to QY6 | none |
| [node-ref](./node-ref.md) | `NodeRef`, `NodeRef::parse`, `find_node`: naming a node; `parse_file_ref`: naming a file | QY7 to QY9, QY54 | query-results |
| [budgets](./budgets.md) | `clamp`, every default and range, the walk's node budget | QY10, QY11, QY56 | query-results |
| [freshness](./freshness.md) | `freshness`: when the graph was indexed, files changed since, new files | QY12, QY13, QY55 | query-results |
| [source-blocks](./source-blocks.md) | `SourceBlock`, `SourceState`, `read_source`: a node's source read through its span | QY14 to QY17 | query-results |
| [walk](./walk.md) | `Step`, `Reached`, `WalkResult`, `walk`: the breadth-first walk above the store port | QY18 to QY20 | query-results, budgets |
| [search](./search.md) | `search`: nodes by name or by a route's full path, filtered, ranked | QY21 to QY23 | query-results, budgets |
| [node-view](./node-view.md) | `node`, `file`, `NodeView`, `FileView`, `NodeDetails` by kind | QY24 to QY26 | node-ref, source-blocks, callers-callees |
| [callers-callees](./callers-callees.md) | `callers`, `callees`, `CallList`, `Call` with its site and `resolved_by` | QY27, QY28 | node-ref, walk |
| [neighbors](./neighbors.md) | `neighbors`: any edge kinds, any direction | QY29 | node-ref, walk |
| [impact](./impact.md) | `impact`: through the code, then through what runs, grouped by scope, each entry with its chain | QY30 to QY38 | node-ref, walk |
| [tests-to-run](./tests-to-run.md) | `tests_to_run`, `TestsFor`, `TestCase`, `TestList`: pytest node ids | QY39 to QY41 | node-ref, walk |
| [contracts](./contracts.md) | The API contract and the event contract sections of `impact` | QY42 to QY45 | impact, tests-to-run |
| [explore](./explore.md) | `explore`: entry nodes, flow, source within budgets, blast radius | QY46 to QY49 | search, source-blocks, impact |
| [files](./files.md) | `files`: indexed files by project, failed, unreached | QY50 | query-results |
| [deps](./deps.md) | `deps`: `DependsOn` edges with scope and provenance | QY51 | query-results |
| [status](./status.md) | `status`: counts, checkouts, freshness, warnings, failed files; an empty store is no error | QY52, QY53 | freshness |

Every feature also relies on [QY1 to QY6](./query-results.md#rules), so `query-results` is listed only where it is the sole dependency.

## Shared decisions

These hold for every feature of the module. A feature repeats none of them.

### What a use case is

- **One use case per question.** Each is a plain `fn` that takes a `&QueryContext<S, F>` and the question's arguments, and returns `Result<Answer<T>, QueryError>` ([query-results](./query-results.md)).
- **Ports only.** A use case reaches the store through `GraphStore` ([store-port](../storage/store-port.md)), and the files through `Files` ([index-workspace-layer](../workspace-indexing/index-workspace-layer.md)), defined by `workspace-indexing`. It knows no SQLite, no configuration file and no terminal.
- **Nothing printed.** A use case returns values. Rendering text, choosing exit codes and writing `--json` belong to `command-line` ([read-output](../command-line/read-output.md), [json-output](../command-line/json-output.md)).
- **Read only.** No use case writes the store, as [X1](../ground-rules/read-only-queries.md#rules) requires.
- **The store never walks.** A walk asks the store for the edges of a set of nodes, decides where to go next, and asks again ([walk](./walk.md)). So every query behaves the same on any store (ADR 0007).
- **Source comes from the files.** The store holds where a node is, not its source ([source-blocks](./source-blocks.md), ADR 0005).

### Command and use-case names

The name search is the use case `search`. Its command is `workbench query` and its UTCP tool is `search` (ADR 0009). `node --file` is the use case `file`; `impact --tests` is the use case `tests_to_run`; `deps` is the UTCP tool `dependencies`. The command tree is owned by [command-tree](../command-line/command-tree.md); the UTCP tools by [graph-tools](../utcp-manual/graph-tools.md).

### Defaults

The defaults and ranges of every option are owned here, by [budgets](./budgets.md). The command line uses them when a flag is left out. The UTCP manual owns its tools' defaults and may pass other values explicitly; a value outside a range is clamped, not refused ([QY10](./budgets.md#rules)).

### What the module uses from others

| Need | Owner |
|---|---|
| `Node`, `Edge`, `NodeId`, `Scope`, `NodeKindName`, `EdgeKindName`, `Provenance`, `Resolution`, `Site`, `RelPath`, `FileRecord`, `Root`, `RoutePath`, `InferredType`, `UnmatchedHttpCall`, `MessagePayload`, `Warning`, `ProjectCheckout` | [graph-model](../graph-model/README.md) |
| `GraphStore`, `Direction`, `NodeFilter`, `FileFilter`, `FileRef`, `Counts`, `StoreMeta`, `StoreError` | [store-port](../storage/store-port.md) |
| `MemoryStore`, used by every test | [memory-store](../storage/memory-store.md) |
| `check_file` and the racy-file rule | [incremental-indexing](../code-indexing/incremental-indexing.md) |
| `Files`, `FileStat` | [index-workspace-layer](../workspace-indexing/index-workspace-layer.md) |
| `ProjectRoots`, built from the configuration | [wiring](../command-line/wiring.md) builds it; its type is defined in [query-results](./query-results.md) |
| What reach follows, which nodes are tests and fixtures | [reach](../code-indexing/reach.md), [pytest-fixtures](../code-indexing/pytest-fixtures.md) |
| `fixtures::acme()` | [graph-validation](../graph-model/graph-validation.md) |

### Decisions this module holds

| Point | Decision |
|---|---|
| A `Location`'s kind | `kind: NodeKindName`, the kind without its data. A location points at a node; the node's data is read with `node`. The source page wrote `NodeKind` |
| Never-indexed store | Every query except `status` returns `QueryError::Store(StoreError::NotIndexed)`. `status` returns a report with `indexed_at == None` and no error ([QY5](./query-results.md#rules), [QY53](./status.md#rules)) |
| `impact`'s depth | Limits the code part only, 2 by default, 1 to 10. The runtime part is always followed |
| `callers` on a class | `Instantiates` edges count as calls |
| Freshness cost | Files only, no Git: each recorded file's size and mtime, a hash only when either differs or the file is racy, and one walk of each project folder for new files. Freshness is `indexed_at`, `changed_files` and `new_files` |
| A `Touched` file | Counts as unchanged. A query writes nothing, so its record waits for the next index |
| Which files changed (Q7) | Every answer, `status` included, carries the number of changed files, not their list. The usage guide says "how many files have changed"; capability Q7's "which files changed since" is met by the count. Decided by the drafter, following the usage guide |
| Truncation totals | A use case with a `limit` sorts the whole result, keeps the first `limit`, and `truncated` says there are more than `limit` when it dropped any; it does not count the exact total. The store's reads have no order, so the cut is never made in the store ([QY2](./query-results.md#rules), [QY3](./query-results.md#rules)) |
| Order | Store reads promise no order; every use case sorts. One location order and one order per list, in [QY3](./query-results.md#rules) |
| `indexed_at` | ISO 8601 text in UTC, as the store's `StoreMeta` holds it. `freshness` converts it to nanoseconds since 1970 UTC for `check_file` |
| A store file that does not exist | How `status` gets a store to read when `.workbench/graph.db` is missing is owned by [wiring](../command-line/wiring.md). The use cases only read the store they are given |

### Tech stack

| Crate | Why |
|---|---|
| `serde` with `derive` | Every result type derives `Serialize`, so `--json` prints the `Answer` as it is. The encoding of each type is the table in [json-output](../command-line/json-output.md#how-each-type-is-written) |

No other crate is added by this module.

### Commands

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
cargo test --locked use_cases::query::        # this module's tests only
```

### Project structure

| Path | Holds |
|---|---|
| `src/use_cases/query/mod.rs` | `mod` lines and re-exports |
| `src/use_cases/query/results.rs` | `Answer`, `Freshness`, `Location`, `QueryContext`, `ProjectRoots`, `QueryError` |
| `src/use_cases/query/*.rs` | One file per feature, named after it |

`src/use_cases/query` may depend on `src/domain` and `src/ports`, and on `src/use_cases/file_change.rs` for `check_file`. Nothing else ([GR13](../ground-rules/README.md#shared-decisions)).

### Testing strategy

Every test is a unit test beside the code ([GR3](../ground-rules/README.md#shared-decisions)) and runs on `MemoryStore` seeded with `fixtures::acme()`, with an in-memory `Files` that holds the Acme Shop source. No test needs SQLite or an indexer. Level `Unit` below means exactly this. A test that proves a use case sorts runs it over `ReversedStore<S: GraphStore>`, a test-only wrapper in `src/use_cases/query/` that delegates every read of `GraphStore` to the store it wraps and reverses each `Vec` it returns. It is never built outside tests, and it is used only to prove that use cases sort (QY3). A test that needs a case Acme Shop lacks, such as a node with many callers, an import under `if TYPE_CHECKING:`, a sixth level of nested models or a file nothing imports, adds those nodes and edges to its own copy of the fixture, built through the constructors, and says so in its assertion. The Binary-level proof that a query leaves the store unchanged is [`queries_cannot_write`](../ground-rules/read-only-queries.md#success-criteria), owned by ground-rules.

### Boundaries

- **Always:** return an `Answer` with freshness; order every list; say in `truncated` what a budget left out; read source from the file; test on `MemoryStore` and `fixtures::acme()`.
- **Ask first:** changing a default or range in [budgets](./budgets.md); changing the edge kinds a query walks; adding a field to a result type, since `--json` output changes.
- **Never:** write to the store; walk inside the store; print from a use case; read a node's source from the store; re-index.

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Go to definition and find references through a language server (`Q8`) | Later | Not designed; the `lsp` and `projects[].environment` fields are reserved |
| Search by meaning (`Q9`) | Later | Not designed |
| Printing answers as text, flags, exit codes, the "Run `workbench index`" hint | `command-line` | A use case returns values only |
| The UTCP tools, their arguments, their defaults and the `*` value | `utcp-manual` | The manual passes values to the commands |
| The store port, `MemoryStore`, `NotIndexed`, `WrongFormat`, full-text search | `storage` | The store answers reads; the queries decide what to read |
| Whether a file has changed (`check_file`, the racy-file rule) | `code-indexing` | Shared with `index`; freshness reuses it |
| X1, and the test that queries leave the store unchanged | `ground-rules` | A ground rule of every command |
| Building `ProjectRoots` from the configuration | `command-line` | The use cases take it built |
| Moved projects: telling that a project is now on another commit than the one indexed | Later | Freshness uses files only. The checkouts that `status` prints are the ones stored at index time |

## Open questions

| Question | Blocks |
|---|---|
| The exact text of the `truncated` notes that are not a `limit` (the walk's node budget, `explore`'s files left out, `file`'s lines left out) and of every `QueryError` message. No source gives one; the `limit` form is decided in [QY2](./query-results.md#rules) | Each feature's tests that assert such a message |
| The orders of `explore`'s `flow` and `blast_radius`, of the contract sections, and of the lists inside `NodeDetails`. [QY3](./query-results.md#rules) settles every other list | QY3 for those lists |
