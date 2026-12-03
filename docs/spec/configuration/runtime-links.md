# Feature: Runtime links

Status: draft
Module: [`configuration`](./README.md)
Capabilities: `C7`
Depends on: [project-list](./project-list.md)

## Objective

A link is a runtime connection the code does not reveal to the tool: an HTTP or gRPC call, a database connection, or publishing or subscribing to a topic or a queue. In Release 1 every link is written by hand, because a wrong edge costs more than a missing one (ADR 0004). This feature defines a project's `links`, and holds a topic's or a queue's name and role inside the kind of link, so a link with a name and no topic cannot be built. When it is done, `Link`, `LinkTarget`, `Via` and `Role` exist, and `validate` refuses a link with the wrong combination of fields and a link written twice.

## Interface

**YAML fields** of each entry of `projects[].links`.

| Field | Required | Meaning |
|---|---|---|
| `service` or `project` | exactly one | The target. A service is named as in its compose file. A project is a project id |
| `stack` | only with `service` | The Compose name of the target's stack. Needed when the service name exists in more than one stack ([CF18](./README.md#rule-ids)) |
| `via` | yes | `http`, `grpc`, `topic`, `queue` or `database` |
| `name` | for `topic` and `queue` | The topic or queue name |
| `role` | for `topic` and `queue` | `publish` or `subscribe` |
| `binary` | no | Which of this project's own binaries makes the link ([CF7](./cross-references.md#rules)) |
| `note` | no | Free text |

```rust
// raw.rs
#[derive(Debug, Clone, PartialEq, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RawLink {
    pub service: Option<String>,
    pub project: Option<String>,
    pub stack: Option<String>,
    pub via: String,
    pub name: Option<String>,
    pub role: Option<String>,
    pub binary: Option<String>,
    pub note: Option<String>,
}

// model.rs
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Link {
    pub target: LinkTarget,
    pub via: Via,
    pub binary: Option<String>,
    pub note: Option<String>,
}
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum LinkTarget {
    Service { name: String, stack: Option<ComposeName> },
    Project(ProjectId),
}
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum Via {
    Http,
    Grpc,
    Database,
    Topic { name: String, role: Role },
    Queue { name: String, role: Role },
}
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum Role { Publish, Subscribe }
```

`ComposeName` and `ProjectId` are from [names-and-paths](../graph-model/names-and-paths.md). A link's `stack` is a Compose name, so its form is checked by [CF12](./stacks.md#rules).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CF9 | A link has exactly one of `service` or `project`. `stack` appears only with `service`. `name` and `role` appear only, and always, with `topic` and `queue`. `topic`, `queue` and `database` have a `service` target | Build |
| CF10 | No project has two identical links | Build |

## Behaviour

**Acme Shop.** Five links:

| Project | Link | Becomes |
|---|---|---|
| `billing-api` | `{service: postgres, via: database, binary: api}` | `Service { name: "postgres", stack: None }`, `Via::Database`, binary `api` |
| `billing-api` | `{service: postgres, via: database, binary: worker}` | the same, binary `worker` |
| `billing-api` | `{service: kafka, via: topic, name: invoice.created, role: publish, binary: worker}` | `Via::Topic { name: "invoice.created", role: Publish }` |
| `ledger-api` | `{service: kafka, via: topic, name: invoice.created, role: subscribe, binary: consumer}` | `Via::Topic { name: "invoice.created", role: Subscribe }` |
| `web-app` | `{service: api, stack: billing-api, via: http, binary: admin}` | `Service { name: "api", stack: Some("billing-api") }`, `Via::Http` |

