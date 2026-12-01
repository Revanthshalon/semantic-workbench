# Feature: Re-exports

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I15`
Depends on: [cross-project-imports](./cross-project-imports.md)

## Objective

A package often re-exports its names from `__init__.py`: `from shared_api import Invoice` works because `shared_api/__init__.py` holds `from .models import Invoice`. The class is not defined in the package's `__init__.py`, so a plain lookup misses it. This feature follows such chains to the definition, within a project and across projects. When it is done, an import through a re-export ends at the class in `models.py`, marked `ReExport`, and a chain that loops or runs too long ends without an edge.

## Interface

No public items of its own. It extends the lookup of [name-lookup](./name-lookup.md) and [cross-project-imports](./cross-project-imports.md): when a dotted name's module part resolves to a module whose `File` holds no definition of the rest, the lookup follows the module's own imports.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| RS16 | When `m.x` names no definition in module `m`, and `m`'s `File` has an `Import` node binding `x`, the lookup continues at that import's target. The chain stops after 8 steps, or when it comes back to a module it has already visited, and the reference then stays unresolved | Indexer |
| RS17 | An edge whose lookup followed at least one re-export step has `resolved_by: ReExport`, whatever rule found the first module | Indexer |

## Behaviour

- `from shared_api import Invoice` in billing, with `shared_api/__init__.py` holding `from .models import Invoice`, gives an `Imports` edge to Class `shared_api.models.Invoice` with `ReExport`.
- `pkg/__init__.py` holding `from .a import x` and `pkg/a.py` holding `from pkg import x` loop: the chain visits `pkg`, `pkg.a`, then `pkg` again, and stops. The reference stays unresolved.
- A chain of nine `__init__.py` files each re-exporting the next stops after 8 steps.

Acme Shop has no re-exports: `shared_api/__init__.py` is empty.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_rs16_re_export_chain_across_projects` | Unit | `from shared_api import Invoice` ends at `shared_api.models.Invoice` |
| `rule_rs16_cycle_in_re_exports_ends` | Unit | The loop above returns `None` and ends |
| `rule_rs16_chain_stops_after_eight_steps` | Unit | A nine-step chain returns `None`; an eight-step chain resolves |
| `rule_rs17_re_export_names_the_edge` | Unit | The edge above has `resolved_by == ReExport` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Re-exports by assignment (`Invoice = models.Invoice`) or through a computed `__all__` | Not planned | Not a re-export by import |

## Open questions

| Question | Blocks |
|---|---|
| Does a star import in `__init__.py` (`from .models import *`) count as a re-export of every name of `models`? python-parsing.md names only `from .models import Invoice` | RS16 for star imports |
| Is a step one `Import` node followed, or one module visited? This spec counts one followed import as a step | `rule_rs16_chain_stops_after_eight_steps` |
