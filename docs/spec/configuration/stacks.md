# Feature: Stacks

Status: draft
Module: [`configuration`](./README.md)
Capabilities: `C8`, `C9`
Depends on: [project-list](./project-list.md)

## Objective

A stack is all the services that run together under one Compose name, from one compose file or several. Most of a stack is read from its compose files; the configuration fills the gaps they leave: the files and their order, a Compose name set with `-p`, a network's real name built from a variable, and which project and binary a service runs. This feature defines the top-level `compose` list of shared stacks and a project's own `compose` block. When it is done, `SharedStack`, `ProjectStack` and their mappings exist, and `validate` refuses a compose file in two stacks, two stacks with one Compose name, and a Compose name of the wrong form.

## Interface

**YAML fields** of each entry of the top-level `compose` list, one shared stack each.

| Field | Required | Default | Meaning |
|---|---|---|---|
| `files` | yes | | The stack's compose files, relative to the workspace root or absolute, in the order Docker is given them with `-f` |
| `projects` | yes | | Every project that uses this stack ([CF6](./cross-references.md#rules)) |
| `name` | no | the `name` in the files, else the first file's folder name | The Compose name the stack runs under |
| `networks` | no | none | Network key in the files → its real name, for networks the files cannot name |
| `services` | no | none | Service name → `{project, binary}`, when the files do not say |

**YAML fields** of `projects[].compose`, the project's own stack. The block is optional, and added only to fill a gap.

| Field | Default | Meaning |
|---|---|---|
| `files` | the files found in the project root | The stack's compose files, inside the project, relative to it, in the order Docker is given them. A file outside the project, with a leading `..`, is refused; under which rule is the owner decision in [validated-model](./validated-model.md#open-questions) |
| `name` | the `name` in the files, else the first file's folder name | As for a shared stack |
| `networks` | none | As for a shared stack |
| `services` | none | Service name → `{binary}`. The project is implied |

```rust
// raw.rs
#[derive(Debug, Clone, PartialEq, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RawSharedStack {
    pub files: Vec<String>,
    pub projects: Vec<String>,
    pub name: Option<String>,
    #[serde(default)] pub networks: BTreeMap<String, String>,
    #[serde(default)] pub services: BTreeMap<String, RawServiceMapping>,
}
#[derive(Debug, Clone, PartialEq, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RawServiceMapping { pub project: String, pub binary: Option<String> }

#[derive(Debug, Clone, PartialEq, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RawProjectStack {
    pub files: Option<Vec<String>>,
    pub name: Option<String>,
    #[serde(default)] pub networks: BTreeMap<String, String>,
    #[serde(default)] pub services: BTreeMap<String, RawProjectServiceMapping>,
}
#[derive(Debug, Clone, PartialEq, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RawProjectServiceMapping { pub binary: String }

// model.rs
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct SharedStack {
    pub files: Vec<RelOrAbsPath>,                     // in order
    pub projects: Vec<ProjectId>,
    pub name: Option<ComposeName>,                    // None: from the files, else the folder
    pub networks: BTreeMap<String, String>,           // key in the files -> real name, used as written
    pub services: BTreeMap<String, ServiceMapping>,   // service name -> mapping
}
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ServiceMapping { pub project: ProjectId, pub binary: Option<String> }

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ProjectStack {
    pub files: Option<Vec<RelPath>>,                  // inside the project, no leading `..`; None: found in the project root
    pub name: Option<ComposeName>,
    pub networks: BTreeMap<String, String>,
    pub services: BTreeMap<String, String>,           // service name -> binary name
}
```

`ComposeName`, `ProjectId` and `RelPath` are from [names-and-paths](../graph-model/names-and-paths.md); `RelOrAbsPath` is from [project-list](./project-list.md).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CF11 | A compose file appears in one stack only. No two stacks have the same Compose name | Build |
| CF12 | A Compose name uses lowercase letters, digits, `-` and `_`, and starts with a letter or digit. It holds for `compose[].name`, `projects[].compose.name` and a link's `stack` | Build |

When the configuration is read, CF11 compares the files and names the configuration writes. A shared stack's file is taken from the workspace root and a project stack's from the project's path, and both are normalised before they are compared.

## Behaviour

**Acme Shop.** One shared stack: `files: [docker-compose.yml]`, `projects: [billing-api, ledger-api]`, no `name`, `networks` or `services`. Its Compose name, `acme-infra`, is read from the file. `kafka` and `postgres` take no entry: they have no build context, so they are external services.

`ledger-api` has a project stack with `files: None`, `name: Some("ledger")`, and `networks: {backbone: acme-backbone}`. The team starts its file with `docker compose -p ledger`, and the file only says `${BACKBONE_NET}`. `billing-api` has no `compose` block: its file is found by default and everything in it is readable.

**The sample.** A shared stack of `docker-compose.yml` and `docker-compose.dev.yml`, in that order, with `projects: [billing-api, web-app]`, `name: billing-stack`, `networks: {backend: acme-backend}`, and two services from one Dockerfile: `billing` runs `{project: billing-api, binary: api}`, `billing-worker` runs `{project: billing-api, binary: worker}`. `billing-api`'s own stack lists two files, `name: billing-dev`, and `services: {api: {binary: api}}`.

**The order of files matters.** As in Docker, a later file overrides an earlier one: it can add services and networks, and change a service's build target. `files` keeps the order written.

**`name` only when it is given outside the files**, with `docker compose -p` or `COMPOSE_PROJECT_NAME`. The same service name in two stacks is two services.

**A network entry always wins** over a name in the files, and its value is used exactly as written, with no Compose name in front of it.

**Broken stacks.**

- Two shared stacks that both list `docker-compose.yml` give CF11 at the second one's `files[0]`.
- A shared stack and a project stack both named `ledger` give CF11.
- `name: Billing_Dev` gives CF12: upper case. So does `name: -billing`. A link with `stack: Billing` gives CF12 at its `stack`.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A compose file in two stacks | `ConfigProblem { rule: Cf11, field: <the second file>, .. }` | `1` |
| Two stacks with one Compose name | `ConfigProblem { rule: Cf11, field: <the second name>, .. }` | `1` |
| A Compose name of the wrong form | `ConfigProblem { rule: Cf12, field: "compose[i].name", "projects[i].compose.name" or "projects[i].links[j].stack", .. }` | `1` |

## Success criteria

The rule tests run through `validate` ([validated-model](./validated-model.md)).

| Test | Level | Asserts |
|---|---|---|
| `rule_cf11_file_in_two_stacks_is_a_problem` | Unit | Two shared stacks listing `docker-compose.yml` give exactly one problem, `Cf11` at `compose[1].files[0]` |
| `rule_cf11_same_compose_name_is_a_problem` | Unit | A shared stack and a project stack both named `ledger` give exactly one problem, `Cf11` |
| `rule_cf12_upper_case_compose_name_is_a_problem` | Unit | `name: Billing_Dev` gives exactly one problem, `Cf12` at `compose[0].name` |
| `rule_cf12_compose_name_starts_with_a_letter_or_digit` | Unit | `name: -billing` gives exactly one problem, `Cf12` |
| `rule_cf12_applies_to_a_links_stack` | Unit | A link with `stack: Billing` gives exactly one problem, `Cf12` at `projects[0].links[0].stack` |
| `acme_shared_stack_is_read` | Unit | The Acme configuration gives one shared stack, files `[docker-compose.yml]`, projects `[billing-api, ledger-api]`, `name: None` |
| `ledger_project_stack_fills_the_gaps` | Unit | Ledger's stack has `files: None`, `name: Some("ledger")`, and network `backbone` → `acme-backbone` |
| `files_keep_their_order` | Unit | The sample's shared stack has `docker-compose.yml` then `docker-compose.dev.yml` |
| `one_dockerfile_two_services` | Unit | The sample's shared stack maps `billing` to `billing-api`/`api` and `billing-worker` to `billing-api`/`worker` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Finding a project's default compose files and their override file | `workspace-indexing` | [compose-files](../workspace-indexing/compose-files.md) |
| Resolving the Compose name, network real names and service roles; `StackNamedAfterFolder`, `NetworkNameUnknown` | `workspace-indexing` | [stacks](../workspace-indexing/stacks.md), [networks](../workspace-indexing/networks.md), [service-matching](../workspace-indexing/service-matching.md) |
| `CF14`, `CF15`, `CF16`: service and network keys exist in the files; a mapped project is in the stack's `projects` | `workspace-indexing` | They need the compose files |
| A file found by default, or a Compose name read from a file or a folder, that clashes with another stack | `workspace-indexing` | Known only once the files are read; reported as CF11 by [WS4](../workspace-indexing/stacks.md#rules) |
| Services that run outside any compose file (`C12`) | Later | Not designed |

## Open questions

| Question | Blocks |
|---|---|
| CF11 between a relative and an absolute path to one file: `validate` has no workspace root to compare them with | stacks |
| Is `binary` required in a project stack's `services` entry? The source says the entry "holds only `binary`" | stacks |
| May a shared stack's `files` or `projects` be an empty list? | stacks |
