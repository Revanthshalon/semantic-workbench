# Feature: Stub files

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I14`
Depends on: [receiver-resolution](./receiver-resolution.md)

## Objective

A `.pyi` stub file annotates a module without running. It is read like a `.py` file for its definitions and annotations, but it never wins over the code it describes. This feature fixes where a stub's nodes live, which definition a reference ends at when both exist, how a stub's annotations fill gaps in the `.py` file, and that reach never treats a stub as code that runs. When it is done, a stub's annotations resolve calls that the `.py` file alone leaves unresolved, and no edge or reach record treats the stub as the code.

## Interface

No public items of its own. `PythonParser` claims `.pyi` ([PP7](./python-parser.md)), and `module_path` gives a stub the module name of its `.py` file ([PP1](./python-parser.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| PS1 | A `.pyi` file is read like a `.py` file, by every rule of stage 1. Its nodes belong to its own `File`, so a stub and its `.py` file give nodes with the same qualified names and different ids | Indexer |
| PS2 | When a reference's name matches a definition in both the `.py` file and the `.pyi` file of a module, it resolves to the `.py` definition | Indexer |
| PS3 | When a `Parameter`, `Field`, `Function` or `Method` of a `.py` file has no annotation, and the `.pyi` file of the same module annotates the same qualified name, the stub's annotation is used by 2a and 2b as if it were written on the `.py` node. An edge that rests on it has `resolved_by: Annotation` | Indexer |
| PS4 | A `.pyi` file is never a root of reach, and reach never follows an edge into a node of a `.pyi` file. A stub's nodes get no reach records | Indexer |

## Behaviour

`src/billing/repo.py` holds `def find(id): ...` and `src/billing/repo.pyi` holds `def find(id: int) -> Invoice: ...`. Then:

- the stub gives its own `File` `src/billing/repo.pyi`, a `Function` `billing.repo.find` and a `Parameter` `billing.repo.find.id`, with ids that differ from the `.py` file's;
- `from billing.repo import find` resolves to the `.py` function (PS2);
- `x = find(1); x.total()` resolves to `Invoice.total`, because the stub gives `find` its return class (PS3);
- reach from any binary never reaches `repo.pyi` (PS4).

Acme Shop has no stub files.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_ps1_stub_nodes_belong_to_their_own_file` | Unit | The `.pyi` file's `Function` has the same qualified name as the `.py` one, a different id, and a `Contains` edge from the stub's `File` |
| `rule_ps2_reference_prefers_the_py_definition` | Unit | `from billing.repo import find` ends at the `.py` node |
| `rule_ps3_annotation_found_only_in_the_stub` | Unit | The call above resolves to `Invoice.total` with `Annotation` |
| `rule_ps3_py_annotation_wins` | Unit | When both annotate, the `.py` annotation is used |
| `rule_ps4_stub_is_never_reached` | Unit | No reach record names a node of `repo.pyi` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Stubs of installed packages (typeshed) | Not planned | Code outside the workspace is not indexed |

## Open questions

| Question | Blocks |
|---|---|
| python-parsing.md says only that "reach never treats a stub as code that runs". PS4 reads that as "no reach records for stub nodes"; the owner should confirm | `rule_ps4_stub_is_never_reached` |
| Does a stub annotation that fills a gap also give the `.py` node a `TypeOf` or `Returns` edge, or does it only serve the receiver? | PS3, edge counts |
