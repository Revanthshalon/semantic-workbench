# Feature: Warnings and checkouts

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G10`
Depends on: [errors-and-rule-ids](./errors-and-rule-ids.md), [names-and-paths](./names-and-paths.md), [node-identity](./node-identity.md)

## Objective

Two records describe an index run rather than the code. A warning is something the indexer noticed that does not stop the run. A project checkout says which version of a project the graph was built from. `status` shows both. When it is done, `Warning` refuses an empty message, `ProjectCheckout` cannot hold a branch without a commit, and `Graph::validate` checks that each points at nodes in the graph.

## Interface

### Project checkout

Which version of a project the graph was built from. Each project is its own repository, so each has its own. `status` shows it, and the `operational-support` mode compares it with the release branch a context names for the project.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `project` | `ProjectId` | yes | The project |
| `head` | `Head` | no | What was checked out. Empty when the project is not a git repository |
| `head.commit` | `CommitId` | yes, within `head` | The commit that was checked out |
| `head.branch` | text | no | The branch that was checked out. Empty when the project was on no branch |

### Warning

Something the indexer noticed that does not stop the run. The warnings of the last index are stored, and `status` shows them. A file that fails to parse is not a warning; its file record holds that.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `code` | `WarningCode` | yes | Which warning it is |
| `subject` | `NodeId` | no | The node the warning is about |
| `message` | text | yes | The warning in words, for a person |

| Code | Raised when | Subject |
|---|---|---|
| `NetworkNameUnknown` | A network's real name cannot be read and the configuration does not give it | The network |
| `LinkWithoutSharedNetwork` | A link joins two services that share no network | The project or binary that makes the link |
| `DependencyPathNotAProject` | A dependency manager's file names a local path that is not a listed project | The project whose file names it |
| `FrameworkMismatch` | The configuration or a compose command names one framework for a binary, and its entry file builds another, or names vanilla while it builds an app | The binary |
| `FrameworkAppNotFound` | A FastAPI binary's `app` names no node, or a node that is not an app or a function that returns one | The binary |
| `EntryCommandMismatch` | A service's command line, from compose or its Dockerfile, runs a module other than the binary's configured entry | The binary |
| `DockerfileUnreadable` | A service's Dockerfile is missing, or its bytes are not valid UTF-8 | The service |
| `FlowRoundLimit` | Carrying types and text through calls stopped at its round limit before it settled | none |
| `HttpCallWithoutLink` | An HTTP call matches a route served by a binary of another project, and the caller declares no `http` link to a service that runs that binary | The node the call is in |
| `MessageWithoutLink` | A producer or consumer names a topic or queue that is not declared, or one the caller's project declares no link for | The node that sends or receives |
| `CommandNotFound` | A compose service's command words name no `Command` of the binary it runs | The service |
| `StackNamedAfterFolder` | A stack's Compose name comes from its first file's folder, because neither its compose files nor the configuration give a `name`, and a link names that stack with `stack` | The stack |
| `ProgramUnknown` | The program of a service's command line cannot be found: its `build.target` names no stage, a program word holds a `$`, or a quote is not closed | The service |
| `ComposeValueIgnored` | A `container_name` or an alias holds a `${` value, and is ignored | The service |
| `SharedStackUnused` | A shared stack, from the top-level `compose` list, is used by no project: it lists no `projects`, no project is mapped in its `services`, and no service builds from a project folder | The stack |

### Messages

A warning's `message` is built from one template, written with `<name>` for a placeholder. A test asserts the whole string. A warning prints as `warning: <message>`, plus ` (<subject location>)` when it has a subject ([manage-output](../command-line/manage-output.md)). The texts of the warnings of `workspace-indexing` that are not listed here are owned there.

| Code | Message |
|---|---|
| `FrameworkAppNotFound` | No node of that name: `no node named "<app>" for binary "<binary>" of "<project>"`. A node that is not an app: `"<app>" is not an app or a function that returns one (binary "<binary>" of "<project>")`. FastAPI with no `app`: `binary "<binary>" of "<project>" has framework "fastapi" and no app: set "app"` |
| `FlowRoundLimit` | `flow analysis stopped after <rounds> rounds with <n> nodes still changing: raise "analysis.flow_rounds"` |
| `HttpCallWithoutLink` | `"<caller>" calls <METHOD> "<full path>", served by binary "<binary>" of "<project>", and "<caller project>" declares no http link to a service that runs it: add <links> to the links of "<caller project>"`. `<links>` is `{service: <service>, stack: <stack>, via: http, binary: <binary>}` for each service that runs the binary, joined by `, ` |
| `MessageWithoutLink` | A send: `"<caller>" sends to "<name>", which "<project>" declares no link for: add <link> to the links of "<project>"`. A receive: `"<caller>" receives from "<name>", which "<project>" declares no link for: add <link> to the links of "<project>"`. `<link>` is `{service: <broker>, via: <via>, name: <name>, role: <role>, binary: <binary>}` with `role` `publish` for a send and `subscribe` for a receive, when the name matches a declared topic or queue; otherwise `a link with via "<via>", name "<name>" and role "<role>"` |
| `DockerfileUnreadable` | `cannot read Dockerfile "<path>" of service "<service>": <reason>`, `<reason>` being `missing` or `not UTF-8` |
| `CommandNotFound` | `service "<service>" runs command words "<words>", which name no command of binary "<binary>"`, the words joined by spaces |
| `ProgramUnknown` | `no program found for service "<service>": <reason>`, `<reason>` being one of `unknown build target "<target>"`, `"$" in "<word>"`, `unclosed quote` |
| `ComposeValueIgnored` | `ignored "<value>" in <field> of service "<service>": variables are not expanded` |

### Rust

```rust
// record/warning.rs
#[derive(serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum WarningCode {
    NetworkNameUnknown, LinkWithoutSharedNetwork, DependencyPathNotAProject, FrameworkMismatch,
    FrameworkAppNotFound, EntryCommandMismatch, DockerfileUnreadable, FlowRoundLimit,
    HttpCallWithoutLink, MessageWithoutLink, CommandNotFound, StackNamedAfterFolder, SharedStackUnused,
    ProgramUnknown, ComposeValueIgnored,
}
#[derive(serde::Serialize)]
pub struct Warning { code: WarningCode, subject: Option<NodeId>, message: String }
impl Warning {
    pub fn new(code: WarningCode, subject: Option<NodeId>, message: String) -> Result<Self, DomainError>;   // A1
    // getters
}

