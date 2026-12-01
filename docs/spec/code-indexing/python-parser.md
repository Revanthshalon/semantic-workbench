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
| PP4 | Bytes that are not UTF-8, or source with a syntax error, give `Err(ParseError)`. A syntax error carries the line of the first error. The caller records the file as `Failed`, as [X10](../ground-rules/file-selection-and-failures.md) requires | Indexer |
| PP5 | Every file gives one `File` node: kind `File`, name the file's base name, qualified name its path, scope `Project`, ordinal 0, `doc` the module's doc string. Its span runs from line 1, column 0 to the last line and that line's length, where the lines are the text split on `\n` with a final empty string dropped. An empty file spans from `(1, 0)` to `(1, 0)` | Indexer |
| PP6 | The `File` node's parent is the `Project` node, by a `Contains` edge. Every node below it has a `Contains` edge from the node around it. Every `Contains` edge has the `TreeSitter` provenance, no site and no `resolved_by` | Indexer |
| PP7 | `PythonParser::language()` is `Language::Python` and `extensions()` is `["py", "pyi"]` | Indexer |

## Behaviour

**Module names.** `src/shared_api/models.py` is `shared_api.models`. `tests/test_api.py` is `tests.test_api`. `src/billing/__init__.py` is `billing`. `src/billing/routes/__init__.py` is `billing.routes`. A stub `src/billing/repo.pyi` is `billing.repo`, the same module as its `.py` file ([stub-files](./stub-files.md)).

**Qualified names below the file.** A node's qualified name is the module name, then the names of the classes and functions around it, joined by dots ([python-definitions](./python-definitions.md)). The `File` node is the one exception: its qualified name is its path.

**The `File` node of an entry file.** `workspace-indexing` already writes a `File` node for each binary's entry file. The parser's `File` node for the same file has identical fields and the same id, so the two are one node ([workspace-layer](../workspace-indexing/workspace-layer.md)).

**A file that cannot be parsed.** `parse` returns `Err(ParseError)` and gives no partial output. The file keeps a `File` node and gets a `Failed` record with the error's message ([X10](../ground-rules/file-selection-and-failures.md), [F3](../graph-model/file-records.md)).

**Acme Shop.** `billing-api/src/billing/worker.py` gives a `File` node `src/billing/worker.py` named `worker.py`, below the `Project` node `billing-api`, with id `node_id("project", "billing-api", "src/billing/worker.py", "file", "src/billing/worker.py", 0)` as `examples/acme-shop/lib/ids.py` computes it.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Bytes that are not UTF-8 | `ParseError { line: None, message }` | `n/a` |
| A syntax error | `ParseError { line: Some(first error line), message }` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_pp1_module_path_drops_src_and_init` | Unit | `src/shared_api/models.py` gives `shared_api.models`; `pkg/__init__.py` gives `pkg`; `__init__.py` gives the empty name |
| `rule_pp1_stub_module_path` | Unit | `src/billing/repo.pyi` gives `billing.repo` |
| `rule_pp3_same_source_gives_the_same_output` | Unit | Parsing the same bytes twice gives equal `ParsedSource` values |
| `rule_pp4_syntax_error_is_a_parse_error` | Unit | `def f(:\n` gives `Err(ParseError)` with `line == Some(1)` |
| `rule_pp4_bytes_that_are_not_utf8_are_a_parse_error` | Unit | `b"\xff\xfe"` gives `Err(ParseError)` |
| `rule_pp5_file_node_span` | Unit | `"a = 1\nb = 22\n"` gives a `File` node spanning `(1, 0)` to `(2, 6)`; `""` spans `(1, 0)` to `(1, 0)` |
| `rule_pp5_file_doc_is_the_module_doc_string` | Unit | `"\"\"\"Billing.\"\"\"\n"` gives `doc == Some("Billing.")` |
| `rule_pp6_contains_edges_have_no_site` | Unit | Every `Contains` edge has `TreeSitter`, no site, no `resolved_by`, and the `File` node's parent is the `Project` node |
| `rule_pp7_python_claims_py_and_pyi` | Unit | `extensions()` is `["py", "pyi"]` |
| `acme_worker_file_node_id` | Unit | The `File` node of `src/billing/worker.py` has the id `graph.json` gives it |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Other languages' parsers | R2 and Later | One language at a time |

## Open questions

| Question | Blocks |
|---|---|
| tree-sitter recovers from syntax errors with `ERROR` nodes instead of failing. Which syntax errors give `ParseError`: any `ERROR` or `MISSING` node in the tree, or only some? The sources say only "a syntax error" | `rule_pp4_syntax_error_is_a_parse_error` |
| The exact text of `ParseError::message` is not given | The `Failed` record's message in tests |
