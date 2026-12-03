# Feature: Networks

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `W7`, `W9` (`NetworkNameUnknown`), `W17`
Depends on: [stacks](./stacks.md)

## Objective

Services on the same network can reach each other. A network is only a name, and two stacks share a network when their files give it the same real name. This feature works out each network's real name, makes one node per real name, and records which services join it. A name built from a variable cannot be read; without a configuration entry it is treated as private to its stack, with a warning. An external network with no name has the name of its key, as Docker gives it. [link-network-check](./link-network-check.md) uses the result to check links. When it is done, Acme Shop has the networks `acme-backbone`, joined by six services across three stacks, and `billing-api_default`, joined by two, with eight `Joins` edges and no warning. It also answers which services a host name in code can mean, for a caller on the same networks: `HostIndex::resolve` ([Host names](#host-names)). That answer narrows a match and never makes a link.

## Interface

```rust
// src/use_cases/index/networks.rs

/// One network of one stack, as named in that stack's files.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ResolvedNetwork {
    pub stack: ComposeName,
    pub key: String,
    /// `None` when the name cannot be read and the configuration does not give it.
    pub real_name: Option<String>,
    /// True when the configuration's `networks` entry gave the real name.
    pub from_configuration: bool,
    /// Where the files define it; `None` for the implicit `default`.
    pub location: Option<ComposeLocation>,
    /// True when the files state the real name: `NetworkName::Stated`, and no configuration entry.
    pub stated: bool,
}

pub fn resolve_networks(config: &Config, stacks: &[ResolvedStack])
    -> Result<(Vec<ResolvedNetwork>, Vec<LayerWarning>), Vec<ConfigProblem>>;

/// Host names of services, found through the graph's `Joins`, `Runs` and `BuiltFrom` edges
/// and the `hosts` of `Service` and `ExternalService` nodes. Built once the layer is in the graph.
pub struct HostIndex { /* built from the graph's Joins, Runs and BuiltFrom edges and node hosts */ }

pub enum HostResolution {
    /// The project has no service: it runs on the host, and network names do not apply.
    NoServices,
    /// No service that shares a common network with the project's services has this host name.
    Unknown,
    /// One or more services or external services with this host name share a common network.
    Services(Vec<NodeId>),
}

impl HostIndex {
    pub fn build(graph: &Graph) -> HostIndex;
    pub fn resolve(&self, project: &ProjectId, host: &str) -> HostResolution;
}
```

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WN1 | A network's real name is the first of these that applies: (1) its stack's configuration entry under `networks`, used exactly as written; (2) the name its files state (`Stated`); (3) none, when its `name` is `Unreadable` ([WN3](#rules)); (4) its key as written, with no project prefix, when it is `external` and its files give no `name` (`Unstated`), as Docker does; (5) `<Compose name>_<key>`. The form of (5) applies only to a network the stack creates | Indexer |
| WN2 | A configuration entry wins over a name the files state. Using it gives a log line, not a warning | Indexer |
| WN3 | A network whose name is `Unreadable`, external or not, and that has no configuration entry has no real name (WN1 step 3), and gives one `NetworkNameUnknown` warning whose subject is that network. An `external` network whose files give no `name` is not in this case: it has the real name of its key (WN1 step 4), and no warning | Indexer |
| WN4 | Each distinct known real name gives one `Network` node, with the `Workspace` scope and the real name as its name and qualified name, however many stacks use it. The implicit `default` network of a stack gets a node only when a service of that stack joins it | Indexer |
| WN5 | A `Network` node with a known real name is `Parsed`, with `ParsedFrom::Compose`, from the location of the first network entry, in stack order, whose file states that name. When no file entry states it, it is `Declared` | Indexer |
| WN6 | A network with no real name gives a `Network` node of its own, with its stack's `Stack` scope and its key as its name and qualified name. It is shared with no other stack | Indexer |
| WN7 | Each service and external service gives one `Joins` edge, with `Compose`, to the node of each network it joins ([WC6](./compose-files.md#rules), [WC7](./compose-files.md#rules)) | Indexer |
| WN8 | The host names of a `Service` or `ExternalService` on a network n are its compose key, its `hosts` and its `aliases[n]`. The key and the `container_name` resolve on every network the service joins; an alias resolves only on the network it is declared under ([WC13](./compose-files.md#rules), [WC14](./compose-files.md#rules)). The node's `hosts` holds the `container_name` (0 or 1 entry), and its `aliases` maps a `Network` node's qualified name to that network's aliases, sorted and deduplicated; the key is the node's name and is not repeated. Neither field is part of the node id | Indexer |
| WN9 | `HostIndex::resolve(project, host)` works in order. (1) The project's services are the services and external services with a `Runs` edge to one of the project's binaries, or a `BuiltFrom` edge to the project; with none, the result is `NoServices`. (2) `localhost`, `127.0.0.1`, `0.0.0.0` and `::1` give `Unknown`. (3) A candidate is a service or external service that shares a common network n with one of the project's services, and whose name or `hosts` equals `host`, or whose `aliases[n]` contains `host`, for that same n (exact text, ASCII case-insensitive). Alias matching uses the `Network` node and not its text: `aliases[n]` is read with the key of the common network node n. A network with no real name is a node of its own stack (WN6), so a stack-local key in one stack never matches a network of another stack, nor a workspace network whose real name happens to equal that key. (4) No candidate gives `Unknown`, else `Services` with the candidates, sorted by node id. Common network is as in [WK6](./link-network-check.md#rules): the same known real name, or the same nameless network in the same stack. A service shares a common network with itself, so a project's own service is a candidate | Indexer |
| CF15 | Every key under a stack's `networks` in the configuration is a network in that stack's files. A key that is not gives a `ConfigProblem` with `ConfigRule::Cf15` | Indexer |

The tests of WN8 and WN9 build the graph with `build_workspace_layer` and call `HostIndex::build` on it. The project level is deliberate: host resolution runs before reach ([HT8](../code-indexing/http-call-matching.md)), when the calling binary is not known.

CF15 is the configuration guide's rule 15, checked here because it needs the compose files. The tests of WN4 to WN7 run through `build_workspace_layer` ([workspace-layer](./workspace-layer.md)).

## Behaviour

**Acme Shop.**

| Stack | Key | Files say | Configuration | Real name | Joined by |
|---|---|---|---|---|---|
| `acme-infra` | `backbone` | `Stated("acme-backbone")` | none | `acme-backbone` | `kafka`, `postgres` |
| `billing-api` | `default` | implicit | none | `billing-api_default` | `api`, `worker` |
| `billing-api` | `backbone` | `Stated("acme-backbone")`, external | none | `acme-backbone` | `api`, `worker` |
| `ledger` | `backbone` | `Unreadable("${BACKBONE_NET}")`, external | `acme-backbone` | `acme-backbone` | `api`, `consumer` |

`acme-infra`'s and `ledger`'s implicit `default` networks are joined by no service, so they get no node (WN4).

Two `Network` nodes:

| Node | Origin | Id |
|---|---|---|
| `acme-backbone` | `Parsed` from `docker-compose.yml`, 6:2 to 6:33: `acme-infra` comes first in stack order (WN5) | `e9d2fdd538d33b2b` |
| `billing-api_default` | `Declared`: no file entry states it | `40e474e3b1528d5f` |

Eight `Joins` edges, all `Compose`: `kafka` and `postgres` to `acme-backbone`; billing's `api` and `worker` each to `billing-api_default` and `acme-backbone`; ledger's `api` and `consumer` to `acme-backbone`. Using ledger's entry writes one log line (WN2). No warning.

**Without ledger's entry.** Ledger's `backbone` has no real name. It gets a `Network` node `backbone` in scope `Stack(ledger)`, below the stack, joined by `api` and `consumer`, and one `NetworkNameUnknown` about it (WN3, WN6). Ledger then shares no network with `kafka`, and [link-network-check](./link-network-check.md) warns about the consumer's link.

**A wrong key.** A configuration entry `networks: {backend: acme-backbone}` on ledger, whose files name only `backbone`, gives one `ConfigProblem` for `CF15`.

## Host names

A host name written in code, such as `bootstrap_servers="kafka:9092"` or `http://ledger:8000/...`, is the DNS name of a service on a Docker network. When the caller's services and that service share a network, the host can be resolved to the service. Resolution is defined here once. [http-call-matching](../code-indexing/http-call-matching.md) and [message-matching](../code-indexing/message-matching.md) use it to narrow a match and to name the link to add. It never creates a link: no `ConnectsTo`, `Publishes`, `Subscribes` or `Uses` edge comes from it ([ADR 0025](../../adrs/0025-hosts-in-code-are-resolved-through-shared-networks.md)).

**Acme Shop**, from the project that makes the call:

| Caller project | Host | Result | Why |
|---|---|---|---|
| `billing-api` (`worker`) | `kafka` | `Services([kafka])` | `kafka` of `acme-infra` shares `acme-backbone` with billing's services (WN9) |
| `billing-api` | `postgres` | `Services([postgres])` | The same |
| `ledger-api` | `api` | `Services([billing api, ledger api])` | Both services are named `api`, and both join `acme-backbone` with ledger's services. Ledger's own `api` counts (WN9). Resolution narrows the candidates to these two and does not pick one; [HT15](../code-indexing/http-call-matching.md#rules) then keeps the route paths of both |
| `billing-api` | `billing` | `Unknown` | No service has that name, or that alias on a shared network |
| `billing-api` | `localhost` | `Unknown` | Never resolved |
| `web-app` | `kafka` | `NoServices` | `web-app` runs on the host |

Without ledger's network entry, ledger's `backbone` has no real name, so `ledger-api` asking for `kafka` gives `Unknown`, as the link check warns ([WK6](./link-network-check.md#rules)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A configuration `networks` key that the stack's files do not name | `ConfigProblem { rule: ConfigRule::Cf15, .. }`, text below | `n/a` |

A problem prints as `<field>: <message> (CF15)`. The field is `<stack field>.networks.<key>`, where `<stack field>` is `compose[<i>]` for a shared stack and `projects[<i>].compose` for a project's own stack ([README](./README.md#configuration-problems)).

| Problem | Message |
|---|---|
| CF15 | `no network named "<key>" in the compose files of stack "<stack>"` |

For example, `networks: {backend: acme-backbone}` on ledger prints `projects[2].compose.networks.backend: no network named "backend" in the compose files of stack "ledger" (CF15)`.

| Warning | Subject | Message |
|---|---|---|
| `NetworkNameUnknown` (WN3) | the network | `network "<key>" of stack "<stack>" has a name that cannot be read, "<name>": give its real name under "networks" in the configuration` |

`<name>` is the text as written. For example: `network "backbone" of stack "ledger" has a name that cannot be read, "${BACKBONE_NET}": give its real name under "networks" in the configuration`.

The log line of WN2 is `network "<key>" of stack "<stack>" takes the name "<name>" from the configuration`, such as `network "backbone" of stack "ledger" takes the name "acme-backbone" from the configuration`.
## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_wn1_unstated_network_gets_the_compose_name_in_front` | Unit | Billing's `default` has the real name `billing-api_default` |
| `rule_wn1_external_network_without_a_name_uses_its_key` | Unit | In stack `billing-api`, an external network `shared` with no `name` and no configuration entry has the real name `shared`, not `billing-api_shared`, `external == true`, no warning; a network the stack creates, `own`, keeps `billing-api_own` |
| `rule_wn1_configuration_entry_beats_the_key_of_an_external_network` | Unit | The same `shared`, with the configuration entry `shared: acme-shared`, has the real name `acme-shared` and `from_configuration` |
| `rule_wn1_unreadable_external_network_does_not_fall_back_to_its_key` | Unit | An external network `backbone` with `name: "${BACKBONE_NET}"` and no configuration entry has `real_name == None`, not `backbone`; WN3 gives its warning |
| `rule_wn2_configuration_network_name_wins` | Unit | Ledger's `backbone` is `acme-backbone`, with `from_configuration`, and no warning; one log line, exactly `network "backbone" of stack "ledger" takes the name "acme-backbone" from the configuration` |
| `rule_wn3_unreadable_network_without_an_entry_warns` | Unit | One `NetworkNameUnknown` about `Subject::Network { stack: ledger, key: backbone }`, with the message `network "backbone" of stack "ledger" has a name that cannot be read, "${BACKBONE_NET}": give its real name under "networks" in the configuration`, and `real_name == None` |
| `rule_wn3_external_network_without_a_name_does_not_warn` | Unit | An external network with no `name` and no entry gives no `NetworkNameUnknown` |
| `rule_wn4_one_node_per_real_name` | Unit | Through `build_workspace_layer`: two `Network` nodes for Acme, `acme-backbone` and `billing-api_default`; no `acme-infra_default` |
| `rule_wn5_shared_network_is_parsed_from_the_first_stack` | Unit | Through `build_workspace_layer`: `acme-backbone` is parsed from `docker-compose.yml`, 6:2 to 6:33, id `e9d2fdd538d33b2b`; `billing-api_default` is declared, id `40e474e3b1528d5f` |
| `rule_wn6_unknown_network_sits_below_its_stack` | Unit | Through `build_workspace_layer`, without ledger's entry: a `Network` `backbone` in scope `Stack(ledger)` |
| `rule_wn7_acme_joins_edges` | Unit | Through `build_workspace_layer`: the eight `Joins` edges listed above, all `Compose` |
| `rule_cf15_unknown_network_key` | Unit | One problem, `ConfigRule::Cf15`, printing exactly `projects[2].compose.networks.backend: no network named "backend" in the compose files of stack "ledger" (CF15)` |
| `rule_wn8_host_names_are_key_container_name_and_aliases` | Unit | A service `api` with `container_name: billing_api` and alias `billing` on `backbone` has `hosts == ["billing_api"]` and `aliases == {"acme-backbone": ["billing"]}`; the node id does not change with either |
| `rule_wn9_acme_worker_resolves_kafka` | Unit | `resolve(billing-api, "kafka")` is `Services([kafka])` |
| `rule_wn9_same_name_on_a_shared_network_is_ambiguous` | Unit | `resolve(ledger-api, "api")` is `Services` of billing's `api` and ledger's `api` |
| `rule_wn9_project_without_service_has_no_services` | Unit | `resolve(web-app, "kafka")` is `NoServices` |
| `rule_wn9_unknown_host_and_local_hosts` | Unit | `billing`, `localhost`, `127.0.0.1`, `0.0.0.0` and `::1` give `Unknown` |
| `rule_wn9_host_without_common_network_is_unknown` | Unit | Without ledger's network entry, `resolve(ledger-api, "kafka")` is `Unknown` |
| `rule_wn9_host_comparison_ignores_ascii_case` | Unit | `KAFKA` resolves as `kafka`; a non-ASCII difference does not match |
| `rule_wn9_alias_resolves_to_its_service` | Unit | A host equal to an alias that a service declares on the shared network gives that service |
| `rule_wn9_alias_on_an_unshared_network_is_unknown` | Unit | A host equal to an alias that a service declares only on a network the caller's services do not join gives `Unknown` |
| `rule_wn9_same_nameless_key_in_two_stacks_does_not_match` | Unit | Two stacks each have a nameless network `backbone`; a service declares the alias `db` on one, and the caller's service joins only the other: `resolve(caller, "db")` is `Unknown` |
| `rule_wn9_nameless_key_equal_to_a_real_name_does_not_match` | Unit | A service declares the alias `db` on a nameless stack-local network with key `acme-backbone`, and the caller joins the workspace network whose real name is `acme-backbone`: `resolve(caller, "db")` is `Unknown` |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| Does a network that a file declares and no service joins get a node? | WN4 |
| Is a network with no real name `Parsed` from its file entry, or `Declared`? Its id depends on it | WN6 |
| Should an external declaration be passed over when choosing which entry a shared network is parsed from? In Acme it makes no difference | WN5 |

