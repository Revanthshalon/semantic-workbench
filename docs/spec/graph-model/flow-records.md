# Feature: Flow records

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `none`
Depends on: [errors-and-rule-ids](./errors-and-rule-ids.md), [names-and-paths](./names-and-paths.md), [positions-and-templates](./positions-and-templates.md), [node-identity](./node-identity.md)

## Objective

Stage 1 records how values move through each file: every call with its arguments as written, every assignment of a name, and every way a function returns. Each is recorded from its own file and replaced with its file. Stage 2 uses them to carry types and text through calls, and to find HTTP calls. When it is done, `CallSite`, `Binding` and `Return` exist with the `Shape` of each value, `CallSite::new` refuses argument positions with a gap or a repeat, and `Graph::validate` checks where each record sits. These records have no capability of their own; stage 2 reads them to resolve calls and fill in text.

## Interface

### Call site

One call expression, with its arguments as written. Stage 1 records it from the call's own file, and it is replaced with its file. Stage 2 uses it to carry types and text through calls, and to find HTTP calls.

| Field | Type | Meaning |
|---|---|---|
| `from` | `NodeId` | The node the call is in, or the `File` at module level |
| `site` | `Site` | Where the call is |
| `callee` | text | The callee as written: `process`, `self.repo.save`, `models.Invoice` |
| `arguments` | list of `Argument` | In source order |

An `Argument` is a slot, `Position(n)` (from 0) or `Keyword(name)`, and a `Shape`. A `Shape` is one of:

| Shape | Written as |
|---|---|
| `Call(name)` | A call of a name: `Invoice(...)`, `make_invoice()`. Resolution decides whether it creates an instance of a class or calls a function |
| `Name(name)` | A bare or dotted name: `repo`, `self.repo`, `settings.API_PREFIX` |
| `Text(value)` | A string literal, with its value |
| `Template(parts)` | An f-string, `str.format` on a literal, or strings joined with `+`. Each part is `Text(value)`, `Hole(name)` for a bare or dotted name, or `Unknown` |
| `Item(name, accessor)` | An element of a named value. `accessor` is `Iter` (a `for` target), `Index` (a subscript), `Keys`, `Values` or `Items`, for iteration over those methods of a dict |
| `Collection(kind, elements)` | A `List`, `Set`, `Tuple` or `Dict` literal or comprehension, with the shapes of its elements (the values, for a dict) |
| `Spread(name)` | `*name` or `**name` passed as an argument |
| `Literal(kind)` | Any other literal: number, bytes, bool or `None` |
| `Other` | Anything else |

### Binding

One assignment of a name, with the shape of its value. Stage 1 records one per assignment, from its own file, and they are replaced with their file. A `for` target and a `with ... as` target are bindings too. A name is bound once when it has exactly one binding in its `in`.

| Field | Type | Meaning |
|---|---|---|
| `in` | `NodeId` | Where the name lives: the `File` for a module-level name, the `Function` or `Method` for a local name, the `Class` for `self.<name> = ...` in any of its methods and for a class attribute |
| `name` | text | The name assigned, without `self.` |
| `site` | `Site` | Where the assignment is. For a value of shape `Call`, the call site of the same place holds its arguments, such as a client's `base_url` |
| `shape` | `Shape` | The shape of the value |

### Return

One way a function or method returns, with the shape of its value. A bare `return` is a return of `None`, and so is the end of a body that can be reached without a `return` or a `raise`. Stage 1 records them from their own file, and they are replaced with their file.

| Field | Type | Meaning |
|---|---|---|
| `in` | `NodeId` | The `Function` or `Method` |
| `site` | `Site` | The `return`, or the last line of a body that can end without one |
| `shape` | `Shape` | The shape of the value returned |

`in` is a Rust keyword, so the Rust field of `Binding` and `Return` is `within`. Rules L1, L3, B1 and B2 keep the name `in`.

### Rust

