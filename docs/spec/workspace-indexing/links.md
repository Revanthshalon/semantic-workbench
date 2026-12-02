# Feature: Links

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `W8`
Depends on: [stacks](./stacks.md), [service-matching](./service-matching.md)

## Objective

Which binary calls which service, and who publishes to which topic, cannot be read reliably from files, so a person declares it as a link in the configuration (ADR 0004). This feature turns each declared link into an edge, and creates the topic and queue nodes the links name, below the broker that holds them. Topics and queues are never created from anything else. When it is done, Acme Shop has three `ConnectsTo` edges, one `Topic` `kafka/invoice.created`, one `Publishes` edge from billing's `worker` and one `Subscribes` edge from ledger's `consumer`.

## Interface

```rust
// src/use_cases/index/links.rs

/// What a link starts at: a binary when the link names one, else the project.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum LinkSource { Project(ProjectId), Binary { project: ProjectId, binary: Name } }

/// What a link leads to.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum LinkTarget {
    Project(ProjectId),
    Service { stack: ComposeName, service: Name },        // a Service or an ExternalService
    Channel { stack: ComposeName, service: Name, kind: ChannelKind, name: String },
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ChannelKind { Topic, Queue }

/// One link, resolved, with the edge kind it becomes.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ResolvedLink {
    pub source: LinkSource,
    pub target: LinkTarget,
    /// `ConnectsTo { protocol }`, `Publishes` or `Subscribes`.
    pub kind: EdgeKind,
    pub note: Option<String>,
}

pub fn resolve_links(config: &Config, services: &[ResolvedService])
    -> Result<Vec<ResolvedLink>, Vec<ConfigProblem>>;
```

The configuration's links, with `service` or `project`, `stack`, `via`, `name`, `role`, `binary` and `note`, are defined in [runtime-links](../configuration/runtime-links.md), which checks their shape (CF9, CF10).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WK1 | A link with `via: http` gives `ConnectsTo { protocol: Http }`, `grpc` gives `ConnectsTo { protocol: Grpc }`, and `database` gives `ConnectsTo { protocol: Database }`. Every link edge has the provenance `Declared { note }`, with the link's note | Indexer |
| WK2 | A link starts at the binary it names, else at its project | Indexer |
| WK3 | A link with `service` leads to the `Service` or `ExternalService` of that name, in the named `stack` when one is given. A link with `project` leads to that `Project` | Indexer |
| WK4 | A link with `via: topic` or `queue` leads to a `Topic` or `Queue` node below the service it names: `Declared`, in that service's `Stack` scope, with the link's `name` as its name and `<service>/<name>` as its qualified name. One node is created for each service, kind and name, however many links name it. `role: publish` gives a `Publishes` edge and `role: subscribe` a `Subscribes` edge | Indexer |
| WK5 | A topic or queue node is created only from a link. Nothing read from a file or from code creates one | Indexer |
| CF18 | A link's `service` exists, in the named `stack` when one is given. A service name that exists in more than one stack needs `stack`. A link that breaks this gives a `ConfigProblem` with `ConfigRule::Cf18` | Indexer |

CF18 is the configuration guide's rule 18, checked here because it needs the compose files. The tests of WK1 to WK4 run through `build_workspace_layer` ([workspace-layer](./workspace-layer.md)).

## Behaviour

**Acme Shop.**

| Project | Link | Edge |
|---|---|---|
| `billing-api` | `{service: postgres, via: database, binary: api}` | `ConnectsTo { Database }` from Binary `api` to ExternalService `postgres` |
| `billing-api` | `{service: postgres, via: database, binary: worker}` | `ConnectsTo { Database }` from Binary `worker` to `postgres` |
| `billing-api` | `{service: kafka, via: topic, name: invoice.created, role: publish, binary: worker}` | `Publishes` from Binary `worker` to Topic `kafka/invoice.created` |
| `ledger-api` | `{service: kafka, via: topic, name: invoice.created, role: subscribe, binary: consumer}` | `Subscribes` from Binary `consumer` to Topic `kafka/invoice.created` |
| `web-app` | `{service: api, stack: billing-api, via: http, binary: admin}` | `ConnectsTo { Http }` from Binary `admin` to Service `api` of `billing-api` |

