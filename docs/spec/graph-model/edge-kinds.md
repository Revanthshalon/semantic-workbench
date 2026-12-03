# Feature: Edge kinds

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G5`, `G6`, `G12`
Depends on: [errors-and-rule-ids](./errors-and-rule-ids.md), [positions-and-templates](./positions-and-templates.md), [shared-enums](./shared-enums.md), [node-kinds](./node-kinds.md)

## Objective

This feature defines the 29 edge kinds of the graph, the data each kind holds, and which node kinds a workspace edge may connect. The data is part of the kind, so a kind can never carry another kind's data. Each kind has a fixed storage name, which is hashed into every reference id. When it is done, `EdgeKind` and `EdgeKindName` exist with their frozen names, and this feature defines E1 and E2, which forbid a workspace edge between the wrong kinds or from a node to itself, and E11, which limits the kinds a framework edge joins; [building-edges](./building-edges.md) checks E1 and E2, and `Graph::validate` in [graph-validation](./graph-validation.md) checks E11.

## Interface

Edge kinds:

| Group | Kinds |
|---|---|
| Code (19) | `Contains`, `Calls`, `Imports`, `Exports`, `Extends`, `Implements`, `References`, `TypeOf`, `Returns`, `Instantiates`, `Overrides`, `Decorates`, `Navigates`, `Mounts`, `Handles`, `Injects`, `Requests`, `Sends`, `Receives` |
| Workspace (10) | `DependsOn`, `Uses`, `EntryPoint`, `Runs`, `BuiltFrom`, `Joins`, `ConnectsTo`, `Publishes`, `Subscribes`, `Invokes` |

The framework kinds are `Mounts`, `Handles`, `Injects`, `Requests`, `Sends` and `Receives`.

`EdgeKindName::as_str` is the storage name of the kind. It is hashed into every reference id, so it never changes. Values not in `graph.json` (`exports`, `extends`, `implements`, `overrides`, `decorates`, `navigates`, `built_from`) follow the same snake-case rule and are fixed here:

| Variant | `as_str` | Variant | `as_str` | Variant | `as_str` |
|---|---|---|---|---|---|
| `Contains` | `contains` | `Instantiates` | `instantiates` | `DependsOn` | `depends_on` |
| `Calls` | `calls` | `Overrides` | `overrides` | `Uses` | `uses` |
| `Imports` | `imports` | `Decorates` | `decorates` | `EntryPoint` | `entry_point` |
| `Exports` | `exports` | `Navigates` | `navigates` | `Runs` | `runs` |
| `Extends` | `extends` | `Mounts` | `mounts` | `BuiltFrom` | `built_from` |
| `Implements` | `implements` | `Handles` | `handles` | `Joins` | `joins` |
| `References` | `references` | `Injects` | `injects` | `ConnectsTo` | `connects_to` |
| `TypeOf` | `type_of` | `Requests` | `requests` | `Publishes` | `publishes` |
| `Returns` | `returns` | `Sends` | `sends` | `Subscribes` | `subscribes` |
| | | `Receives` | `receives` | `Invokes` | `invokes` |

How the reference id hashes this name is defined in [node-identity](./node-identity.md).

### Edge data

The data is part of the kind, so a kind can never carry another kind's data.

| Kind | Data |
|---|---|
| `Imports` | `specifier`: the import as written. `alias`: the local name it is bound to, optional. `type_only`: true when the import only serves type checking, such as Python's `if TYPE_CHECKING:` |
| `DependsOn` | `scope`: `Build` or `Dev` |
| `ConnectsTo` | `protocol`: `Http`, `Grpc` or `Database` |
| `Mounts` | `prefix`: the path prefix the mount adds, a `Template`, optional. `tags`: the tags the mount adds |
| `Requests` | `method`: the HTTP method of the call. `path`: the call's path, with what stage 2b could fill in filled, and unknown parts as `{?}` |
| `Sends` | `name`: the topic, queue or stream name, as 2b filled it in |
| `Invokes` | `words`: the command words of the compose command, as written |
| The other twenty-two | none |

Storage names, in variant order:

| Enum | Storage names, in variant order |
|---|---|
| `DependencyScope` | `build`, `dev` |
| `Protocol` | `http`, `grpc`, `database` |

### Rust

```rust
// edge/kind.rs
#[derive(Debug, Clone, PartialEq, Eq)]   // not serialised itself: `Edge` writes `kind` (the `EdgeKindName`) and `data` (the fields below, as JSON-encoding gives them)
pub enum EdgeKind {
    // code
    Contains, Calls, Exports, Extends, Implements, References, TypeOf, Returns,
    Instantiates, Overrides, Decorates, Navigates, Handles, Injects, Receives,
    Imports { specifier: String, alias: Option<String>, type_only: bool },
    Mounts { prefix: Option<Template>, tags: Vec<String> },
    Requests { method: HttpMethod, path: String },
    Sends { name: String },
    // workspace
    DependsOn { scope: DependencyScope },
    ConnectsTo { protocol: Protocol },
    Invokes { words: Vec<String> },
    Uses, EntryPoint, Runs, BuiltFrom, Joins, Publishes, Subscribes,
}
impl EdgeKind { pub fn name(&self) -> EdgeKindName; }

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord, serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum EdgeKindName { Contains, Calls, /* ... 29 ... */ Invokes }
impl EdgeKindName {
    pub const ALL: [EdgeKindName; 29];
    pub fn as_str(self) -> &'static str;   // "depends_on"
    pub fn is_code(self) -> bool;          // 19
    pub fn is_workspace(self) -> bool;     // 10
    pub fn is_framework(self) -> bool;     // Mounts, Handles, Injects, Requests, Sends, Receives
}
#[derive(Debug, Clone, Copy, PartialEq, Eq, serde::Serialize)] #[serde(rename_all = "snake_case")] pub enum DependencyScope { Build, Dev }
#[derive(Debug, Clone, Copy, PartialEq, Eq, serde::Serialize)] #[serde(rename_all = "snake_case")] pub enum Protocol { Http, Grpc, Database }
```

### The workspace edge table

Each of the ten workspace edge kinds may only connect these node kinds (rule E1). Code edges are not restricted by E1. The six framework edges are restricted by E11.

| Workspace kind | From | To | Meaning |
|---|---|---|---|
| `DependsOn` | Project | Project | Uses the other project's code |
| `Uses` | Project | Stack | Uses that stack: the project's own stack, or a shared stack that lists the project |
| `EntryPoint` | Binary | File | Starts at this file |
| `Runs` | Service | Binary | Runs this binary |
| `BuiltFrom` | Service | Project | Is built from this project, binary unknown |
| `Joins` | Service, ExternalService | Network | Is on this network |
| `ConnectsTo` | Project, Binary | Project, Service, ExternalService | Reaches it over HTTP, gRPC or a database protocol |
| `Publishes` | Project, Binary | Topic, Queue | Sends messages to it |
| `Subscribes` | Project, Binary | Topic, Queue | Receives messages from it |
| `Invokes` | Service | Command | Runs this command of its binary. Found in stage 2, from the service's compose command |

### The framework edges

Six code edge kinds hold what a web framework does with code, what calls it over HTTP, and what sends and handles messages. `Mounts`, `Handles` and `Injects` are made by resolving a reference a framework profile records, so each has `resolved_by: Framework`. `Requests` is made by matching an HTTP client call to a route path, so it has `resolved_by: RouteMatch`. `Sends` and `Receives` are made by matching a producer or consumer to a declared topic or queue, so they have `resolved_by: MessageMatch`. An `Injects` edge from an app or router that has the same site as a `Mounts` edge from that node was given at the mount, and applies only to routes reached through it.

| Kind | From | To | Data | Says | Read by |
|---|---|---|---|---|---|
| `Mounts` | A `Variable` with role `App` or `Router` | A `Variable` with role `App` or `Router`, or a `Route` | `prefix`, optional | The source serves the target, under the prefix. From `include_router`, `mount` and a route decorator on a router or app | Route paths, `node` on a route, reach (downwards), `impact` |
| `Handles` | A `Route` or a `Command` | A `Function` or `Method` | none | This function runs when the route is called, or when the command is run | Reach, `impact` from a handler to its endpoints and services, `callers` |
| `Injects` | A `Function`, `Method` or `Route`, or a `Variable` with role `App` or `Router` | A `Function`, `Method` or `Class` | none | The framework calls the target and passes the result in, as FastAPI's `Depends` does, and as pytest does with a fixture | Reach, `impact` from a provider to every route that uses it, "which providers does this route use", the tests to run |
| `Requests` | A `Function`, `Method` or `File` | A `Route` | `method`, `path` | This code calls the route over HTTP: from another project, or from a test through `TestClient` | Reach, `impact`, the tests to run, API contracts, `node` on a route |
| `Sends` | A `Function`, `Method` or `File` | A `Topic` or `Queue` | `name` | This code sends messages to the topic or queue | `impact`, event contracts, `node` on a topic |
| `Receives` | A `Function` or `Method` | A `Topic` or `Queue` | none | This code handles the messages of the topic or queue | `impact`, event contracts, `node` on a topic |

The `resolved_by` values these kinds must carry are rule [E13](./provenance-and-resolution.md#rules). Which node kinds they may join is rule E11, checked by `Graph::validate`.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| E1 | A workspace edge connects only the node kinds its row allows in the workspace edge table. `Edge::new` takes the two end nodes, not their ids, so that it can check this | Build |
| E2 | A workspace edge never starts and ends at the same node | Build |
| E11 | A framework edge joins only these: `Mounts` from a `Variable` with role `App` or `Router` to such a `Variable` or to a `Route`: an `App` or `Router` mounts a `Router` or a `Route`, and a `Router` mounts another `Router`. `Handles` from a `Route` to a `Function` or `Method`. `Injects` from a `Function`, `Method`, `Route` or `Variable` with role `App` or `Router` to a `Function`, `Method` or `Class`. `Requests` from a `Function`, `Method` or `File` to a `Route`. `Handles` may also start at a `Command`. `Sends` from a `Function`, `Method` or `File`, and `Receives` from a `Function` or `Method`, to a `Topic` or `Queue` | Graph |

## Behaviour

E1 and E2 are checked by `Edge::new`, defined in [building-edges](./building-edges.md). `Edge::restore` skips E1 and still checks E2. How the constructors check them:

| Rule | Refuses |
|---|---|
| E1 | Ends that the workspace edge table does not allow. Code kinds pass |
| E2 | A workspace kind with `source == target`. A code loop, such as a recursive `Calls`, is allowed |

- `Edge::new` for `Joins` from a `Function` to a `Network` gives `Rule { rule: E1, .. }`.
- `EdgeKindName::ALL` holds 29 names. `is_code` is true for the 19 code kinds and `is_workspace` for the 10 workspace kinds. `is_framework` is true for `Mounts`, `Handles`, `Injects`, `Requests`, `Sends` and `Receives`, all of which are code kinds.
- `EdgeKind::name` maps a kind with its data to its `EdgeKindName`. Two kinds that differ only in data, such as two `Imports` with different `alias`, have the same name.
- The 29 `as_str` values above are asserted by `kind_names_are_frozen`, which also covers the node kind names and is owned by [node-kinds](./node-kinds.md).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A workspace edge whose ends the workspace edge table does not allow | `DomainError::Rule { rule: RuleId::E1, message }`, printed as `rule E1: <message>` | `n/a` |
| A workspace edge with the same source and target | `DomainError::Rule { rule: RuleId::E2, message }`, printed as `rule E2: <message>` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_e1_refuses_joins_from_function` | Unit | `Joins` from a `Function` to a `Network` is `Rule { rule: E1, .. }` |
| `rule_e1_accepts_runs_service_to_binary` | Unit | `Runs` from a `Service` to a `Binary` is accepted |
| `rule_e2_refuses_workspace_loop` | Unit | `DependsOn` from a project to itself is refused with E2. A `Calls` loop (recursion) is accepted |
| `rule_e11_refuses_handles_from_class` | Unit | Exactly one violation, E11 |
| `rule_e11_accepts_injects_from_app` | Unit | `Injects` from a `Variable` with role `App` to a `Function` gives no E11 violation |
| `edge_kind_names_split_19_10` | Unit | `is_code` for 19, `is_workspace` for 10 |

## Out of scope (deferred)

None.

## Open questions

None.
