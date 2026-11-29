# Feature: The `python` skill

Status: draft
Module: [`skills`](./README.md)
Capabilities: `K1`
Depends on: [skill-files](./skill-files.md)

## Objective

Every workspace starts from the same guide for each language, so every AI tool follows the same conventions. The `python` skill holds the best practices for writing and changing Python code, and the habits that help Workbench read that code: annotations, path dependencies, and `links` entries for calls across projects. This feature fixes the skill's front matter, its sections and the advice each must hold. The conventions themselves are placeholders until the project owner refines them. When it is done, the text in `templates/skills/python/SKILL.md` has every section below in order, and its advice about Workbench matches what Workbench does.

## Interface

The file `templates/skills/python/SKILL.md`, embedded as the `SharedSkill` named `python` in `SHARED_SKILLS` ([skill-files](./skill-files.md#interface)) and written by `init` to `.workbench/skills/python/SKILL.md`.

Its front matter, exactly:

```markdown
---
name: python
description: Conventions for writing and changing Python code in this workspace. Read before editing any .py file.
---
```

Its sections, in this order:

| Heading | Says |
|---|---|
| `# Python` | The title |
| `## Types` | Annotate every parameter and every return type, including `-> None`. Annotate fields on classes. Prefer `X \| None` to `Optional[X]`. Put imports that only serve type checking under `if TYPE_CHECKING:`. Annotations also help Workbench: a call on an annotated parameter or field resolves directly, without waiting for every caller to agree |
| `## Layout and tools` | One project, one `pyproject.toml`, code under `src/<import_name>/`. Dependencies with the project's manager (`uv` or `poetry`); a local dependency on another project is a path dependency, so Workbench can read it. Format and lint with `ruff`. Type-check with `mypy` or `pyright` |
| `## Code` | Small functions with one job. A module-level side effect only in an entry file. Raise specific exceptions; never a bare `except:`. Configuration through a settings class (such as pydantic `BaseSettings`), never `os.environ` read in many places. HTTP clients and message producers are created once and passed in |
| `## Tests` | `pytest`. Tests under `tests/`, named `test_*.py`. Shared fixtures in `conftest.py`. One behaviour per test, named after the behaviour. A FastAPI route is tested through `TestClient(app)` with the full path. Before changing shared code, run `workbench impact <node> --tests` and run what it lists |
| `## Across projects` | An HTTP call to another project, or a message to a topic or queue, needs a `links` entry in `.workbench/config.yml`; `workbench status` warns when one is missing. Before changing a model in a shared library, check its API and event contracts with `workbench impact` |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| SK13 | The skill's front matter is exactly `name: python` and the `description` given under Interface | Review |
| SK14 | The skill has the six headings under Interface, in that order, and no other `#` or `##` heading | Review |
| SK15 | What the skill says about Workbench matches what Workbench does: annotations let a call resolve without flow types; a local dependency is read when it is a path dependency; `workbench impact <node> --tests` lists the tests to run; a call or a message across projects needs a `links` entry, and `workbench status` warns when one is missing | Review |

The conventions that are not about Workbench (types, layout, code style, tests) are the project owner's to set. They hold as placeholders and no rule fixes them.

## Behaviour

**An AI tool editing billing.** Claude Code, opened at `~/acme/workspace` with the skills linked, is asked to add a parameter to a function in `billing`. It loads the `python` skill because the file is a `.py` file, and annotates the new parameter (`## Types`).

**A new HTTP call.** The AI tool adds a call from `billing` to a `ledger` route. The skill tells it the call needs a `links` entry, so it suggests one to the user (`## Across projects`, SK15). Matching HTTP calls to routes is owned by [http-call-matching](../code-indexing/http-call-matching.md).

**A team's edits.** The team may change its copy in `.workbench/skills/python/`. The rules here hold for the text `workbench` ships.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `python_skill_front_matter` | Unit | The front matter of the `python` skill's text holds `name: python` and exactly the `description` under Interface (SK13) |
| `python_skill_has_its_sections_in_order` | Unit | The `#` and `##` headings of the text are, in order, `# Python`, `## Types`, `## Layout and tools`, `## Code`, `## Tests`, `## Across projects`, and no others (SK14) |
| `python_skill_workbench_advice` | Unit | Under `## Tests` the text holds `workbench impact <node> --tests`; under `## Across projects` it holds `links` and `workbench status` (SK15) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The best practices of TypeScript and Angular (`K4`) | Release 2 | A skill of its own, `typescript` |

## Open questions

| Question | Blocks |
|---|---|
| The project owner will refine the Python conventions (issue #15). Every convention under `## Types`, `## Layout and tools`, `## Code` and `## Tests` is a placeholder until then | The final text of the skill |
| Which type checker, `mypy` or `pyright`, and how strict? The draft marks it `TO_REFINE` | `## Layout and tools` |
