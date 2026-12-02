# Feature: Python parser

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I1`
Depends on: none

## Objective

The Python parser turns the bytes of one Python file into everything stage 1 records about it: nodes, `Contains` edges, unresolved references, call sites, bindings and returns. It knows nothing of other files, so a file that has not changed never has to be read again. This feature fixes the parser's entry points, how a file's path becomes its module name, the `File` node, and what happens when a file cannot be parsed. The features that fill in each kind of output build on it. When it is done, `PythonParser` implements `LanguageParser` and gives the same output every time it is given the same file.

## Interface

`LanguageParser` is this module's port: every language reader implements it, and [incremental-indexing](./incremental-indexing.md) drives it. `PythonParser` also implements `workspace-indexing`'s `ProbeFramework` port ([binary-frameworks](../workspace-indexing/binary-frameworks.md)), specified in [framework-probe](./framework-probe.md).

```rust
// src/ports/outbound/parse.rs
pub trait LanguageParser {
    fn language(&self) -> Language;
    fn extensions(&self) -> &'static [&'static str];
    fn parse(&self, file: &FileRef, module_path: &str, source: &[u8]) -> Result<ParsedSource, ParseError>;
}

pub struct FileRef { pub project: ProjectId, pub path: RelPath }

pub struct ParsedSource {
    pub nodes: Vec<Node>,
    pub edges: Vec<Edge>,                       // `Contains` only
    pub unresolved: Vec<UnresolvedReference>,
    pub call_sites: Vec<CallSite>,
    pub bindings: Vec<Binding>,
    pub returns: Vec<Return>,
}

pub struct ParseError { pub line: Option<Line>, pub message: String }

