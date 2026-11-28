# Spec template

Specs are written at two levels. Each **module** has a folder, `docs/spec/<module-id>/`. In it, `README.md` is the module overview, and each **feature** has its own file, `<feature-id>.md`. A feature is one capability that can be built and tested without reading the other features, except the ones it names under Depends on.

Copy the matching template below into a new file, keep every heading in the same order, and replace each instruction in *italics*. A heading with nothing to say keeps the heading and the line `None.`

## How to write a spec

- **One feature per file.** The feature id is kebab-case, chosen once and never renamed. It is listed in the module's `README.md` and in [capability-map.md](./capability-map.md). A feature that needs two unrelated sets of tests is two features.
- **The spec is the source of truth.** Where it consolidates an older page in `docs/`, it copies what that page decided, rule ids and values unchanged. It never says "see domain-model.md" for a rule: the rule is written here. Links to older pages are for background only.
- **Each rule lives in exactly one feature.** Another feature that relies on it names the rule id and links the feature that owns it. It does not copy the rule.
- **No plan references.** A spec says what is true when the feature is done, not how the work is cut. It names no task, slice, step or wave of an implementation plan. Plans link to specs, never the other way round.
- **Depends on is transitive.** A feature lists the features it uses directly; a reader also reads each listed feature's own Depends on.
- **Rule tests may run through a later feature.** A feature that owns a Build or Graph rule names the rule's tests. Those tests run through the constructor or `Graph::validate` that checks the rule, and pass once that feature is done. The module README says which.
- **Every rule has an id and an Enforced column.** Keep existing ids (`N3`, `C10`, `X2`). A new rule takes the next free id of its group and is never renumbered. Enforced is one of:
  - **Type**: the Rust types cannot hold a broken value.
  - **Build**: building the value is refused.
  - **Graph**: checked by `Graph::validate` over a finished graph.
  - **Indexer**: kept by how the indexer runs. No value is checked.
  - **Command**: kept by how a command behaves, proven by a test that runs it.
  - **CI**: a CI job fails when the rule breaks, such as a lint in `Cargo.toml` or `cargo deny check`.
  - **Review**: only a reviewer can catch a break of the rule.
- **Exact values.** Names, paths, flags, exit codes, error codes and expected outputs are written in full, in code spans. "A suitable error" is not a value.
- **Every success criterion is a test.** Give the test's name and what it asserts. A criterion no test can check is an open question.
- **Plain language.** Short sentences, active voice, one term per thing. Terms come from [GLOSSARY.md](../GLOSSARY.md). A new term is added there in the same change.
- **No implementation detail the spec does not need.** Function bodies, private helpers and file splits belong in the implementation plan, not here. Public types and signatures belong here when another feature depends on them.
- **Review before merge.** A spec is drafted, then reviewed by someone who did not draft it, against the pages it consolidates. The reviewer checks that no rule was lost, changed or invented.

---

## Module overview: `README.md`

```markdown
# Module: *Module name*: R*N*

Status: *draft | approved | implemented*
Module id: `*module-id*`
Capabilities: *ids from the product capability map, such as `C1` to `C10`*
Depends on: *module ids, or `none`*
Consolidates: *the docs pages and ADRs whose decisions this module's specs now hold*

## Objective

*What the module does, for whom, and why, in three to six sentences.*

## Features

| Feature | Covers | Rules | Depends on |
|---|---|---|---|
| [*feature-id*](./*feature-id*.md) | *One line* | *Rule ids it owns* | *Feature ids, or `none`* |

## Shared decisions

*Decisions that hold for every feature of the module, with the reason for each: the tech stack, the code style snippet, the commands, the project structure, the boundaries. A feature repeats none of them.*

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|

## Open questions

| Question | Blocks |
|---|---|
```

---

## Feature spec: `<feature-id>.md`

```markdown
# Feature: *Feature name*

Status: *draft | approved | implemented*
Module: [`*module-id*`](./README.md)
Capabilities: *ids from the product capability map*
Depends on: *feature ids, each linked, or `none`*

## Objective

*What this feature does and why, in two to five sentences. End with one sentence on what is true when it is done.*

## Interface

*What other features use: public types, functions, commands, files or tool calls, with exact signatures, names and fields.*

## Rules

| Id | Rule | Enforced |
|---|---|---|
| *X1* | *One rule, in one or two sentences* | *Type, Build, Graph, Indexer, Command, CI or Review* |

## Behaviour

*How the feature behaves in the cases a reader would ask about: the normal case first, then each edge case and failure, with the exact output or error. Use the Acme Shop workspace for examples.*

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| *What went wrong* | *The exact error type, code or message* | *0, 1 or 2, or `n/a` for a library* |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| *`rule_n3_refuses_service_in_project_scope`* | *Unit, Store or Binary* | *The exact condition* |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|

## Open questions

| Question | Blocks |
|---|---|
```
