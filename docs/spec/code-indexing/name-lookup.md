# Feature: Name lookup

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I5`
Depends on: [python-references](./python-references.md)

## Objective

Resolution (stage 2a) turns an unresolved reference into an edge. This feature owns the order in which a name is looked up inside a project, how relative and star imports are read, which definition wins when a name is defined twice, and what kind of edge a call becomes. It records which rule connected each edge as `resolved_by`. Other projects, re-exports and receivers whose class must be worked out are separate features that plug into this order. When it is done, every reference that names a definition of the same project by import, `self`, the same file or its qualified name becomes exactly one edge, and every other reference stays unresolved.

## Interface

```rust
// src/use_cases/index/symbols.rs
pub struct SymbolTable { /* nodes by project and qualified name; import bindings by file */ }
impl SymbolTable {
    pub fn add_file(&mut self, file: &FileRef, module_path: &str, nodes: &[Node]);
    pub fn remove_file(&mut self, file: &FileRef);
    pub fn lookup(&self, project: &ProjectId, qualified_name: &str) -> Option<&Node>;
}

// src/use_cases/index/resolve.rs
pub fn resolve(reference: &UnresolvedReference, from: &Node, table: &SymbolTable) -> Option<Edge>;
```

`Resolution` is graph-model's ([provenance-and-resolution](../graph-model/provenance-and-resolution.md)). This feature gives `Import`, `SelfMember`, `SameFile` and `Project`.

The class kinds are `Class`, `Protocol`, `Enum` and `TypeAlias`. The callable kinds are `Function` and `Method`.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| RS1 | A name seen from a node inside a function is first looked up in that function's scope. When its first part is a parameter of the function, it resolves only through the parameter's class ([receiver-resolution](./receiver-resolution.md), [flow-types](./flow-types.md)); when its first part is a name bound in the function, it resolves only through that binding ([RS19](./receiver-resolution.md)). Otherwise it stays unresolved; the lookup does not go on to imports. python-parsing.md leaves parameters, names assigned more than once and loop targets to 2b, and every other receiver of unknown type unresolved (Stage 2a; Resolution, beyond step 5) | Indexer |
| RS2 | Any other name is looked up in this order, and the first hit wins and names the edge's `resolved_by`: (1) a name the file imported (a relative import is already absolute, [PR2](./python-references.md)), then the rest of the dotted name below its target: `Import`; (2) `self.<name>...`: a member of the class around the reference: `SelfMember`; (3) a definition in the same file: `SameFile`; (4) the whole name as a qualified name in the project: `Project`; (5) another project ([cross-project-imports](./cross-project-imports.md)) | Indexer |
| RS4 | An `Imports` reference resolves to the definition its dotted name names, or to the module's `File` when the name is a module. Its `resolved_by` is `Project` within the project and `CrossProject` across projects. A star import gives one `Imports` edge to the module's `File` and binds no names, so calls to names it brought in stay unresolved | Indexer |
| RS5 | When several nodes of the same file share the qualified name, the reference resolves to the one whose span starts last, by line and then by column, whatever its kind: a `Class` `f` followed by a `Function` `f` resolves to the function. A property's getter, setter and deleter are three `Method` nodes of one name, so a reference to the property resolves to the deleter when there is one, else the setter. This applies within a file; nodes of different files never share a qualified name and a scope | Indexer |
| RS6 | A `Calls` reference that resolves to a class kind gives an `Instantiates` edge. One that resolves to a callable kind, a `Variable`, a `Constant` or a `Field` gives a `Calls` edge. Any other target leaves it unresolved | Indexer |
| RS7 | `TypeOf`, `Returns` and `Extends` references resolve only to class kinds. `Decorates` and `References` never resolve to a `File`. A reference whose target breaks this stays unresolved | Indexer |
| RS8 | A resolved `Decorates` reference gives an edge from the decorator's node to the decorated node | Indexer |
| RS9 | A resolved edge keeps the reference's site and data, has the `TreeSitter` provenance, and is written with `resolve`, which keeps the reference's row, marked resolved ([SP5](./analysis-pipeline.md)) | Indexer |
| RS10 | A dotted name whose head resolves to a `File` continues as a member of that module: `module.name` resolves to the module's definition `name`, or to the submodule's `File` | Indexer |
| RS11 | A name whose parts are not all identifiers, such as a call on a call's result (`db.query(x).filter`), stays unresolved | Indexer |
| RS28 | A `Mounts`, `Handles`, `Injects` or `Exports` reference is looked up in the order of RS2: import, self member, same file, project, other project. The edge of `Mounts`, `Handles` and `Injects` has `resolved_by: Framework` ([E13](../graph-model/provenance-and-resolution.md)); an `Exports` edge keeps the `resolved_by` of the step that found it. The target must be: for `Mounts`, a `Variable` with role `App` or `Router`, or a `Route`; for `Handles`, a `Function` or `Method`; for `Injects`, a `Function`, `Method` or class kind (a provider); for `Exports`, any definition. Any other target leaves the reference unresolved. A pytest fixture reference keeps its own lookup ([PT5](./pytest-fixtures.md)) | Indexer |

## Behaviour

| Reference | Result |
|---|---|
| `g()` with `def g` in the same file | `Calls` to `g`, `SameFile`, the reference's site |
| `helper()` after `from pkg.util import helper` | `Calls` to `pkg.util.helper`, `Import` |
| `u.helper()` after `import pkg.util as u` | `Calls` to `pkg.util.helper`, `Import` |
| `self.total()` in a method of `Invoice` | `Calls` to `Invoice.total`, `SelfMember` |
| `Invoice()` after the import | `Instantiates`, `Import` |
| `pkg.models.Invoice` (written `..models.Invoice` in `pkg.sub.mod`) | `Imports` to `pkg.models.Invoice` |
| `f()` with two `f` | ends at ordinal 1 |
| `requests.get(...)` | unresolved: `requests` is not in the workspace |

A name the file imported from outside the workspace stops at the first rule of RS2: `fastapi.FastAPI` is never looked for in the project.

**Acme Shop.** 2a gives 18 `Imports` edges with `Project` and 5 with `CrossProject`, 7 `Calls` and 4 `Instantiates` with `Import`, 6 `Calls` and 2 `Instantiates` with `SameFile`, and `References` (3 `Import`, 6 `SameFile`), `TypeOf` (4 `Import`, 2 `SameFile`) and `Returns` (5 `Import`, 1 `SameFile`), as [acme-reference-graph](./acme-reference-graph.md) lists.

## Errors

None. A reference that cannot be resolved stays unresolved.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_rs1_parameter_does_not_fall_through_to_imports` | Unit | `from m import x` and `def f(x): x.g()`: `x.g` stays unresolved |
| `rule_rs2_call_to_a_function_in_the_same_file` | Unit | A `Calls` edge to it, `SameFile`, with the reference's site |
| `rule_rs2_call_to_an_imported_function` | Unit | Through `from pkg.util import helper`, the edge ends at `pkg.util.helper`, `Import` |
| `rule_rs2_call_through_an_alias` | Unit | `import pkg.util as u` then `u.helper()` ends at `pkg.util.helper` |
| `rule_rs2_self_method_call` | Unit | Ends at the method of the same class, `SelfMember` |
| `rule_rs2_project_qualified_name` | Unit | `pkg.util.helper()` with no import ends at it, `Project` |
| `rule_rs4_import_of_a_module_ends_at_its_file` | Unit | `import pkg.util` ends at `File` `src/pkg/util.py`, `Project` |
| `rule_rs4_star_import_gives_one_edge_to_the_file` | Unit | An `Imports` edge to the `File`, and a later call to a starred name stays unresolved |
| `rule_rs5_last_definition_wins` | Unit | Of two functions named `f`, the edge ends at ordinal 1 |
| `rule_rs5_later_function_beats_earlier_class` | Unit | `class f` at line 1 and `def f` at line 5: a call `f()` ends at the `Function`, and gives `Calls` |
| `rule_rs5_later_class_beats_earlier_function` | Unit | `def f` at line 1 and `class f` at line 5: `f()` ends at the `Class`, and gives `Instantiates` |
| `rule_rs5_property_resolves_to_the_deleter` | Unit | A property `p` with getter, setter and deleter: `self.p` ends at the deleter, the last defined |
| `rule_rs6_call_to_a_class_instantiates` | Unit | Kind `Instantiates` |
| `rule_rs7_type_of_needs_a_class` | Unit | `x: helper` where `helper` is a function stays unresolved |
| `rule_rs8_decorates_runs_from_the_decorator` | Unit | `@retry` on `f` gives an edge `retry` → `f` |
| `rule_rs8_outside_decorator_stays_unresolved` | Unit | `@staticmethod` on a method leaves its `Decorates` reference unresolved |
| `rule_rs10_module_member` | Unit | `import pkg.util` then `pkg.util.helper()` ends at `helper` |
| `rule_rs11_call_on_a_call_stays_unresolved` | Unit | `db.query(x).filter` stays unresolved |
| `rule_rs28_mounts_to_a_variable_without_role_stays_unresolved` | Unit | A `Mounts` reference naming a `Variable` with no role stays unresolved |
| `rule_rs28_mounts_resolves_to_app_router_or_route` | Unit | `Mounts` references naming an `App`, a `Router` and a `Route` each give an edge with `Framework` |
| `rule_rs28_handles_needs_a_callable` | Unit | `Handles` to a `Function` gives an edge; `Handles` naming a `Class` stays unresolved |
| `rule_rs28_injects_takes_a_class_provider` | Unit | `Depends(Settings)` with `Settings` a `Class` gives an `Injects` edge with `Framework`; one naming a `Constant` stays unresolved |
| `rule_rs28_exports_any_definition` | Unit | `__all__ = ["a"]` with `a` a `Variable` gives an `Exports` edge from the `File` |
| `rule_rs28_follows_the_rs2_order` | Unit | `Handles` naming `h` with an imported `h` and a same-file `h`: the edge ends at the imported one, `Framework` |
| `unknown_name_stays_unresolved` | Unit | `resolve` returns `None` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Resolving with a language server (`I11`) | Later | Not designed |

## Open questions

| Question | Blocks |
|---|---|