// src/adapters/driven/parse/languages/python/mod.rs
pub struct PythonParser;                         // implements LanguageParser and ProbeFramework
pub fn module_path(file: &RelPath) -> String;    // "src/billing/worker.py" -> "billing.worker"
```

The file record is written by the caller, [incremental-indexing](./incremental-indexing.md), from the result of `parse`.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| PP1 | `module_path` drops a leading `src/`, drops `.py` or `.pyi`, turns `/` into `.`, and drops a trailing `.__init__`. A path that is only `__init__.py` gives the empty module name | Indexer |
| PP2 | `parse` uses only the bytes, the `FileRef` and the module path it is given. It never looks at another file or the store | Indexer |
| PP3 | Given the same arguments, `parse` returns equal `ParsedSource` values: the same nodes with the same ids, in the same order, and the same edges, references and records | Indexer |
| PP4 | Bytes that are not UTF-8, or source with a syntax error, give `Err(ParseError)`. Any `ERROR` or `MISSING` node anywhere in the tree is a syntax error. Its `ParseError` has `line` the 1-based line of the first such node in document order, and `message` `syntax error at line <n>`. The caller records the file as `Failed`, as [X10](../ground-rules/file-selection-and-failures.md) requires | Indexer |
| PP5 | Every file gives one `File` node: kind `File`, name the file's base name, qualified name its path, scope `Project`, ordinal 0, `doc` the module's doc string. Its span runs from line 1, column 0 to the last line and that line's length, where the lines are the text split on `\n` with a final empty string dropped. An empty file spans from `(1, 0)` to `(1, 0)` | Indexer |
| PP6 | The `File` node's parent is the `Project` node, by a `Contains` edge. Every node below it has a `Contains` edge from the node around it. Every `Contains` edge has the `TreeSitter` provenance, no site and no `resolved_by`. `parse` returns the `Project`-to-`File` edge for every file; the caller drops it for an entry file ([PI10](./incremental-indexing.md)) | Indexer |
| PP7 | `PythonParser::language()` is `Language::Python` and `extensions()` is `["py", "pyi"]` | Indexer |

## Behaviour

**Crates.** `tree-sitter` `0.27` with `tree-sitter-python` pinned exactly as `=0.25.0` (ABI 15). The grammar is pinned exactly because node ids depend on spans, and a new grammar can move a span. Bumping it is Ask-first and must keep every Acme id. This grammar parses Python 3.12: `type X = ...`, PEP 695 generics, `match` and PEP 701 f-strings.

**Module names.** `src/shared_api/models.py` is `shared_api.models`. `tests/test_api.py` is `tests.test_api`. `src/billing/__init__.py` is `billing`. `src/billing/routes/__init__.py` is `billing.routes`. A stub `src/billing/repo.pyi` is `billing.repo`, the same module as its `.py` file ([stub-files](./stub-files.md)).

**Qualified names below the file.** A node's qualified name is the module name, then the names of the classes and functions around it, joined by dots ([python-definitions](./python-definitions.md)). The `File` node is the one exception: its qualified name is its path.

**The `File` node of an entry file.** `workspace-indexing` already writes a `File` node for each binary's entry file. The parser's `File` node for the same file has identical fields and the same id, so the two are one node ([workspace-layer](../workspace-indexing/workspace-layer.md)).

**A file that cannot be parsed.** `parse` returns `Err(ParseError)` and gives no partial output. The file keeps a `File` node and gets a `Failed` record with the error's message ([X10](../ground-rules/file-selection-and-failures.md), [F3](../graph-model/file-records.md)).

**Acme Shop.** `billing-api/src/billing/worker.py` gives a `File` node `src/billing/worker.py` named `worker.py`, below the `Project` node `billing-api`, with id `node_id("project", "billing-api", "src/billing/worker.py", "file", "src/billing/worker.py", 0)` as `examples/acme-shop/lib/ids.py` computes it.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Bytes that are not UTF-8 | `ParseError { line: None, message: "file is not valid UTF-8" }` | `n/a` |
| A syntax error (PP4) | `ParseError { line: Some(first ERROR or MISSING node's line), message: "syntax error at line <n>" }` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_pp1_module_path_drops_src_and_init` | Unit | `src/shared_api/models.py` gives `shared_api.models`; `pkg/__init__.py` gives `pkg`; `__init__.py` gives the empty name |
| `rule_pp1_stub_module_path` | Unit | `src/billing/repo.pyi` gives `billing.repo` |
| `rule_pp3_same_source_gives_the_same_output` | Unit | Parsing the same bytes twice gives equal `ParsedSource` values |
| `rule_pp4_syntax_error_is_a_parse_error` | Unit | `def f(:\n    pass` gives `Err(ParseError)` with `line == Some(1)` and `message == "syntax error at line 1"` |
| `rule_pp4_first_error_in_document_order_gives_the_line` | Unit | `x = 1\ny = 2\ndef f(:\n` gives `line == Some(3)` and `message == "syntax error at line 3"` |
| `rule_pp4_missing_node_is_a_parse_error` | Unit | `def f(:\n    pass`, for which tree-sitter-python `=0.25.0` builds only a `MISSING` `)` node on line 1 and no `ERROR` node, gives `Err(ParseError)` with `line == Some(1)` and `message == "syntax error at line 1"`. The test first asserts that the tree holds a `MISSING` node and no `ERROR` node |
| `rule_pp4_bytes_that_are_not_utf8_are_a_parse_error` | Unit | `b"\xff\xfe"` gives `Err(ParseError)` |
| `rule_pp5_file_node_span` | Unit | `"a = 1\nb = 22\n"` gives a `File` node spanning `(1, 0)` to `(2, 6)`; `""` spans `(1, 0)` to `(1, 0)` |
| `rule_pp5_file_doc_is_the_module_doc_string` | Unit | `"\"\"\"Billing.\"\"\"\n"` gives `doc == Some("Billing.")` |
| `rule_pp6_contains_edges_have_no_site` | Unit | Every `Contains` edge has `TreeSitter`, no site, no `resolved_by`, and the `File` node's parent is the `Project` node |
| `rule_pp7_python_claims_py_and_pyi` | Unit | `extensions()` is `["py", "pyi"]` |
| `acme_worker_file_node_id` | Unit | The `File` node of `src/billing/worker.py` has the id `graph.json` gives it |
| `parse_error_messages_are_exact` | Unit | Bytes `ff fe` give `message == "file is not valid UTF-8"` and `line == None`; `def f(:` gives `message == "syntax error at line 1"` and `line == Some(1)` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Other languages' parsers | R2 and Later | One language at a time |
| `f"{x:=5}"`: a format specifier that begins with `=` parses as a walrus assignment (tree-sitter-python issue #356), so a name `x` is read where Python reads a format spec | Later | A known grammar limitation. The f-string's other parts are read correctly |

## Open questions

| Question | Blocks |
|---|---|
| The text of `ParseError::message` for bytes that are not UTF-8 | The `Failed` record's message in tests |
