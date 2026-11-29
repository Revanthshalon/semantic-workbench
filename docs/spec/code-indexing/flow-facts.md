# Feature: Flow facts

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I20`
Depends on: [python-references](./python-references.md)

## Objective

Stage 2 never reads a file, so stage 1 records how values move through each file: every call with its arguments, every assignment of a name, and every way a function returns, each with the shape of its value read from the syntax alone. The record types belong to graph-model ([flow-records](../graph-model/flow-records.md)); this feature says which Python syntax gives which record and shape. When it is done, every call, assignment and return in a Python file has its record, and 2a, 2b, 2c, 2d and 2f need nothing else from the file.

## Interface

`CallSite`, `Argument`, `Slot`, `Shape`, `Accessor`, `CollectionKind`, `LiteralKind`, `Binding` and `Return` are graph-model's ([flow-records](../graph-model/flow-records.md)). They are returned in `ParsedSource` ([python-parser](./python-parser.md)).

The shape of an expression:

| Python | Shape |
|---|---|
| A string literal | `Text(value)` |
| An f-string, `"...".format(...)` on a literal, or `+` with a string on at least one side | `Template(parts)` |
| A bare or dotted name: `repo`, `self.repo`, `settings.API_PREFIX` | `Name(name)` |
| A call whose callee is a dotted name: `Invoice(...)`, `models.Invoice(...)`, `make_invoice()` | `Call(callee)` |
| A subscript of a dotted name: `repos[0]` | `Item(name, Index)` |
| A list, tuple or set literal | `Collection(List, Tuple or Set, element shapes)` |
| A dict literal | `Collection(Dict, value shapes)` |
| A list or set comprehension, or a generator expression | `Collection(List or Set, [shape of the element expression])`; a generator expression is `List` |
| A dict comprehension | `Collection(Dict, [shape of the value expression])` |
| `*name` or `**name` passed as an argument | `Spread(name)` |
| A number, bytes, a bool, `None` | `Literal(Number, Bytes, Bool or Null)` |
| Anything else: `a * b`, `f()[0]`, `await x`, a lambda, `...`, a call of something that is not a dotted name | `Other` |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| PF1 | Every call expression gives one call site, including calls inside lambdas, comprehensions, decorators, defaults and targets. `from` is the node the call belongs to ([PR1](./python-references.md)), `site` and `callee` are those of its `Calls` reference ([PR5](./python-references.md)) | Indexer |
| PF2 | A call's arguments are listed in source order: positional arguments, including `*name`, take `Position(0)`, `Position(1)`, ...; keyword arguments take `Keyword(name)`; `**name` takes `Keyword("**")` with shape `Spread(name)` | Indexer |
| PF3 | A template's parts: an f-string's literal text is `Text`, a hole holding a dotted name is `Hole(name)`, any other hole is `Unknown`. `"...".format(...)` maps each field to the dotted name of the positional or keyword argument it names (an empty field takes the next position), else `Unknown`; a format string that cannot be read gives one `Unknown`. `a + b` joins the parts of each side, a side that is not a string giving `Hole(name)` for a dotted name or `Unknown`. Adjacent text is merged and empty text dropped ([Template::new](../graph-model/positions-and-templates.md)) | Indexer |
| PF4 | Every assignment gives one binding per target name. `in` is the `File` for a module-level name, the `Function` or `Method` for a local name, and the `Class` for a class-body name and for `<first parameter>.<name> = ...` in a method that is not static. The binding's `site` is the value's site (a call's site for a call), its `shape` the value's shape | Indexer |
| PF5 | A tuple or list target binds each element: with a value that is a tuple or list of the same length, the matching element's shape; with a `Name(n)` value, `Item(n, Index)`; with an `Item(n, a)` value, `Item(n, a)`; otherwise `Other`. A starred target binds `Other`. An augmented assignment (`x += ...`) binds `Other` | Indexer |
| PF6 | A `for` target is a binding at the target's site. Its shape is `Item(n, Keys)`, `Item(n, Values)` or `Item(n, Items)` when the loop iterates `n.keys()`, `n.values()` or `n.items()` with no arguments; `Item(n, Iter)` when it iterates a dotted name `n` or a call of a dotted name `n(...)`; otherwise `Other` | Indexer |
| PF7 | A `with ... as` target is a binding with the shape of the context expression, at that expression's site. `x := v` is a binding with the shape of `v`. An annotated name with no value gives no binding | Indexer |
| PF8 | Every `return` in a function's own body (not in nested functions, classes or lambdas) gives a return with the value's shape, at the `return`'s site. A bare `return` has shape `Literal(Null)` | Indexer |
| PF9 | When the end of a function's body can be reached, the function also gets a return of `Literal(Null)`, at the last statement's last line and first column. The end can be reached unless the last statement is a `return` or `raise`; an `if` whose branches all cannot reach their end; a `with` whose body cannot; a `while True:` with no `break`; or a `try` whose body and `else`, and every handler, cannot | Indexer |
| PF10 | A function that yields follows PF8 and PF9 like any other | Indexer |

## Behaviour

| Python | Record |
|---|---|
| `process(repo)` in `relay_once` | Call site from `relay_once`, callee `process`, arguments `[Position(0): Name("repo")]` |
| `repo = InvoiceRepo()` at module level of `worker.py` | Binding in the `File`, name `repo`, shape `Call("InvoiceRepo")` |
| `self.repo = InvoiceRepo()` in `__init__` | Binding in the class, name `repo` |
| `for r in repos:` | Binding `r`, shape `Item("repos", Iter)` |
| `for k, v in by_id.items():` | Bindings `k` and `v`, both `Item("by_id", Items)` |
| `httpx.get(f"{BILLING_URL}/v1/invoices/{invoice_id}")` | Argument `Position(0)`: `Template([Hole("BILLING_URL"), Text("/v1/invoices/"), Hole("invoice_id")])` |
| `[Invoice(x) for x in rows]` | `Collection(List, [Call("Invoice")])` |
| `client.get(*args, **kwargs)` | `[Position(0): Spread("args"), Keyword("**"): Spread("kwargs")]` |
| `def process(r): r.save()` | One return of `Literal(Null)` at line 2, the body can end |
| `def repo(): return InvoiceRepo()` | One return of `Call("InvoiceRepo")` |

**Acme Shop.** Stage 1 gives 77 call sites, 33 bindings and 19 returns, equal to `out/stage1.json`. `get_db`, which only yields, gets one return of `Literal(Null)`.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_pf1_call_in_a_comprehension_has_a_call_site` | Unit | `[f(x) for x in y]` in `g` gives a call site for `f` from `g` |
| `rule_pf2_positions_then_keywords` | Unit | `f(a, *b, c=1, **d)` gives `Position(0)`, `Position(1)` `Spread("b")`, `Keyword("c")`, `Keyword("**")` `Spread("d")` |
| `rule_pf3_fstring_holes` | Unit | `f"{BASE}/v1/invoices/{invoice_id}"` gives text `/v1/invoices/` between holes `BASE` and `invoice_id` |
| `rule_pf3_format_on_a_literal` | Unit | `"/{}/x".format(a)` gives `[Text("/"), Hole("a"), Text("/x")]` |
| `rule_pf3_plus_joins_strings` | Unit | `BASE + "/x"` gives `[Hole("BASE"), Text("/x")]` |
| `rule_pf3_unknown_hole` | Unit | `f"{f()}"` gives `[Unknown]` |
| `rule_pf4_module_binding_in_the_file` | Unit | `x = 1` at module level: `in` is the `File` |
| `rule_pf4_self_binding_in_the_class` | Unit | `self.repo = InvoiceRepo()` in a method: `in` is the class, name `repo`, shape `Call("InvoiceRepo")` |
| `rule_pf5_tuple_target` | Unit | `a, b = x` gives `Item("x", Index)` for both; `a, b = f(), 2` gives `Call("f")` and `Literal(Number)` |
| `rule_pf6_items_accessor` | Unit | `for k, v in d.items():` gives `Item("d", Items)` twice |
| `rule_pf6_iter_accessor` | Unit | `for r in repos:` gives `Item("repos", Iter)` |
| `rule_pf6_iter_over_a_call` | Unit | `for m in KafkaConsumer("t"):` gives `Item("KafkaConsumer", Iter)` |
| `rule_pf7_with_target` | Unit | `with SessionLocal() as db:` gives `db` with `Call("SessionLocal")` |
| `rule_pf8_bare_return_is_null` | Unit | `return` gives `Literal(Null)` |
| `rule_pf9_fall_through_gives_null` | Unit | `def f(x):\n    if x:\n        return 1` gives two returns: `Literal(Number)` and `Literal(Null)` |
| `rule_pf9_raise_ends_the_body` | Unit | `def f(): raise E()` gives no return |
| `rule_pf9_while_true_without_break` | Unit | `def f():\n    while True:\n        g()` gives no return |
| `shape_of_each_kind` | Unit | One case per row of the shape table |
| `acme_flow_facts_equal_the_reference_output` | Unit | Each Acme file's call sites, bindings and returns equal `out/stage1.json` |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| A `match` statement's branches: python-parsing.md does not say whether a `match` whose cases all return makes the end unreachable | PF9 for `match` |
| Is a binding recorded for a name a function declares `global` or `nonlocal`, and in which `in`? | PF4 for `global` |
