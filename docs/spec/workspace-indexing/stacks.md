# Feature: Stacks

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `W4`, `W9` (`StackNamedAfterFolder`, `SharedStackUnused`)
Depends on: [compose-files](./compose-files.md)

## Objective

A stack is all the services that run together under one Compose name. This feature decides which stacks exist, each stack's Compose name, and whether that name was read or declared, and links each project to the stacks it uses, whether the shared stack lists the project, maps one of its services to it, or builds it. The Compose name matters: it is part of every service's id, and Docker puts it in front of every network with no stated name. A name taken from a folder holds only while the repository is cloned under that folder name, so a link that names such a stack gets a warning. When it is done, Acme Shop has the stacks `acme-infra`, `billing-api` and `ledger`, four `Uses` edges, and one `StackNamedAfterFolder` warning about `billing-api` (and none for `SharedStackUnused`: `acme-infra` lists its projects).

## Interface

```rust
// src/use_cases/index/stacks.rs

/// Who a stack belongs to.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum StackOwner { Shared, Project(ProjectId) }

/// Where a stack's Compose name came from.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum NameSource { Configuration, File, Folder }

/// One stack's files, as the use case found and read them, in stack order.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct StackInput {
    pub owner: StackOwner,
    /// Paths from the workspace root, in the order Docker is given them, each with its text.
    pub files: Vec<(RelPath, String)>,
    pub compose: ComposeStack,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ResolvedStack {
    pub name: ComposeName,
    pub name_source: NameSource,
    pub owner: StackOwner,
    /// The projects that use it: the owner, or a shared stack's `projects`.
    pub users: Vec<ProjectId>,
    /// The first file and its whole span, for a stack whose name was read. `None` for a
    /// stack whose name the configuration gives, such as `ledger`.
    pub first_file: Option<ComposeLocation>,
    pub compose: ComposeStack,
}

/// The files of each stack, in stack order. `present` gives the file names in each project's root folder.
pub fn stack_files(config: &Config, present: &BTreeMap<ProjectId, Vec<String>>) -> Vec<(StackOwner, Vec<RelPath>)>;

pub fn resolve_stacks(config: &Config, stacks: Vec<StackInput>)
    -> Result<(Vec<ResolvedStack>, Vec<LayerWarning>), Vec<ConfigProblem>>;
```