All five are `Declared` with no note. The two topic links name one topic, so one `Topic` node is created: name `invoice.created`, qualified name `kafka/invoice.created`, scope `Stack(acme-infra)`, below `kafka`, id `e6ed7e6fe039cc1e` (WK4). `postgres` and `kafka` exist in one stack only, so those links need no `stack`. `api` exists in `billing-api` and `ledger`, so web-app's link must give `stack` (CF18).

**Ledger declares an HTTP link.** Adding `{service: api, stack: billing-api, via: http, binary: api}` to ledger gives a fourth `ConnectsTo` edge.

**A link with no binary.** `{project: billing-api, via: http}` on `web-app` gives `ConnectsTo { Http }` from Project `web-app` to Project `billing-api` (WK2, WK3).

**Removing a link.** Without ledger's subscribe link, there is no `Subscribes` edge, and the `Topic` remains because billing's publish link still names it.

**An unknown or ambiguous service.** `{service: api, via: http}` with no `stack` breaks CF18, because `api` is in two stacks. `{service: redis, via: database}` breaks CF18, because no stack has `redis`.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A link's service does not exist, or exists in several stacks and the link gives no `stack` | `ConfigProblem { rule: ConfigRule::Cf18, .. }`, text below | `n/a` |

A problem prints as `<field>: <message> (CF18)`. The field is `projects[<i>].links[<j>].service`, `<i>` and `<j>` being the indexes of the project and of the link in the configuration.

| Case | Message |
|---|---|
| `service` names no service in any stack, and the link gives no `stack` | `no service named "<service>" in any stack` |
| The link gives `stack`, and that stack has no such service | `no service named "<service>" in stack "<stack>"` |
| The service exists in several stacks and the link gives no `stack` | `service "<service>" exists in several stacks (<stacks>): add "stack"`, with `<stacks>` the names in double quotes, in stack order, joined by `, ` |

For example, on `web-app`, `projects[3].links[0].service: service "api" exists in several stacks ("billing-api", "ledger"): add "stack" (CF18)`.
## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_wk1_acme_link_edges` | Unit | Through `build_workspace_layer`: three `ConnectsTo` (two `Database`, one `Http`), one `Publishes`, one `Subscribes`, all `Declared` |
| `rule_wk1_note_is_kept` | Unit | A link with `note: "outbox"` gives `Declared { note: Some("outbox") }` |
| `rule_wk2_link_without_binary_starts_at_the_project` | Unit | The source is the `Project` node |
| `rule_wk3_project_target` | Unit | `{project: billing-api, via: http}` leads to Project `billing-api` |
| `rule_wk4_topic_is_created_once_for_publisher_and_subscriber` | Unit | One `Topic`, one `Publishes`, one `Subscribes`; the topic's id is `e6ed7e6fe039cc1e` |
| `rule_wk4_queue_link_gives_a_queue` | Unit | `via: queue` gives a `Queue` node below its service |
| `rule_cf18_unknown_service` | Unit | `{service: redis, via: database}` on `web-app` gives one problem, `ConfigRule::Cf18`, printing exactly `projects[3].links[0].service: no service named "redis" in any stack (CF18)`; with `stack: ledger` it prints `projects[3].links[0].service: no service named "redis" in stack "ledger" (CF18)` |
| `rule_cf18_ambiguous_service_needs_stack` | Unit | `{service: api, via: http}` on `web-app` gives one problem, `ConfigRule::Cf18`, printing exactly `projects[3].links[0].service: service "api" exists in several stacks ("billing-api", "ledger"): add "stack" (CF18)` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Matching producers and consumers in code to declared topics and queues | [message-matching](../code-indexing/message-matching.md) | It needs parsed code |
| Matching HTTP calls in code to routes | [http-call-matching](../code-indexing/http-call-matching.md) | It needs parsed code |
| Suggesting links with an LLM (`W12`) | Later | Links stay declared |
| Links to services that no compose file describes (`C12`) | Later | Not designed |

## Open questions

| Question | Blocks |
|---|---|
| A topic or queue link whose service is a built `Service`, not an `ExternalService`: a `Topic` must sit below an `ExternalService` (T2). Is it a problem, and under which rule? | WK4 |
