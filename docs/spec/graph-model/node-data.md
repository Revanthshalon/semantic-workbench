# Feature: Node data

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G11`, `G12`
Depends on: [names-and-paths](./names-and-paths.md), [positions-and-templates](./positions-and-templates.md), [shared-enums](./shared-enums.md)

## Objective

This feature defines the data a node kind holds: a callable's flags and signature, a type declaration, a member, a route, a command, a service's host names and aliases, a project's language and a binary's framework. It also defines what each language can express and which framework role suits which kind, and how each kind's qualified name is formed. When it is done, every data type exists with its fields, `Framework::name` drops the app, and this feature defines N9, data that suits the language, N10, a role that suits the kind, N11, a service's host names and aliases, and N12, the names of a route and a command; [building-nodes](./building-nodes.md) checks N9 and N10, and `ServiceData::new` checks N11.

## Interface

Which kind holds which data type is in [node-kinds](./node-kinds.md#the-data-of-each-kind).

The fields:

| Field | Type | Meaning |
|---|---|---|
| `language` | `Language` | `Python` or `TypeScript` |
| `framework` | `Framework` | `NoFramework` (a plain binary, decided to have no framework), `Fastapi { app }` or `Angular` |
| `app` | `QualifiedName`, optional | Inside `Fastapi` only: the qualified name of the binary's app, such as `billing.api.app` |
| `framework_source` | `FrameworkSource` | Where `framework` came from: `Declared` (the configuration), `Compose` (a compose command), `Dockerfile` (a Dockerfile's `CMD` or `ENTRYPOINT`) or `Entry` (the entry file). A plain binary has `Entry`, the last source read, unless the configuration writes `framework: none`, which gives `Declared` |
| `doc` | text, optional | The doc string |
| `signature` | text, optional | The declaration as written, on one line |
| `visibility` | `Visibility`, optional | `Public`, `Private`, `Protected` or `Internal` |
| `is_async`, `is_static`, `is_abstract`, `is_exported` | flag | Each defaults to false |
| `decorators` | list of text | Each decorator's dotted name as written, without arguments, in source order. Defaults to empty |
| `type_parameters` | list of text | Each generic type parameter the declaration introduces, as written with its bound or default, in source order: `T`, `T: int`, `K = str`. Defaults to empty |
| `return_type`, `declared_type` | text, optional | The annotation as written |
| `default` | text, optional | A default value as written, cut at 80 characters |
| `source` | `ParamSource`, optional | `Parameter` only: `Path`, `Query`, `Header`, `Cookie`, `Body`, `Form` or `File` |
| `role` | `FrameworkRole`, optional | What a framework makes of the node, when the node's own file shows it: `App`, `Router { prefix, tags }`, `Middleware`, `ExceptionHandler`, `LifecycleHook`, `Fixture` (pytest) or `Model` |
| `method` | `HttpMethod` | `Get`, `Post`, `Put`, `Patch`, `Delete`, `Head`, `Options`, `Trace` or `WebSocket` |
| `path` | `Template` | A route's local path: text, a name whose text stage 2b works out, or unknown |
| `status_code` | number, optional | |
| `tags` | list of text | Defaults to empty |
| `program` | text | A command's program, such as `ledger-consumer` |
| `path` (command) | list of text | The subcommand words below the program, such as `["replay"]`. Empty for the program itself |
| `help` | text, optional | The help text given to the parser |
| `options` | list of text | Each option and positional argument, as written: `--from`, `source` |
| `hosts` | list of text | `Service` and `ExternalService` only: the service's `container_name` and nothing else, so none or one entry. It names the service on every network it joins, as the compose reader keeps it ([compose-files](../workspace-indexing/compose-files.md)). The compose key is not repeated here: it is the node's name. Sorted, without duplicates. Defaults to empty. It is not part of the node's id |
| `aliases` | map of text to list of text | `Service` and `ExternalService` only: from a `Network` node's qualified name (the real name, or the stack-local key for a network with no real name) to the aliases declared on that network. Each list is sorted and without duplicates, and an empty list is dropped. Defaults to empty. It is not part of the node's id |

```rust
// node/data.rs. Public fields: these keep no rule alone. Rules that tie them to a kind
// or a language are checked when the node is built.
#[derive(Debug, Clone, PartialEq, Eq, Default, serde::Serialize)]
pub struct Callable {
    pub doc: Option<String>, pub signature: Option<String>, pub visibility: Option<Visibility>,
    pub is_async: bool, pub is_static: bool, pub is_abstract: bool, pub is_exported: bool,
    pub decorators: Vec<String>, pub type_parameters: Vec<String>,
    pub return_type: Option<String>, pub role: Option<FrameworkRole>,
}
#[derive(Debug, Clone, PartialEq, Eq, Default, serde::Serialize)]
pub struct TypeDecl {
    pub doc: Option<String>, pub signature: Option<String>, pub visibility: Option<Visibility>,
    pub is_abstract: bool, pub is_exported: bool,
    pub decorators: Vec<String>, pub type_parameters: Vec<String>, pub role: Option<FrameworkRole>,
}
#[derive(Debug, Clone, PartialEq, Eq, Default, serde::Serialize)]
pub struct Member {
    pub visibility: Option<Visibility>, pub is_static: bool, pub is_exported: bool,
    pub declared_type: Option<String>, pub default: Option<String>, pub role: Option<FrameworkRole>,
}
#[derive(Debug, Clone, PartialEq, Eq, Default, serde::Serialize)]
pub struct Doc { pub doc: Option<String> }
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct RouteData { pub method: HttpMethod, pub path: Template, pub status_code: Option<u16>, pub tags: Vec<String> }
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct CommandData { pub program: String, pub path: Vec<String>, pub help: Option<String>, pub options: Vec<String> }
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct ServiceData {
    hosts: Vec<String>,                      // on every network: the container_name only. Sorted, deduplicated (N11)
    aliases: BTreeMap<String, Vec<String>>,  // by Network qualified name. Lists sorted, deduplicated, no empty list (N11)
}
impl ServiceData {
    /// N11. The only way to build a `ServiceData`: the fields are private and there is no `Default`.
    pub fn new(
        hosts: impl IntoIterator<Item = String>,
        aliases: impl IntoIterator<Item = (String, Vec<String>)>,
    ) -> Result<ServiceData, DomainError>;
    pub fn hosts(&self) -> &[String];
    pub fn aliases(&self) -> &BTreeMap<String, Vec<String>>;
}
#[derive(Debug, Clone, Copy, PartialEq, Eq, serde::Serialize)]
pub struct ProjectData { pub language: Language }
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct BinaryData { pub framework: Framework, pub framework_source: FrameworkSource }
#[derive(Debug, Clone, Copy, PartialEq, Eq, serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum Visibility { Public, Private, Protected, Internal }
#[derive(Debug, Clone, Copy, PartialEq, Eq, serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum ParamSource { Path, Query, Header, Cookie, Body, Form, File }