The configuration's stacks, `compose[]` and `projects[].compose`, are defined in [stacks of configuration](../configuration/stacks.md).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WS1 | There is one stack per entry of the top-level `compose` list, with its `files` from the workspace root, in list order. Then, in project order, one stack per project that has a compose file: its `compose.files` from the project folder, else the files `discover_compose_files` finds in its root folder ([WC1](./compose-files.md#rules)). A project with neither has no stack of its own | Indexer |
| WS2 | A stack's Compose name is the configuration's `name`, else the `name` in its files, else the name of its first file's folder | Indexer |
| WS3 | A stack whose name comes from the configuration is `Declared`. Otherwise it is `Parsed` from its first file, with that file's whole span ([WC11](./compose-files.md#rules)) and `ParsedFrom::Compose`. Either way it has the `Workspace` scope, and its name and qualified name are its Compose name | Indexer |
| WS4 | Two halves of [CF11](../configuration/stacks.md#rules) can be known only once the files are found and read, and are reported here as a `ConfigProblem` with `ConfigRule::Cf11`: a Compose name read from a file or a folder that equals another stack's Compose name, and a compose file found by default ([WC1](./compose-files.md#rules)) that is already a file of another stack | Indexer |
| WS5 | A project's own stack gives a `Uses` edge from the project to it, with `Compose`. Each project in a shared stack's `projects` gives a `Uses` edge from the project to that stack, with `Declared` | Indexer |
| WS7 | A project that is mapped in a shared stack's `services`, or whose folder is the build context of a service of that stack ([WV2](./service-matching.md#rules)), also uses the stack, whether or not it is in `projects` (which is optional). A mapping gives a `Uses` edge with `Declared`; a build context gives one with `Compose`. A project that gets an edge from more than one of these, or from `projects`, still gets one edge, with the strongest provenance in the order `Compose`, then `Declared` | Indexer |
| WS6 | A stack whose name comes from its first file's folder, and that some link names with `stack`, gives one `StackNamedAfterFolder` warning whose subject is the stack. Its message is `stack "<stack>" takes its name from the folder of "<first file>", and a link of project "<project>" names it: add a name to that file or to the configuration` | Indexer |
| WS8 | A shared stack that is used by no project gives one `SharedStackUnused` warning whose subject is the stack: it has no `projects` (not given, or empty), no project is mapped in its `services`, and no service of it has a project's folder as its build context (WS5, WS7). The index goes on. Its message is `stack "<stack>" is used by no project: add "projects" to its "compose" entry` | Indexer |
| WS9 | Each `IgnoredValue` of a stack's `ComposeStack` ([WC18](./compose-files.md#rules)) gives one `ComposeValueIgnored` warning whose subject is the service (`Subject::Service`). The warnings follow the order of `ignored_values`, stack by stack in stack order. Its message is `ignored "<value>" in <field> of service "<service>": variables are not expanded`, with `<field>` `container_name` or `aliases`. A `${` in a network `name` is not ignored ([WC8](./compose-files.md#rules)) and gives no such warning | Indexer |

The tests of WS3, WS5, WS7, WS8 and WS9 run through `build_workspace_layer` ([workspace-layer](./workspace-layer.md)).

## Behaviour

**Acme Shop.**

| Stack | Owner | Files | Name from | Origin | `Uses` |
|---|---|---|---|---|---|
| `acme-infra` | shared | `docker-compose.yml` | `File` (`name: acme-infra`) | `Parsed`, `docker-compose.yml`, 1:0 to 6:33 | `billing-api` and `ledger-api`, `Declared` |
| `billing-api` | `billing-api` | `../billing-api/docker-compose.yml`, found by WC1 | `Folder` | `Parsed`, `../billing-api/docker-compose.yml`, 1:0 to 5:49 | `billing-api`, `Compose` |
| `ledger` | `ledger-api` | `../ledger-api/docker-compose.yml`, found by WC1: ledger's `compose` block lists no `files` | `Configuration` (`name: ledger`) | `Declared` | `ledger-api`, `Compose` |

`shared-api` and `web-app` have no compose file, so no stack. The stack ids are those of the reference output: `ac009f7e5e2d35ec`, `1611c6866d41bd23` and `cecfd2526c0fd715`.

`web-app`'s link `{service: api, stack: billing-api, via: http, binary: admin}` names `billing-api`, whose name comes from its folder. So the index raises one warning (WS6):

`StackNamedAfterFolder`, subject Stack `billing-api`, message `stack "billing-api" takes its name from the folder of "../billing-api/docker-compose.yml", and a link of project "web-app" names it: add a name to that file or to the configuration`

A `name` in billing's compose file, or in a `compose` block on billing, removes it. A stack named after its folder that no link names gives no warning.

**Two stacks, one name.** A project whose compose file says `name: acme-infra` breaks CF11 with the shared stack: the index stops with one `ConfigProblem` for `CF11` (WS4).

**One file, two stacks.** A shared stack that lists `../billing-api/docker-compose.yml` among its `files` claims the file billing's own stack finds by default. That breaks CF11 too: one `ConfigProblem` for `CF11` (WS4).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A Compose name read from a file or folder equals another stack's | `ConfigProblem { rule: ConfigRule::Cf11, .. }`, text below | `n/a` |
| A compose file found by default is already a file of another stack | `ConfigProblem { rule: ConfigRule::Cf11, .. }`, text below | `n/a` |

A `ConfigProblem` prints as `<field>: <message> (<rule id>)` ([config-errors](../configuration/config-errors.md)). `<stack field>` is `compose[<i>]` for a shared stack and `projects[<i>].compose` for a project's own stack, `<i>` being the index in that configuration list ([README](./README.md#configuration-problems)). A problem is raised on the later stack in stack order.

| Problem | Field | Message |
|---|---|---|
| WS4, same Compose name | `<stack field>` | `stack name "<name>" is also the name of another stack: set a "name" on one of them` |
| WS4, file claimed twice | `<stack field>.files` | `compose file "<file>" is already a file of stack "<stack>": list it under one stack only` |

For example, a second stack named `acme-infra` on billing gives `projects[1].compose: stack name "acme-infra" is also the name of another stack: set a "name" on one of them (CF11)`.

| Warning | Subject | Message |
|---|---|---|
| `StackNamedAfterFolder` | the stack | `stack "<stack>" takes its name from the folder of "<first file>", and a link of project "<project>" names it: add a name to that file or to the configuration` |
| `SharedStackUnused` | the stack | `stack "<stack>" is used by no project: add "projects" to its "compose" entry` |
| `ComposeValueIgnored` | the service | `ignored "<value>" in <field> of service "<service>": variables are not expanded` |

`<project>` in the first message is the project of the first link, in project and link order, that names the stack.
## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `acme_gives_three_stacks` | Unit | `acme-infra`, `billing-api` and `ledger`, in that order |
| `rule_ws1_project_without_compose_file_has_no_stack` | Unit | `shared-api` and `web-app` own no stack |
| `rule_ws2_ledger_name_comes_from_the_configuration` | Unit | `ledger`, not `ledger-api`, with `NameSource::Configuration` |
| `rule_ws2_billing_name_comes_from_the_folder` | Unit | `billing-api`, with `NameSource::Folder` |
| `rule_ws3_stack_origins` | Unit | Through `build_workspace_layer`: `acme-infra` and `billing-api` parsed from their first file with its whole span, `ledger` declared; the three ids of the reference output |
| `rule_ws4_two_stacks_with_one_compose_name` | Unit | One problem, `ConfigRule::Cf11`, printing exactly `projects[1].compose: stack name "acme-infra" is also the name of another stack: set a "name" on one of them (CF11)` |
| `rule_ws4_default_file_claimed_by_a_shared_stack` | Unit | A shared stack listing `../billing-api/docker-compose.yml`, which billing's own stack finds by default, gives one problem, `ConfigRule::Cf11`, printing exactly `projects[1].compose.files: compose file "../billing-api/docker-compose.yml" is already a file of stack "acme-infra": list it under one stack only (CF11)` |
| `rule_ws5_uses_edges` | Unit | Through `build_workspace_layer`: four `Uses` edges, two `Compose` to own stacks and two `Declared` to `acme-infra` |
| `rule_ws7_mapped_project_outside_projects_uses_the_stack` | Unit | A shared stack with no `projects` and `services: {api: {project: billing-api}}` gives a `Declared` `Uses` edge from `billing-api` |
| `rule_ws7_build_context_project_uses_the_stack` | Unit | A shared stack with no `projects`, holding a service whose build context is `billing-api`'s folder, gives a `Compose` `Uses` edge from `billing-api` |
| `rule_ws7_listed_and_mapped_project_gets_one_edge` | Unit | A project both in `projects` and mapped gets one `Uses` edge to the stack |
| `rule_ws6_folder_named_stack_that_a_link_names_warns` | Unit | Billing's stack gives one `StackNamedAfterFolder` whose message is exactly `stack "billing-api" takes its name from the folder of "../billing-api/docker-compose.yml", and a link of project "web-app" names it: add a name to that file or to the configuration`. A folder-named stack that no link names gives none |
| `rule_ws8_external_only_stack_without_projects_warns` | Unit | A shared stack of `kafka` and `postgres` only, with no `projects`, no `services` mapping and no build context, gives one `SharedStackUnused` about the stack, with the message `stack "acme-infra" is used by no project: add "projects" to its "compose" entry`, and no `Uses` edge |
| `rule_ws8_listed_projects_give_no_warning` | Unit | The same stack with `projects: [billing-api]` gives no `SharedStackUnused`. Acme's `acme-infra` gives none |
| `rule_ws9_ignored_value_is_a_warning` | Unit | A service `api` of stack `billing-api` with `container_name: "${NAME}"` gives one `ComposeValueIgnored` about that service with the message `ignored "${NAME}" in container_name of service "api": variables are not expanded`; an alias `${A}` gives `ignored "${A}" in aliases of service "api": variables are not expanded` |
| `rule_ws9_network_name_variable_is_not_a_warning` | Unit | Ledger's `name: "${BACKBONE_NET}"` gives no `ComposeValueIgnored` |
| `acme_has_no_ignored_values` | Unit | The three Acme stacks give no `ComposeValueIgnored` |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| A folder name that is not a valid `ComposeName`, such as `Billing.API`: is it normalised as Docker does (lowercased, other characters dropped), or is it a problem? | WS2 |
| A project with a `compose` block but no `files`, and no compose file found: is that a problem, or no stack? | WS1 |
| When several links name a folder-named stack, should the message of WS6 name every project, or should each link give its own warning? It now names the first link's project | WS6 |
