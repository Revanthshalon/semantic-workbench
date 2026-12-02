# Feature: Positions and templates

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G4`, `G12`
Depends on: [errors-and-rule-ids](./errors-and-rule-ids.md), [names-and-paths](./names-and-paths.md)

## Objective

This feature defines where something is in a file, and the text of a path that may be only partly known. A line, a column, a span and a site place a node, an edge or a record in its file. A template holds a route's local path or a prefix as text, names whose text is worked out later, and unknown parts. When it is done, a line of 0 and a span whose start is after its end cannot be built, and a template merges its text and renders its holes and unknown parts.

## Interface

Small types that check their own content. Each is refused at build time when its content breaks the rule.

| Type | Holds | Rule |
|---|---|---|
| `Line` | A line in a file | Counts from 1, so 0 cannot be held |
| `Column` | A column in a line | Counts from 0 |
| `Span` | A region of a file | Start `Line` and `Column`, end `Line` and `Column`. The start is not after the end |
| `Site` | One place in a file | A `RelPath`, a `Line` and a `Column` |

```rust
// position.rs
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord, serde::Serialize)]
pub struct Line(NonZeroU32);        // from 1
impl Line {
    pub fn new(n: u32) -> Result<Self, DomainError>;   // 0 is Malformed { value: Line, .. }
    pub fn get(self) -> u32;
}
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord, serde::Serialize)]
pub struct Column(u32);             // from 0
impl Column {
    pub fn new(n: u32) -> Self;
    pub fn get(self) -> u32;
}
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord)]   // `serde::Serialize` is written by hand: {"start_line", "start_column", "end_line", "end_column"}
pub struct Span { start: (Line, Column), end: (Line, Column) }
impl Span {
    pub fn new(start: (Line, Column), end: (Line, Column)) -> Result<Self, DomainError>;  // start <= end
    pub fn start(&self) -> (Line, Column);
    pub fn end(&self) -> (Line, Column);
}
#[derive(Debug, Clone, PartialEq, Eq, Hash, PartialOrd, Ord, serde::Serialize)]
pub struct Site { pub path: RelPath, pub line: Line, pub column: Column }   // no rule of its own

// template.rs
#[derive(Debug, Clone, PartialEq, Eq, Hash)]   // `serde::Serialize` by hand: {"text": s}, {"hole": name}, {"unknown": true}
pub enum TemplatePart { Text(String), Hole(String), Unknown }
#[derive(Debug, Clone, PartialEq, Eq, Hash)]   // `serde::Serialize` by hand: {"parts": [..]}
pub struct Template(Vec<TemplatePart>);
impl Template {
    pub fn new(parts: Vec<TemplatePart>) -> Self;   // merges adjacent Text parts, drops empty Text
    pub fn text(s: impl Into<String>) -> Self;
    pub fn parts(&self) -> &[TemplatePart];
    pub fn is_known(&self) -> bool;                 // only Text parts
    pub fn render(&self) -> String;                 // Hole as {name}, Unknown as {?}
}
```

A `Template` is the type of a route's local path and of a prefix (`Mounts`, `Router`): text, or a name whose text stage 2b works out, or unknown.

## Rules

None.

## Behaviour

- `Line::new(0)` gives `Malformed { value: Line, .. }`.
- `Span::new` refuses a start after the end. A span whose start equals its end is accepted.
- `Template::new` merges adjacent `Text` parts and drops empty `Text`. `render` writes a `Hole` as `{name}` and `Unknown` as `{?}`. `is_known` is true only when every part is `Text`.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| `Line::new(0)` | `DomainError::Malformed { value: ValueKind::Line, .. }` | `n/a` |
| `Span::new` with the start after the end | `DomainError::Malformed { value: ValueKind::Span, .. }` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `line_zero_cannot_be_built` | Unit | `Line::new(0)` is `Malformed { value: Line, .. }` |
| `span_refuses_start_after_end` | Unit | `(3,0)..(2,9)` is refused. `(3,4)..(3,4)` is accepted |
| `template_merges_text_and_renders_unknown` | Unit | `[Text("/v1"), Text("/x"), Unknown]` has two parts and renders `/v1/x{?}` |

## Out of scope (deferred)

None.

## Open questions

None.
