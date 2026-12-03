# Feature: Cross-references

Status: draft
Module: [`configuration`](./README.md)
Capabilities: `C10`
Depends on: [project-list](./project-list.md), [binaries-and-frameworks](./binaries-and-frameworks.md), [local-dependencies](./local-dependencies.md), [runtime-links](./runtime-links.md), [stacks](./stacks.md)

## Objective

The configuration's sections refer to each other: a dependency, a link or a stack names a project, and a link or a service mapping names a binary. This feature checks every such reference that the configuration alone can settle, and that the import names other projects use are unique. A dangling name is found by `check`, before an index, instead of as a missing edge later. When it is done, `validate` refuses a reference to a project or a binary that does not exist, a dependency or link to its own project, a repeated binary name, and a repeated import name.

## Interface

None. The rules are checked by `validate` ([validated-model](./validated-model.md)) over the types of the features it depends on.

**Where each reference points.**

| Field | Names | Must exist in |
|---|---|---|
| `projects[i].dependencies.local[j].project` | a project | `projects`, and not project `i` |
| `projects[i].links[j].project` | a project | `projects`, and not project `i` |
| `compose[i].projects[j]` | a project | `projects` |
| `compose[i].services.<name>.project` | a project | `projects` |
| `projects[i].links[j].binary` | a binary | project `i`'s `binaries` |
| `compose[i].services.<name>.binary` | a binary | the `binaries` of the project the mapping names |
| `projects[i].compose.services.<name>.binary` | a binary | project `i`'s `binaries` |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CF6 | Every project named in `dependencies.local`, `links`, `compose[].projects` (when given) or `compose[].services` exists. A dependency or a link never names its own project | Build |
| CF7 | Every `binary` named exists in the project it refers to. Binary names are unique within a project | Build |
| CF8 | `import_names` are unique across the workspace | Build |

## Behaviour

**Acme Shop passes.** The shared stack names `billing-api` and `ledger-api`, both listed. Every link names a binary of its own project: `api` and `worker` in `billing-api`, `consumer` in `ledger-api`, `admin` in `web-app`. No import names are written.

**The sample passes.** `billing-api`'s dependency on `shared-api` and `web-app`'s link to `billing-api` name listed projects other than their own. The shared stack's `billing` maps to `billing-api`'s `api`, which exists.

**A link to an unknown project.** In a file whose first project is `billing-api`, `{project: billing-ap, via: http}` gives CF6 at `projects[0].links[0].project`.

**A project naming itself.** `billing-api` with `dependencies.local: [{project: billing-api}]` gives CF6. So does `billing-api` with `{project: billing-api, via: http}`.

**A stack naming an unknown project.** `compose[0].projects: [billing-api, billing]` with no project `billing` gives CF6 at `compose[0].projects[1]`.

**An unknown binary.** `{service: kafka, via: topic, name: invoice.created, role: publish, binary: relay}` in `billing-api`, which has no `relay`, gives CF7 at `projects[1].links[0].binary` in Acme's order. A shared stack mapping `billing: {project: billing-api, binary: relay}` gives CF7 too.

**A binary name twice.** Two binaries named `api` in `billing-api` give CF7 at the second one's `name`. Binaries named `api` in `billing-api` and in `ledger-api` are fine: uniqueness is within a project.

**An import name twice.** `shared-api` and `billing-api` both writing `import_names: [shared_api]` give CF8.

## Errors

Messages are exact templates ([config-errors](./config-errors.md#messages)). The field is the referring field.

| Condition | Error or code | Field and message | Exit code |
|---|---|---|---|
| A project that does not exist | `ConfigProblem { rule: Cf6, .. }` | `no project named "<id>"` | `1` |
| A dependency or a link to its own project | `ConfigProblem { rule: Cf6, .. }` | `"<id>" is this project: name another one` | `1` |
| A binary that does not exist in the project referred to | `ConfigProblem { rule: Cf7, .. }` | `project "<project>" has no binary named "<binary>"` | `1` |
| A binary name repeated in one project | `ConfigProblem { rule: Cf7, .. }`, at the second `projects[<i>].binaries[<j>].name` | `"<name>" is already a binary of this project` | `1` |
| An import name used by two projects | `ConfigProblem { rule: Cf8, .. }`, at the second `projects[<i>].import_names[<j>]` | `import name "<name>" is also used by project "<id>"`, `<id>` being the first | `1` |

## Success criteria

The rule tests run through `validate` ([validated-model](./validated-model.md)).

| Test | Level | Asserts |
|---|---|---|
| `problem_names_its_field` | Unit | A link to an unknown project gives exactly one problem, `Cf6` with `field == "projects[0].links[0].project"` |
| `rule_cf6_dependency_on_its_own_project_is_a_problem` | Unit | `billing-api` depending on `billing-api` gives exactly one problem, `Cf6` at `projects[0].dependencies.local[0].project` |
| `rule_cf6_link_to_its_own_project_is_a_problem` | Unit | `billing-api` linking to `{project: billing-api, via: http}` gives exactly one problem, `Cf6` |
| `rule_cf6_stack_names_an_unknown_project` | Unit | `compose[0].projects: [billing-api, billing]` with no `billing` gives exactly one problem, `Cf6` at `compose[0].projects[1]` |
| `rule_cf6_service_mapping_names_an_unknown_project` | Unit | A shared stack mapping `billing: {project: billing}` with no `billing` gives exactly one problem, `Cf6` |
| `rule_cf7_link_names_an_unknown_binary` | Unit | A link with `binary: relay` in a project with no `relay` gives exactly one problem, `Cf7` |
| `rule_cf7_service_mapping_names_an_unknown_binary` | Unit | `billing: {project: billing-api, binary: relay}` gives exactly one problem, `Cf7` |
| `rule_cf7_project_stack_names_an_unknown_binary` | Unit | `projects[0].compose.services: {api: {binary: relay}}` gives exactly one problem, `Cf7` |
| `rule_cf7_binary_name_twice_is_a_problem` | Unit | Two binaries `api` in one project give exactly one problem, `Cf7` at `projects[0].binaries[1].name` |
| `same_binary_name_in_two_projects_is_allowed` | Unit | `api` in `billing-api` and in `ledger-api` gives no problem |
| `rule_cf8_import_name_twice_is_a_problem` | Unit | `shared-api` and `billing-api` both with `import_names: [shared_api]` give exactly one problem, `Cf8` |
| `rule_cf6_message_text` | Unit | `{project: billing-ap, via: http}` as the first link of the first project prints `projects[0].links[0].project: no project named "billing-ap" (CF6)`; `billing-api` depending on itself prints `projects[0].dependencies.local[0].project: "billing-api" is this project: name another one (CF6)` |
| `rule_cf7_message_text` | Unit | A link with `binary: relay` in `billing-api` prints `projects[0].links[0].binary: project "billing-api" has no binary named "relay" (CF7)`; two binaries `api` print `projects[0].binaries[1].name: "api" is already a binary of this project (CF7)` |
| `rule_cf8_message_text` | Unit | `shared-api` and `billing-api` both with `import_names: [shared_api]` print `projects[1].import_names[0]: import name "shared_api" is also used by project "shared-api" (CF8)` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The references that need the compose files: `CF14`, `CF15`, `CF16`, `CF18` | `workspace-indexing` | A service or a network is known only once the files are read |

## Open questions

| Question | Blocks |
|---|---|
| Is a project listed twice in one stack's `projects` a problem, and under which rule? | cross-references |
