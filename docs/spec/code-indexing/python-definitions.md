# Feature: Python definitions

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I14`
Depends on: [python-parser](./python-parser.md)

## Objective

Every definition in a Python file becomes a node: classes and the kinds of class Python has, functions, methods, properties, parameters, fields, constants, variables, type aliases and imports. This feature says which syntax gives which node kind, how each node's qualified name and ordinal are formed, and what is deliberately not a node. The data each node carries is [node-details](./node-details.md). When it is done, a Python file gives exactly one node per definition below, each with a stable id and a `Contains` edge from the node around it.

## Interface

Nodes are built with `Node::parsed` and `ParsedFrom::Source(Language::Python)` ([building-nodes](../graph-model/building-nodes.md)). The kinds are graph-model's ([node-kinds](../graph-model/node-kinds.md)).

| Node kind | From | Qualified name |
|---|---|---|
| `File` | Every `.py` and `.pyi` file ([PP5](./python-parser.md)) | Its path |
| `Class` | `class` | `<module>.<outer...>.<Name>` |
| `Protocol` | A class with a base `Protocol` imported from `typing` or `typing_extensions` in the same file | as `Class` |
| `Enum` | A class with a base `Enum`, `IntEnum`, `StrEnum`, `Flag` or `IntFlag` imported from `enum` in the same file | as `Class` |
| `EnumMember` | An assignment in the body of an `Enum` | `<enum>.<NAME>` |
| `Function` | `def` at module level, or inside a function | `<module>.<outer...>.<name>` |
| `Method` | `def` directly inside a class | `<class>.<name>` |
| `Property` | A method decorated with `@property`, or `@<name>.setter` or `@<name>.deleter` | `<class>.<name>` |
| `Parameter` | Each parameter of a function or method, except `self` and `cls` | `<function>.<param>` |
| `Field` | An annotated name in a class body, a plain assignment in a class body, the first `self.<name> = ...` in a method | `<class>.<name>` |
| `Constant` | A module-level assignment to a name in capitals, or one annotated `Final` | `<module>.<NAME>` |
| `Variable` | Any other module-level assignment, or a module-level annotated name with no value | `<module>.<name>` |
| `TypeAlias` | `type X = ...`, or `X: TypeAlias = ...` | `<module>.<X>` |
| `Import` | Each name an `import` statement binds | `<module>.<bound name>` |
| `Route` | The FastAPI profile ([fastapi-routes](./fastapi-routes.md)) | See [node-data](../graph-model/node-data.md) |
| `Command` | The argparse profile ([argparse-commands](./argparse-commands.md)) | See [node-data](../graph-model/node-data.md) |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| PD1 | A Python file gives a `File` node and no `Module` node: the file is the module | Indexer |
| PD2 | A `class` statement gives a `Class`, at module level or nested in a class or function. It is a `Protocol` when one base is the name `Protocol` bound in the same file by an import from `typing` or `typing_extensions`, and an `Enum` when one base is `Enum`, `IntEnum`, `StrEnum`, `Flag` or `IntFlag` bound by an import from `enum` | Indexer |
| PD3 | Each assignment to a name in the body of an `Enum` gives an `EnumMember` | Indexer |
| PD4 | A `def` directly inside a class body gives a `Method`, or a `Property` when it is decorated with `@property`, `@<name>.setter` or `@<name>.deleter`. Any other `def` gives a `Function` | Indexer |
| PD5 | The getter, setter and deleter of one property share one qualified name and get ordinals 0, 1 and 2, in source order | Indexer |
| PD6 | Each parameter gives a `Parameter`, child of its callable: positional-only, ordinary, `*args`, keyword-only and `**kwargs`, in that order. `*args` and `**kwargs` are named without stars. The first parameter of a method is skipped when it is named `self` or `cls` | Indexer |
| PD7 | A `Field` comes from an annotated name in a class body, a plain assignment in a class body, or `<first parameter>.<name> = ...` (also annotated or augmented) in a method that is not static. One node per name per class, at its first appearance in source order | Indexer |
| PD8 | A module-level assignment, including one inside `if`, `try`, `with`, `for` or `while` at module level, gives one node per target name: a `Constant` when the name matches `[A-Z][A-Z0-9_]*` or the annotation is `Final`, else a `Variable`. `a, b = ...` gives two. A module-level annotated name with no value is a `Variable`. A name assigned again at module level gets no second node | Indexer |
| PD9 | `type X = ...` and `X: TypeAlias = ...` give a `TypeAlias`. A plain `X = Union[...]` stays a `Variable` | Indexer |
| PD10 | Each name an `import` statement binds gives an `Import` node, child of the `File`. `import a.b` binds `a`; `import a.b as c` binds `c`; `from m import x as y` binds `y`. `from m import *` gives no `Import` node | Indexer |
| PD11 | A node's qualified name is the module name, then the names of the classes and functions around it, then its own name, joined by `.`. A `Parameter` is its callable's qualified name, `.`, its name. An `EnumMember` is its enum's qualified name, `.`, its name | Indexer |
| PD12 | A node's ordinal is the number of nodes of the same kind and qualified name that come before it in the file, in source order: a node comes before another when its span starts earlier, by line and then by column. So a name defined in both branches of an `if`, or in a `try` and its `except`, gets two nodes with ordinals 0 and 1 | Indexer |
| PD13 | A node's span covers the whole definition: from the start of `def` or `class` (not its decorators) to the end of its body; for a parameter, field, variable or constant, the span of its name | Indexer |
| PD14 | Variables local to a function are not nodes, with one exception owned by [FA2](./fastapi-routes.md). Lambdas, comprehensions and generator expressions are not nodes. The code of `if __name__ == "__main__":` belongs to the `File` | Indexer |
| PD15 | The kinds `Struct`, `Interface`, `Trait`, `Union`, `Namespace`, `Module`, `Export` and `Component` are never given for Python | Indexer |
| PD16 | Definitions nested in a function's `if`, `try`, `with`, `for` or `while` blocks are found as if they were in the function body; definitions in a class body's `if` and `try` blocks are found as if they were in the class body | Indexer |
| PD17 | An `import` statement that is not at module level, or not inside a module-level `if`, `try`, `with`, `for` or `while`, gives no `Import` node | Indexer |

## Behaviour

`class Invoice:` with `def total(self):` in `m.py` gives a `Class` `m.Invoice` and a `Method` `m.Invoice.total`, with `Contains` from the `File` to the class and from the class to the method. `total` has no `Parameter`, because `self` is skipped.

`def process(r): r.save()` in `src/billing/services.py` gives a `Function` `billing.services.process` and a `Parameter` `billing.services.process.r`.

`class Settings(BaseSettings): database_url: str = "postgresql://postgres@postgres/billing"` gives a `Class` and a `Field` `billing.settings.Settings.database_url`.

`MAX = 3` gives a `Constant`; `count = 0` gives a `Variable`. `INVOICE_CREATED = "invoice.created"` in `outbox.py` is a `Constant`.

**Acme Shop.** The code layer has 21 `File` nodes, 53 `Import`, 19 `Function`, 1 `Method`, 19 `Parameter`, 19 `Field`, 7 `Class`, 9 `Variable` and 2 `Constant` nodes, plus 3 `Route` and 3 `Command` nodes from the profiles.

## Errors

None. A node that breaks a graph-model rule is a bug; the parser never builds one.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_pd1_no_module_node` | Unit | A file gives one `File` and no `Module` |
| `rule_pd2_class_and_method_are_found` | Unit | `class Invoice:\n    def total(self): ...` gives `m.Invoice` and `m.Invoice.total`, with `Contains` file → class → method |
| `rule_pd2_protocol_from_typing` | Unit | `from typing import Protocol\nclass P(Protocol): ...` gives a `Protocol` |
| `rule_pd2_protocol_needs_the_import` | Unit | `class P(Protocol): ...` with no import gives a `Class` |
| `rule_pd2_enum_from_enum` | Unit | `from enum import IntEnum\nclass E(IntEnum): A = 1` gives an `Enum` |
| `rule_pd3_enum_member` | Unit | The same gives an `EnumMember` `m.E.A` |
| `rule_pd4_module_function_is_a_function` | Unit | Kind `Function` |
| `rule_pd4_property_decorator_gives_a_property` | Unit | Kind `Property` |
| `rule_pd5_property_parts_get_ordinals` | Unit | Getter, setter and deleter of `x` have ordinals 0, 1, 2 and different ids |
| `rule_pd6_self_is_skipped_and_stars_dropped` | Unit | `def f(self, a, *args, b, **kw)` in a class gives parameters `a`, `args`, `b`, `kw` |
| `rule_pd7_field_at_first_self_assignment` | Unit | `self.repo = x` in `__init__` and again in `reset` gives one `Field` `m.C.repo`, spanning the first |
| `rule_pd7_annotated_class_name_is_a_field` | Unit | `amount: Decimal` in a class body gives a `Field` |
| `rule_pd8_capital_assignment_is_a_constant` | Unit | `MAX = 3` gives a `Constant`; `count = 0` a `Variable` |
| `rule_pd8_final_is_a_constant` | Unit | `limit: Final = 3` gives a `Constant` |
| `rule_pd8_tuple_target_gives_two` | Unit | `a, b = 1, 2` gives two `Variable` nodes |
| `rule_pd9_type_alias_forms` | Unit | `type X = int` and `X: TypeAlias = int` give `TypeAlias`; `X = Union[int, str]` gives a `Variable` |
| `rule_pd10_import_nodes_per_bound_name` | Unit | `import a.b` gives `Import` `m.a`; `from x import y as z` gives `m.z`; `from x import *` gives none |
| `rule_pd11_nested_qualified_name` | Unit | `def outer(): def inner(): ...` gives `m.outer.inner` |
| `rule_pd12_name_defined_twice_gets_ordinals` | Unit | `try: def f(): ...\nexcept: def f(): ...` gives two `f` with ordinals 0 and 1 and different ids |
| `rule_pd13_span_covers_the_whole_definition` | Unit | A three-line function spans from its `def` line, column 0, to the end of its last line |
| `rule_pd14_locals_and_lambdas_are_not_nodes` | Unit | `def f(): x = 1; g = lambda: 2` gives only `f` |
| `rule_pd14_main_guard_belongs_to_the_file` | Unit | A call in `if __name__ == "__main__":` has the `File` as its `from` |
| `rule_pd16_def_inside_if_in_a_function` | Unit | `def f():\n    if x:\n        def g(): ...` gives `m.f.g` |
| `rule_pd17_function_level_import_gives_no_node` | Unit | `def f(): import os` gives no `Import` node |
| `acme_code_node_counts` | Store | Acme Shop's code layer has the counts above, with the ids of `graph.json` |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| python-parsing.md says a module-level `Variable` comes from "any other module-level assignment". Does an assignment inside a module-level `for` or `while` give a node? The reference output says yes | `rule_pd8_*` for loops |
| "A name in capitals": the reference output uses `[A-Z][A-Z0-9_]*`, so `_MAX` is a `Variable`. python-parsing.md does not give the pattern | `rule_pd8_capital_assignment_is_a_constant` for leading underscores |
