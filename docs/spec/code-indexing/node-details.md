# Feature: Node details

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I14`
Depends on: [python-definitions](./python-definitions.md)

## Objective

Each Python node carries the details its own lines show: its doc string, its signature, whether it is async, static, abstract or exported, its visibility, decorators, type parameters, annotations and default. A node kind carries its own data ([node-data](../graph-model/node-data.md)); this feature says how Python fills each field. Roles set by framework profiles are owned by those profiles. When it is done, every detail below is read from the node's own lines and nothing else.

## Interface

The data types are graph-model's: `Doc`, `TypeDecl`, `Callable`, `Member` and `Parameter { member, source }` ([node-data](../graph-model/node-data.md)).

| Detail | On | Field |
|---|---|---|
| `doc` | `File`, `Class`, `Protocol`, `Enum`, `Function`, `Method`, `Property` | `Doc::doc`, `TypeDecl::doc`, `Callable::doc` |
| `signature` | Callables and classes | `signature` |
| `is_async` | Callables | `Callable::is_async` |
| `is_static` | `Method` | `Callable::is_static` |
| `is_abstract` | `Method`, `Property`, classes | `is_abstract` |
| `is_exported` | Module-level definitions | `is_exported` |
| `visibility` | Every definition except `Parameter` | `visibility` |
| `decorators` | Callables and classes | `decorators` |
| `type_parameters` | Classes, callables, `TypeAlias` | `type_parameters` |
| `return_type` | Callables | `Callable::return_type` |
| `declared_type` | `Parameter`, `Field`, `Variable`, `Constant` | `Member::declared_type` |
| `default` | `Parameter`, `Field` | `Member::default` |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ND1 | `doc` is the first statement of the body, or of the module, when it is a string literal: its value. Otherwise empty | Indexer |
| ND2 | `signature` is the `def` or `class` line up to the colon that opens the body, its lines joined to one line with single spaces, comments dropped, a space after `(` and before `)` dropped, and a trailing comma before `)` dropped | Indexer |
| ND3 | `is_async` is true for `async def` | Indexer |
| ND4 | `is_static` is true for a `Method` with a decorator whose last dotted part is `staticmethod`. It is false on every other kind | Indexer |
| ND5 | `is_abstract` is true for a `Method` or `Property` with a decorator whose last dotted part is `abstractmethod`, and for a class with a base `ABC` | Indexer |
| ND6 | `is_exported` is true for a module-level definition whose name is in a literal `__all__` of its file. With no literal `__all__`, it is true for every module-level name not starting with `_`. It is false for nodes that are not at module level | Indexer |
| ND7 | `visibility` is `Public` for a dunder name (`__name__`, longer than four characters), `Private` for a name starting with `_` or `__`, and `Public` otherwise. A `Parameter` has none. Python never gives `Protected` or `Internal` ([N9](../graph-model/node-data.md)) | Indexer |
| ND8 | `decorators` holds each decorator's dotted name as written, without `@` and without arguments, in source order: `@app.get("/x")` is kept as `app.get`. A decorator that is not a dotted name is kept as its source text. Flags such as `is_static` are set as well, so the list is always complete | Indexer |
| ND9 | `type_parameters` holds each parameter of the 3.12 brackets as written (`class Box[T: int]:` gives `T: int`). Without brackets, a class takes the parameters of a base `Generic[...]`, each as written (`Generic[T]` gives `T`). `X: TypeAlias = ...` has none | Indexer |
| ND10 | `return_type` is the `->` annotation as written | Indexer |
| ND11 | `declared_type` is the annotation as written | Indexer |
| ND12 | `default` is the default value as written, cut at 80 characters. For a `Field` assigned in the class body it is the assigned value; a `Field` from `self.<name> = ...` has none | Indexer |

## Behaviour

- `def total(self) -> Decimal:` with the doc string `"An invoice."` gives `signature == "def total(self) -> Decimal"` and `doc == "An invoice."`.
- `async def get_invoice(invoice_id: int, db: Session = Depends(get_db)) -> Invoice:` gives `is_async`, `return_type == "Invoice"`, and on the parameter `db`, `declared_type == "Session"` and `default == "Depends(get_db)"`.
- `@router.get("/{invoice_id}", response_model=Invoice)` on that handler gives `decorators == ["router.get"]`.
- `class Settings(BaseSettings): database_url: str = "postgresql://postgres@postgres/billing"` gives on the field `declared_type == "str"` and `default == "\"postgresql://postgres@postgres/billing\""`.
- `_helper` is `Private`; `__init__` is `Public`; `__secret` is `Private`.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_nd1_doc_string_is_kept` | Unit | `doc == "An invoice."` |
| `rule_nd2_signature_joins_lines` | Unit | `def f(\n    a,\n    b,\n) -> int:` gives `"def f(a, b) -> int"` |
| `rule_nd3_async_def_sets_is_async` | Unit | `is_async == true` |
| `rule_nd4_staticmethod_sets_is_static` | Unit | `@staticmethod` gives `is_static` and `decorators == ["staticmethod"]` |
| `rule_nd5_abstractmethod_and_abc` | Unit | `@abstractmethod` on a method and a base `ABC` on a class both give `is_abstract` |
| `rule_nd6_all_decides_exported` | Unit | `__all__ = ["a"]` with `a` and `b` defined: `a` exported, `b` not |
| `rule_nd6_underscore_is_not_exported` | Unit | With no `__all__`, `_x` is not exported and `x` is |
| `rule_nd7_visibility_by_name` | Unit | `__init__` public, `_x` private, `__x` private, `x` public |
| `rule_nd8_decorator_without_arguments` | Unit | `@app.get("/x")` gives `app.get` |
| `rule_nd9_type_parameters_from_brackets_and_generic` | Unit | `class Box[T: int]:` gives `["T: int"]`; `class Box(Generic[T]):` gives `["T"]` |
| `rule_nd10_return_annotation_as_written` | Unit | `-> list[Invoice]` gives `"list[Invoice]"` |
| `rule_nd11_declared_type_as_written` | Unit | `x: Optional[int] = None` gives `"Optional[int]"` |
| `rule_nd12_default_is_cut_at_80` | Unit | A 100-character default keeps its first 80 characters |
| `acme_get_invoice_details` | Unit | The node of `get_invoice` has the data given in `graph.json` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Decorator arguments, except where a profile reads them | Not planned | The decorator's name is enough for every question |

## Open questions

| Question | Blocks |
|---|---|
| Does a `Property` that is not decorated `@abstractmethod`, in a class with base `ABC`, get `is_abstract`? python-parsing.md lists `Property` with "`@abstractmethod`, or a base `ABC`" and does not say which applies to which kind | `rule_nd5_abstractmethod_and_abc` for properties |
| Is a module-level `Import` node `is_exported`? `Import` has no data, so it cannot be; is the `__all__` rule silent for it? | none, unless `Import` gains data |