// record/checkout.rs
#[derive(serde::Serialize)]
pub struct Head { pub commit: CommitId, pub branch: Option<String> }
#[derive(serde::Serialize)]
pub struct ProjectCheckout { pub project: ProjectId, pub head: Option<Head> }   // P3 by type
```

The fieldless enum here, `WarningCode`, also derives `Copy` and `Hash`, and has `as_str` with its snake-case storage names.

## Rules

### Project checkout rules

| Id | Rule | Enforced |
|---|---|---|
| P1 | There is at most one checkout per project | Graph |
| P2 | `project` is a `Project` node in the graph | Graph |
| P3 | A `branch` is given only together with a `commit` | Type |
| P4 | Every index writes the checkout of each project it indexes, read from the project's own `.git` folder. Nothing is fetched | Indexer |

### Warning rules

| Id | Rule | Enforced |
|---|---|---|
| A1 | `message` is not empty | Build |
| A2 | A `subject`, when given, is a node in the graph | Graph |
| A3 | Every index replaces all stored warnings with the ones it raised | Indexer |

## Behaviour

`Warning::new` refuses an empty message with A1, and accepts any non-empty one.

P3 is kept by the type: `commit` and `branch` sit together in `Head { commit: CommitId, branch: Option<String> }`, and a checkout holds `head: Option<Head>`.

P1, P2 and A2 are checked by `Graph::validate` ([graph-validation](./graph-validation.md)). P4 and A3 are kept by the indexer, which tests them.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| `Warning::new` given an empty message | `DomainError::Rule { rule: RuleId::A1, message }`, printed as `rule A1: <message>` | `n/a` |
| A finished graph that breaks P1, P2 or A2 | Not an error: `Graph::validate` returns a `RuleViolation` naming the rule | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_a1_refuses_empty_message` | Unit | `Warning::new(.., String::new())` is refused with A1 |
| `rule_a1_accepts_message` | Unit | `Warning::new` with a non-empty message is accepted |
| `rule_p1_refuses_second_checkout` | Unit | `validate` returns exactly one violation, P1 |
| `rule_p2_checkout_needs_project_node` | Unit | `validate` returns exactly one violation, P2 |
| `rule_a2_warning_subject_not_in_graph` | Unit | `validate` returns exactly one violation, A2 |
| `warning_message_templates` | Unit | `FlowRoundLimit` with 3 rounds and 5 nodes is `flow analysis stopped after 3 rounds with 5 nodes still changing: raise "analysis.flow_rounds"`; `ProgramUnknown` for service `api` with word `$CMD` is `no program found for service "api": "$" in "$CMD"`; `ComposeValueIgnored` for `container_name` `${X}` of service `api` is `ignored "${X}" in container_name of service "api": variables are not expanded`; `DockerfileUnreadable` for `../billing-api/Dockerfile` of service `api`, missing, is `cannot read Dockerfile "../billing-api/Dockerfile" of service "api": missing` |
| `acme_http_call_without_link_message` | Unit | The Acme warning's message is `"ledger.clients.fetch_invoice" calls GET "/v1/invoices/{invoice_id}", served by binary "api" of "billing-api", and "ledger-api" declares no http link to a service that runs it: add {service: api, stack: billing-api, via: http, binary: api} to the links of "ledger-api"` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Comparing a checkout with a release branch | R3 | The `operational-support` mode does it |

## Open questions

None.