The two `postgres` links differ in `binary`, so they are not identical. The web-app link needs `stack: billing-api`, because a service named `api` exists in two stacks; that is [CF18](./README.md#rule-ids), checked by `workspace-indexing`.

**Both ends of a topic.** One project's `publish` and another's `subscribe` on the same `name` connect them in the graph, as billing's worker and ledger's consumer do on `invoice.created`.

**A project target.** The sample's `web-app` links `{project: billing-api, via: http, binary: admin}`. It is allowed for `http` and `grpc`, but a `service` target is preferred, since a project target cannot say which of the target's binaries receives the call.

**Broken links** (CF9):

- `{service: kafka, project: billing-api, via: http}`: both targets.
- `{via: http}`: no target.
- `{project: billing-api, stack: billing-api, via: http}`: `stack` with a project.
- `{service: kafka, via: topic, role: publish}`: a topic with no `name`.
- `{service: api, via: http, role: publish}`: a `role` on an HTTP link.
- `{project: shared-api, via: database}`: a database link to a project.

**A link written twice.** Two entries `{service: postgres, via: database, binary: api}` in `billing-api` give CF10 at the second one.

## Errors

Messages are exact templates ([config-errors](./config-errors.md#messages)). `<via>` is the link's `via`.

| Condition | Error or code | Field and message | Exit code |
|---|---|---|---|
| Both `service` and `project` | `ConfigProblem { rule: Cf9, .. }` | `projects[<i>].links[<j>]`: `give "service" or "project", not both` | `1` |
| Neither `service` nor `project` | `ConfigProblem { rule: Cf9, .. }` | `projects[<i>].links[<j>]`: `give "service" or "project"` | `1` |
| `stack` with a `project` target | `ConfigProblem { rule: Cf9, .. }` | `projects[<i>].links[<j>].stack`: `"stack" needs "service"` | `1` |
| `via: topic` or `queue` without `name` | `ConfigProblem { rule: Cf9, .. }` | `projects[<i>].links[<j>].name`: `"name" is required for via "<via>"` | `1` |
| `via: topic` or `queue` without `role` | `ConfigProblem { rule: Cf9, .. }` | `projects[<i>].links[<j>].role`: `"role" is required for via "<via>"` | `1` |
| `name` or `role` on another `via` | `ConfigProblem { rule: Cf9, .. }` | `projects[<i>].links[<j>].name` or `.role`: `"<field>" is only for via "topic" or "queue"`, `<field>` being `name` or `role` | `1` |
| `topic`, `queue` or `database` with a `project` target | `ConfigProblem { rule: Cf9, .. }` | `projects[<i>].links[<j>].project`: `via "<via>" needs "service", not "project"` | `1` |
| Two identical links in one project | `ConfigProblem { rule: Cf10, .. }`, at the second | `projects[<i>].links[<j>]`: `same link as links[<k>]`, `<k>` being the first | `1` |

## Success criteria

The rule tests run through `validate` ([validated-model](./validated-model.md)).

| Test | Level | Asserts |
|---|---|---|
| `rule_cf9_both_targets_is_a_problem` | Unit | `service` and `project` on one link give exactly one problem, `Cf9` |
| `rule_cf9_no_target_is_a_problem` | Unit | A link with neither gives exactly one problem, `Cf9` |
| `rule_cf9_stack_needs_a_service` | Unit | `stack` with a `project` target gives exactly one problem, `Cf9` |
| `rule_cf9_topic_needs_name_and_role` | Unit | `via: topic` with a `role` and no `name` gives exactly one problem, `Cf9` |
| `rule_cf9_role_only_with_topic_or_queue` | Unit | `via: http` with `role: publish` gives exactly one problem, `Cf9` |
| `rule_cf9_database_needs_a_service` | Unit | `{project: shared-api, via: database}` gives exactly one problem, `Cf9` |
| `rule_cf10_identical_links_are_a_problem` | Unit | Two `{service: postgres, via: database, binary: api}` in one project give exactly one problem, `Cf10` at `projects[0].links[1]` |
| `acme_has_five_links` | Unit | The Acme configuration gives the five links of the table above, with their targets, kinds and binaries |
| `topic_link_holds_its_name_and_role` | Unit | Billing's kafka link is `Via::Topic { name: "invoice.created", role: Role::Publish }` |
| `rule_cf9_message_text` | Unit | Each broken link of Broken links prints its line: `projects[0].links[0]: give "service" or "project", not both (CF9)`; `projects[0].links[0]: give "service" or "project" (CF9)`; `projects[0].links[0].stack: "stack" needs "service" (CF9)`; `projects[0].links[0].name: "name" is required for via "topic" (CF9)`; `projects[0].links[0].role: "role" is only for via "topic" or "queue" (CF9)`; `projects[0].links[0].project: via "database" needs "service", not "project" (CF9)` |
| `rule_cf10_message_text` | Unit | Two `{service: postgres, via: database, binary: api}` print `projects[0].links[1]: same link as links[0] (CF10)` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| That a link's `service` exists, in the named stack (`CF18`), and `StackNamedAfterFolder` | `workspace-indexing` | [links](../workspace-indexing/links.md); needs the compose files |
| Whether two linked services share a network | `workspace-indexing` | [link-network-check](../workspace-indexing/link-network-check.md) |
| Inferring links from code | Later | ADR 0004. HTTP calls and messages are matched in `code-indexing`, and never create a link |

## Open questions

| Question | Blocks |
|---|---|
| When are two links identical for CF10: every field equal, `note` included, or the same target, kind, name, role and binary whatever the note? | runtime-links |
