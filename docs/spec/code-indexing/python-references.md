# Feature: Python references

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I15`
Depends on: [python-definitions](./python-definitions.md)

## Objective

Every place a Python file names something defined elsewhere becomes an unresolved reference: imports, calls, base classes, decorators, types in annotations, return annotations, names used as values, and names in `__all__`. The parser records each one with the name as written, its kind and its site, and resolution turns it into an edge later. This feature says which syntax gives which reference, which node it starts at, and what its name and site are. When it is done, a Python file gives one reference per row of the table below, each with a stable id, and nothing that needs another file.

## Interface

References are built with `UnresolvedReference::new(from, name, kind, site)` ([unresolved-references](../graph-model/unresolved-references.md)). The edge kinds are graph-model's ([edge-kinds](../graph-model/edge-kinds.md)).

| Kind | From | Source node (`from`) | Name |
|---|---|---|---|
| `Imports` | `import a.b`, `from a import b`, with or without `as`, relative or absolute | The `File` | The dotted target ([PR2](#rules)) |
| `Calls` | A call expression | The node the call is in, or the `File` at module level | The callee as written |
| `Extends` | A base in a `class` statement | The class | The base as written |
| `Decorates` | A decorator | The decorated node | The decorator's dotted name |
| `TypeOf` | A class named in an annotation of a `Parameter`, `Field`, `Variable` or `Constant` | The annotated node | Each dotted name in the annotation |
| `Returns` | A class named in a return annotation | The callable | Each dotted name in the annotation |
| `References` | A name used as a value and not called | The node it appears in | The dotted name |
| `Exports` | A name in a literal `__all__` | The `File` | The name |
| `Overrides` | A method of a class that has at least one base | The method | The method's name |

`Instantiates` and `Implements` are never recorded by the parser: resolution gives them in place of `Calls` and `Extends` ([RS6](./name-lookup.md), [RS25](./class-hierarchy.md)). The FastAPI and argparse profiles add `Mounts`, `Handles` and `Injects` references ([fastapi-routes](./fastapi-routes.md), [fastapi-providers](./fastapi-providers.md), [argparse-commands](./argparse-commands.md), [pytest-fixtures](./pytest-fixtures.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| PR1 | Each reference has `from` (the node the reference appears in, or the `File` at module level), the name as written, its kind and its site. Code in a lambda, comprehension or generator expression belongs to the node around it. A decorator's own calls, and a class's base expressions, belong to the node around the decorated definition | Indexer |
| PR2 | An `import` statement gives one `Imports` reference per name it binds, from the `File`, at the statement's site. `import a.b` is named `a.b`. `from a import b` is named `a.b`. Its data is `specifier` (the module as written, with leading dots, then `.` and the name), `alias` (the `as` name, or none) and `type_only` | Indexer |
| PR3 | `from x import *` gives one `Imports` reference named the module `x`, with `specifier` the module as written. It binds no names | Indexer |
| PR4 | An import inside `if TYPE_CHECKING:` or `if typing.TYPE_CHECKING:` has `type_only: true`. Every other import has `type_only: false` | Indexer |
| PR5 | A call gives a `Calls` reference named the callee's source text: `process`, `self.repo.save`, `models.Invoice`, `TestClient(app).get`. Its site is the start of the call, except when the callee is an attribute of something that is not a dotted name, such as `db.query(x).filter`: then the site is the start of the attribute's name | Indexer |
| PR6 | Each base of a `class` statement gives an `Extends` reference from the class, named the base's dotted name, or its source text when it is not a dotted name, at the base's site | Indexer |
| PR7 | Each decorator gives a `Decorates` reference from the decorated node, named the decorator's dotted name without arguments ([ND8](./node-details.md)), at the decorator's site. Resolution turns it around: the edge runs from the decorator's node to the decorated node ([RS8](./name-lookup.md)) | Indexer |
| PR8 | Each dotted name inside the annotation of a `Parameter`, `Field`, `Variable` or `Constant` gives a `TypeOf` reference from that node, including names inside `Optional[...]`, `list[...]`, `X | None`, subscripts and string annotations. A name that is a Python builtin, or `None`, gives none. The site is the annotation's start | Indexer |
| PR9 | Each dotted name inside a return annotation gives a `Returns` reference from the callable, by the same rules as PR8 | Indexer |
| PR10 | A dotted name used as a value and not called gives a `References` reference: an argument of a call, the value of an assignment, a returned or yielded value, a default, an element of a list, tuple, set or dict value, a hole of an f-string, an operand of `+` or another binary operator, the value of a subscript, an awaited or starred value, a branch of a conditional expression, the value iterated by `for`, the value of `with`. A name whose first part is a parameter or a name bound in the enclosing function, or is a builtin, gives none | Indexer |
| PR11 | An argument that a profile reference already covers gives no `References`: the first argument of `Depends(...)` and `Security(...)`, the first argument of `include_router(...)`, and the `response_model=` of a route decorator | Indexer |
| PR12 | Each string in a literal `__all__` list or tuple at module level gives an `Exports` reference from the `File` | Indexer |
| PR13 | Each `Method` of a class with at least one base gives an `Overrides` reference from the method, named the method's name, at the method's site | Indexer |
| PR14 | The defaults of a function's parameters belong to the function: their calls and references start at it | Indexer |

## Behaviour

| Python | Gives |
|---|---|
| `import shared_api.models` | `Imports` named `shared_api.models`, `specifier: "shared_api.models"`, from the file |
| `from shared_api.models import Invoice as Inv` | `Imports` named `shared_api.models.Invoice`, `specifier: "shared_api.models.Invoice"`, `alias: "Inv"`, and an `Import` node `Inv` |
| `from ..models import Invoice` | `Imports` named `..models.Invoice`, `specifier: "..models.Invoice"` |
| `def f(): g()` | `Calls` named `g`, from `f` |
| `self.total()` | `Calls` named `self.total` |
| `models.Invoice()` | `Calls` named `models.Invoice` |
| `class A(Base):` | `Extends` named `Base`, from `A` |
| `@retry` on `f` | `Decorates` named `retry`, from `f` |
| `invoice: Optional["Invoice"]` | `TypeOf` named `Invoice`; `Optional` is not a builtin and gives `TypeOf` named `Optional`, which stays unresolved |
| `Thread(target=work)` | `Calls` named `Thread`, and `References` named `work` |

Two calls on two lines are two references with different ids.

**Callbacks.** PR10 is how a function passed as a value is reached: `Thread(target=f)`, `signal.signal(SIGTERM, stop)`, `atexit.register(f)`, `executor.submit(job)`, `parser.set_defaults(func=f)` and `background_tasks.add_task(send_receipt)` all give `References` to the function ([plain-binaries](./plain-binaries.md)).

**Acme Shop.** `engine = create_engine(settings.database_url)` in `db.py` gives `Calls` named `create_engine` and `References` named `settings.database_url`, both from the `File`. Before resolution the code layer holds 30 `Imports` references that stay unresolved, among the 112 left after stage 2 ([acme-reference-graph](./acme-reference-graph.md)).

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_pr1_call_in_a_lambda_belongs_to_the_function` | Unit | `def f(): g = lambda: h()` gives `Calls` `h` from `f` |
| `rule_pr2_import_module` | Unit | `import shared_api.models` gives one `Imports` named `shared_api.models`, from the file |
| `rule_pr2_from_import_with_alias` | Unit | `from shared_api.models import Invoice as Inv` gives the name `shared_api.models.Invoice`, `alias == Some("Inv")` |
| `rule_pr2_relative_import_keeps_its_dots` | Unit | `from ..models import Invoice` gives the name `..models.Invoice` |
| `rule_pr3_star_import_gives_one_reference` | Unit | `from shared_api.models import *` gives one `Imports` named `shared_api.models` |
| `rule_pr4_type_checking_import_is_type_only` | Unit | An import under `if TYPE_CHECKING:` has `type_only == true`; one outside has `false` |
| `rule_pr5_call_inside_a_function` | Unit | `def f(): g()` gives `Calls` named `g`, from `f` |
| `rule_pr5_method_call_on_self` | Unit | `self.total()` gives the name `self.total` |
| `rule_pr5_dotted_call` | Unit | `models.Invoice()` gives the name `models.Invoice` |
| `rule_pr5_chained_call_site` | Unit | `db.query(x).filter(y)` gives `filter`'s reference the site of `filter` |
| `rule_pr6_base_class` | Unit | `class A(Base):` gives `Extends` named `Base`, from `A` |
| `rule_pr7_decorator` | Unit | `@retry` gives `Decorates` named `retry`, from the function |
| `rule_pr8_types_in_annotations` | Unit | `x: Optional[list["Invoice"]]` gives `TypeOf` for `Optional` and `Invoice`, and none for `list` |
| `rule_pr9_return_annotation` | Unit | `-> Invoice | None` gives one `Returns` named `Invoice` |
| `rule_pr10_callback_is_a_reference` | Unit | `Thread(target=work)` gives `References` named `work` |
| `rule_pr10_local_name_is_not_a_reference` | Unit | `def f(x): g(x)` gives no `References` |
| `rule_pr11_depends_argument_is_not_a_reference` | Unit | `db = Depends(get_db)` gives no `References` named `get_db` |
| `rule_pr12_all_gives_exports` | Unit | `__all__ = ["a", "b"]` gives two `Exports` |
| `rule_pr13_method_of_a_subclass_gives_overrides` | Unit | `class B(A):\n    def save(self): ...` gives `Overrides` named `save`; a class with no base gives none |
| `rule_pr14_default_belongs_to_the_function` | Unit | `def f(x=g()): ...` gives `Calls` `g` from `f` |
| `two_calls_on_two_lines_are_two_references` | Unit | Different sites, different ids |
| `acme_stage1_references_equal_the_reference_output` | Unit | Each Acme file's references equal `out/stage1.json`, ids included |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| References through `getattr` with a computed name, a dict of functions, monkey patching | Not planned | No static form |

## Open questions

| Question | Blocks |
|---|---|
| Owner decision: how is a relative import named? The reference output names it by its absolute target (`from ..models import x` in `pkg.sub.mod` gives `pkg.models.x`), while the earlier design names it with its dots and makes it absolute at resolution. The name is hashed into the reference id. Reviewer's recommendation: the absolute target is the name and `specifier` keeps the dots; RS3 would then move into PR2, and `rule_pr2_relative_import_keeps_its_dots` becomes `rule_pr2_relative_import_is_named_absolute` | `rule_pr2_relative_import_keeps_its_dots`, ids of relative imports |
| How the `Overrides` reference is named and placed is not given; this spec uses the method's name at the method's site | `rule_pr13_method_of_a_subclass_gives_overrides` |
| Owner decision: does an `import` inside a function give an `Imports` reference? python-parsing.md's references table gives every `import` an `Imports` edge from the `File`; the reference output (`stage1.py`) gives none and treats the bound name as a local of the function | PR2 for function-level imports |