```rust
// record/flow.rs
pub enum Slot { Position(u32), Keyword(String) }        // C2 "never both" by type
pub struct Argument { pub slot: Slot, pub shape: Shape }
pub struct CallSite { from: NodeId, site: Site, callee: String, arguments: Vec<Argument> }
impl CallSite {
    /// C2: positions run 0, 1, 2 ... with no gap and no repeat.
    pub fn new(from: NodeId, site: Site, callee: String, arguments: Vec<Argument>) -> Result<Self, DomainError>;
    // getters for the four fields
}
pub enum Shape {
    Call(String), Name(String), Text(String), Template(Template),
    Item { name: String, accessor: Accessor },
    Collection { kind: CollectionKind, elements: Vec<Shape> },
    Spread(String), Literal(LiteralKind), Other,
}
pub enum Accessor { Iter, Index, Keys, Values, Items }
pub enum CollectionKind { List, Set, Tuple, Dict }
pub enum LiteralKind { Number, Bytes, Bool, Null }      // Null is Python's `None`: no `None` variant
pub struct Binding { pub within: NodeId, pub name: Name, pub site: Site, pub shape: Shape }   // L2 by type
pub struct Return { pub within: NodeId, pub site: Site, pub shape: Shape }
```

The fieldless enums here, `Accessor`, `CollectionKind` and `LiteralKind`, also derive `Copy` and `Hash`, and have `as_str` with their snake-case storage names.

## Rules

### Call site rules

| Id | Rule | Enforced |
|---|---|---|
| C1 | `from` is a node in the graph | Graph |
| C2 | Each argument has a position or a keyword, never both. Positions run from 0 without a gap | Type for "never both", Build for the gap |
| C3 | No two call sites share `from` and `site` | Graph |

### Binding rules

| Id | Rule | Enforced |
|---|---|---|
| L1 | `in` is a `File`, `Function`, `Method` or `Class` node in the graph | Graph |
| L2 | `name` is not empty | Type |
| L3 | No two bindings share `in`, `name` and `site` | Graph |

### Return rules

| Id | Rule | Enforced |
|---|---|---|
| B1 | `in` is a `Function` or `Method` node in the graph | Graph |
| B2 | No two returns share `in` and `site` | Graph |

## Behaviour

`CallSite::new` refuses positions with a gap or a repeat. Keywords after the positions are allowed.

The types keep two of the rules:

| Rule | How the type keeps it |
|---|---|
| C2, for "never both" | An argument's slot is `Position(u32)` or `Keyword(String)` |
| L2 | `Binding::name` is a `Name`, and a `Name` cannot be empty ([names-and-paths](./names-and-paths.md), rule N1) |

C1, C3, L1, L3, B1 and B2 are checked by `Graph::validate` ([graph-validation](./graph-validation.md)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| `CallSite::new` given positions with a gap or a repeat | `DomainError::Rule { rule: RuleId::C2, message }`, printed as `rule C2: <message>` | `n/a` |
| A finished graph that breaks C1, C3, L1, L3, B1 or B2 | Not an error: `Graph::validate` returns a `RuleViolation` naming the rule | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_c2_refuses_position_gap` | Unit | Positions 0 and 2 are refused with C2 |
| `rule_c2_refuses_repeated_position` | Unit | Positions 0 and 0 are refused with C2 |
| `rule_c2_keywords_after_positions_are_fine` | Unit | `0`, `1`, `base_url=` is accepted |
| `rule_c1_call_site_from_unknown_node` | Unit | `validate` returns exactly one violation, C1 |
| `rule_c3_refuses_duplicate_call_site` | Unit | `validate` returns exactly one violation, C3 |
| `rule_l1_refuses_binding_in_route` | Unit | `validate` returns exactly one violation, L1 |
| `rule_l3_refuses_duplicate_binding` | Unit | `validate` returns exactly one violation, L3 |
| `rule_b1_refuses_return_in_class` | Unit | `validate` returns exactly one violation, B1 |
| `rule_b2_refuses_duplicate_return` | Unit | `validate` returns exactly one violation, B2 |

## Out of scope (deferred)

None.

## Open questions

None.