// node/framework.rs
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum Framework { #[serde(rename = "none")] NoFramework, Fastapi { app: Option<QualifiedName> }, Angular }   // app by type (N10)
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum FrameworkName { NoFramework, Fastapi, Angular }   // what the configuration names. as_str: "none", "fastapi", "angular"
impl Framework { pub fn name(&self) -> FrameworkName; }
#[derive(Debug, Clone, Copy, PartialEq, Eq, serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum FrameworkSource { Declared, Compose, Dockerfile, Entry }
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum FrameworkRole {
    App, Router { prefix: Option<Template>, tags: Vec<String> },
    Middleware, ExceptionHandler, LifecycleHook, Fixture, Model,
}
```

Storage names, written as [shared-enums](./shared-enums.md) sets out:

| Enum | Storage names, in variant order |
|---|---|
| `Visibility` | `public`, `private`, `protected`, `internal` |
| `ParamSource` | `path`, `query`, `header`, `cookie`, `body`, `form`, `file` |
| `FrameworkRole` | `app`, `router`, `middleware`, `exception_handler`, `lifecycle_hook`, `fixture`, `model` |
| `FrameworkSource` | `declared`, `compose`, `dockerfile`, `entry` |
| `FrameworkName` | `none` (for `NoFramework`, as the configuration's `framework: none`), `fastapi`, `angular` |

### Qualified names

| Kind | Qualified name | Example |
|---|---|---|
| `Workspace` | Always `workspace`. The `name` is the workspace root's folder name | `workspace` |
| `Project` | The project id | `billing-api` |
| `Binary` | The binary's name | `worker` |
| `Stack` | The Compose name | `ledger` |
| `Service`, `ExternalService` | The service's name in its compose file | `api` |
| `Network` | The real name when known, else the name in the compose file | `acme-backbone` |
| `Topic`, `Queue` | The external service's name, `/`, the topic or queue name | `kafka/invoice.created` |
| `File` | The file's path | `src/billing/worker.py` |
| `Route` | Its handler's qualified name, `@`, then its `name` (rule N12) | `billing.routes.invoices.get_invoice@GET /{invoice_id}` |
| `Command` | The module's qualified name, `@`, then its `name` (rule N12) | `ledger.consumer@ledger-consumer replay` |
| Other code kinds | The language's own dotted path | `shared_api.models.Invoice` |

## Rules

What each language can express. A value outside its row is refused when the node is built (rule N9):

| Language | Refused |
|---|---|
| `Python` | `visibility` of `Protected` or `Internal`. `framework` of `Angular` |
| `TypeScript` | `framework` of `Fastapi`. The rest is settled when TypeScript is parsed (Release 2) |

A role suits only some kinds (rule N10):

| Role | Kinds |
|---|---|
| `App`, `Router` | `Variable` |
| `Middleware`, `ExceptionHandler`, `LifecycleHook`, `Fixture` | `Function`, `Method` |
| `Model` | `Class` |

| Id | Rule | Enforced |
|---|---|---|
| N9 | A code node's data suits the language of the file it is parsed from, and a binary's framework suits its project's language, as in the language table. The language is given when the node is built and is not stored on it | Build |
| N10 | A role suits the kind, as in the role table. `app` is given only when `framework` is `Fastapi` | Build for the role, Type for `app` |
| N11 | A `Service` or `ExternalService` holds `hosts`, the names it has on every network (the `container_name` only, so none or one), and `aliases`, its names on one network each, keyed by the `Network` node's qualified name. No text is empty. Every list is sorted and without duplicates, and a key with an empty list is dropped. The compose key is not in `hosts`. Neither field is part of the node's id. The fields are private, so `ServiceData::new` is the only way to build the value | Build |
| N12 | A `Route`'s `name` is its HTTP method in uppercase, one space, then `Template::render` of its local path as written on the decorator, not the mounted path: `GET /{invoice_id}`. A WebSocket route's method is written `WEBSOCKET`. Its `qualified_name` is its handler's qualified name, `@`, then its `name`: `billing.routes.invoices.get_invoice@GET /{invoice_id}`. A `Command`'s `name` is the program, then each word of its path, joined by single spaces: `ledger-consumer replay`. Its `qualified_name` is the module's qualified name, `@`, then its `name`: `ledger.consumer@ledger-consumer replay`. The Acme Shop reference graph (`examples/acme-shop/site/graph.json`) follows this rule | Indexer |

N12 is kept by how the indexer forms the names, so no constructor checks it. `ServiceData::new` checks N11. The node constructors of [building-nodes](./building-nodes.md) check N9 (`Node::parsed`, `Node::binary`) and N10 (`Node::parsed`, `Node::restore`). What each refuses:

| Rule | Refuses |
|---|---|
| N9 | Python with `Protected` or `Internal`, or with `Angular`. TypeScript with `Fastapi` |
| N10 | `App` or `Router` off a `Variable`. `Middleware`, `ExceptionHandler`, `LifecycleHook` or `Fixture` off a `Function` or `Method`. `Model` off a `Class` |
| N11, by `ServiceData::new` | An empty text in `hosts`, in an alias, or as a network key. Unsorted or repeated values are sorted and deduplicated, and a key with an empty list is dropped, none refused |

How the type keeps the Type part:

| Rule | How the type keeps it |
|---|---|
| N11, for the kind | `hosts` and `aliases` are private fields of `ServiceData`, which `Service` and `ExternalService` hold, and of no other data |
| N10, for `app` | `app` is a field of `Framework::Fastapi` and of no other variant |

## Behaviour

- N11 is checked by `ServiceData::new`, not by a node constructor. A `Service` node is given a `ServiceData` that already holds N11. Read the values with `hosts()` and `aliases()`.
- N9 is checked by `Node::parsed` and `Node::binary`, and N10 by `Node::parsed` and `Node::restore`, defined in [building-nodes](./building-nodes.md). `Node::declared` checks neither: `DeclaredKind` has no code kind, no `Binary` and no role. `Node::parsed` takes the language from `ParsedFrom::Source`. `Node::binary` takes its project's `Language`. Neither stores the language.
- A Python `Method` with `Protected` is refused with N9.
- `Node::binary` with `Angular` and `Python` is refused with N9. `Fastapi` and `Python` is accepted.
- `ServiceData::new` built from aliases `{"net": ["billing", "api", "billing"]}` holds `{"net": ["api", "billing"]}`: sorted, deduplicated (N11). An empty text entry is refused with N11.
- Aliases `{"acme-backbone": ["billing", "api", "billing"], "edge": []}` hold `{"acme-backbone": ["api", "billing"]}`: sorted, deduplicated, and the empty list is dropped (N11). An empty alias or key is refused with N11.
- `aliases` is keyed by the `Network` node's qualified name: the real name when known, else the stack-local key. The workspace layer fills it ([networks](../workspace-indexing/networks.md)).
- N12 is kept by the indexer, so no node constructor refuses a name that breaks it. The three routes of the Acme Shop reference graph are named `GET /{invoice_id}`, `POST /` and `POST /entries`, with qualified names `billing.routes.invoices.get_invoice@GET /{invoice_id}`, `billing.routes.invoices.create_invoice@POST /` and `ledger.api.add_entry@POST /entries`. Its three commands are named `ledger-consumer`, `ledger-consumer run` and `ledger-consumer replay`, with qualified names `ledger.consumer@ledger-consumer`, `ledger.consumer@ledger-consumer run` and `ledger.consumer@ledger-consumer replay`.
- A `Function` with role `Router` is refused with N10. A `Variable` with role `Router` is accepted.
- `Framework::name` drops the data: `Fastapi { app: Some(..) }.name()` is `FrameworkName::Fastapi`. `NoFramework` is stored as `none`.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Data that the language cannot express, or a binary's framework that does not suit its project's language | `DomainError::Rule { rule: RuleId::N9, message }`, printed as `rule N9: <message>` | `n/a` |
| An empty text in a service's `hosts`, an alias, or a network key | `DomainError::Rule { rule: RuleId::N11, message }`, printed as `rule N11: <message>` | `n/a` |
| A role on a kind the role table does not give it | `DomainError::Rule { rule: RuleId::N10, message }`, printed as `rule N10: <message>` | `n/a` |

## Success criteria

The N9 and N10 tests build nodes through the constructors of [building-nodes](./building-nodes.md), which check them. The N11 tests call `ServiceData::new` and read the result with `hosts()` and `aliases()`.

| Test | Level | Asserts |
|---|---|---|
| `framework_name_drops_app` | Unit | `Fastapi { app: Some(..) }.name()` is `FrameworkName::Fastapi` |
| `rule_n9_python_refuses_protected` | Unit | A Python `Method` with `Protected` is refused with N9 |
| `rule_n9_binary_framework_suits_project_language` | Unit | `Node::binary` with `Angular` and `Python` is refused with N9. `Fastapi` and `Python` is accepted |
| `rule_n10_router_role_only_on_variable` | Unit | A `Function` with role `Router` is refused with N10 |
| `rule_n10_accepts_router_role_on_variable` | Unit | A `Variable` with role `Router` is accepted |
| `rule_n11_hosts_and_aliases_sorted_and_deduplicated` | Unit | `ServiceData::new` with hosts `["b-name", "b-name"]` and aliases `{"net": ["billing", "api", "billing"]}` has `hosts()` `["b-name"]` and `aliases()` `{"net": ["api", "billing"]}` |
| `rule_n11_refuses_empty_host` | Unit | `ServiceData::new` with hosts `[""]` is refused with N11 |
| `rule_n11_refuses_empty_alias` | Unit | `ServiceData::new` with aliases `{"net": ["api", ""]}` is refused with N11 |
| `rule_n11_refuses_empty_network_key` | Unit | `ServiceData::new` with aliases `{"": ["api"]}` is refused with N11 |
| `rule_n11_empty_alias_list_is_dropped` | Unit | Aliases `{"net": []}` give `aliases()` `{}` |
| `route_and_command_names_match_reference` | Unit | Names formed by N12 equal the values of `examples/acme-shop/site/graph.json`: a `GET` route to local path `/{invoice_id}` on handler `billing.routes.invoices.get_invoice` has `name` `GET /{invoice_id}` and `qualified_name` `billing.routes.invoices.get_invoice@GET /{invoice_id}`. A command of module `ledger.consumer`, program `ledger-consumer` and path `["replay"]` has `name` `ledger-consumer replay` and `qualified_name` `ledger.consumer@ledger-consumer replay`. Program `ledger-consumer` with an empty path has `name` `ledger-consumer`. A WebSocket route to `/ws` has `name` `WEBSOCKET /ws` |
| `service_hosts_and_aliases_not_in_id` | Unit | Two `Service` nodes with the same compose key and different `hosts` or `aliases` have the same id |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| What TypeScript can express, beyond `framework` of `Fastapi` (N9) | R2 | Settled when TypeScript is parsed |
| A binary's framework is decided before parsing, per binary, from the configuration, then a compose command, then the entry file. A framework's rules read every file that imports it | `workspace-indexing` | ADR 0015. The result is `BinaryData`, defined here |

## Open questions

None.
