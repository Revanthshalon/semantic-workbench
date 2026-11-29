# Feature: Networks

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `W7`, `W9` (`NetworkNameUnknown`)
Depends on: [stacks](./stacks.md)

## Objective

Services on the same network can reach each other. A network is only a name, and two stacks share a network when their files give it the same real name. This feature works out each network's real name, makes one node per real name, and records which services join it. A name built from a variable cannot be read; without a configuration entry it is treated as private to its stack, with a warning. [link-network-check](./link-network-check.md) uses the result to check links. When it is done, Acme Shop has the networks `acme-backbone`, joined by six services across three stacks, and `billing-api_default`, joined by two, with eight `Joins` edges and no warning.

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
```

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WN1 | A network's real name is its stack's configuration entry under `networks`, used exactly as written, else the name its files state, else the key as written when the network is external, else `<Compose name>_<key>`. The `<Compose name>_<key>` form applies only to a network the stack creates | Indexer |
| WN2 | A configuration entry wins over a name the files state. Using it gives a log line, not a warning | Indexer |
| WN3 | A network whose name is `Unreadable` and that has no configuration entry has no real name, and gives one `NetworkNameUnknown` warning whose subject is that network | Indexer |
| WN4 | Each distinct known real name gives one `Network` node, with the `Workspace` scope and the real name as its name and qualified name, however many stacks use it. The implicit `default` network of a stack gets a node only when a service of that stack joins it | Indexer |
| WN5 | A `Network` node with a known real name is `Parsed`, with `ParsedFrom::Compose`, from the location of the first network entry, in stack order, whose file states that name. When no file entry states it, it is `Declared` | Indexer |
| WN6 | A network with no real name gives a `Network` node of its own, with its stack's `Stack` scope and its key as its name and qualified name. It is shared with no other stack | Indexer |
| WN7 | Each service and external service gives one `Joins` edge, with `Compose`, to the node of each network it joins ([WC6](./compose-files.md#rules), [WC7](./compose-files.md#rules)) | Indexer |
| CF15 | Every key under a stack's `networks` in the configuration is a network in that stack's files. A key that is not gives a `ConfigProblem` with `ConfigRule::Cf15` | Indexer |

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

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A configuration `networks` key that the stack's files do not name | `ConfigProblem { rule: ConfigRule::Cf15, .. }` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_wn1_unstated_network_gets_the_compose_name_in_front` | Unit | Billing's `default` has the real name `billing-api_default` |
| `rule_wn1_external_network_without_a_name_uses_its_key` | Unit | An external network `shared` with no `name` has the real name `shared`, not `<Compose name>_shared`; a network the stack creates keeps `<Compose name>_<key>` |
| `rule_wn2_configuration_network_name_wins` | Unit | Ledger's `backbone` is `acme-backbone`, with `from_configuration`, and no warning |
| `rule_wn3_unreadable_network_without_an_entry_warns` | Unit | One `NetworkNameUnknown` about `Subject::Network { stack: ledger, key: backbone }`, and `real_name == None` |
| `rule_wn4_one_node_per_real_name` | Unit | Through `build_workspace_layer`: two `Network` nodes for Acme, `acme-backbone` and `billing-api_default`; no `acme-infra_default` |
| `rule_wn5_shared_network_is_parsed_from_the_first_stack` | Unit | Through `build_workspace_layer`: `acme-backbone` is parsed from `docker-compose.yml`, 6:2 to 6:33, id `e9d2fdd538d33b2b`; `billing-api_default` is declared, id `40e474e3b1528d5f` |
| `rule_wn6_unknown_network_sits_below_its_stack` | Unit | Through `build_workspace_layer`, without ledger's entry: a `Network` `backbone` in scope `Stack(ledger)` |
| `rule_wn7_acme_joins_edges` | Unit | Through `build_workspace_layer`: the eight `Joins` edges listed above, all `Compose` |
| `rule_cf15_unknown_network_key` | Unit | One problem, `ConfigRule::Cf15` |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| Does a network that a file declares and no service joins get a node? | WN4 |
| Is a network with no real name `Parsed` from its file entry, or `Declared`? Its id depends on it | WN6 |
| Should an external declaration be passed over when choosing which entry a shared network is parsed from? In Acme it makes no difference | WN5 |
| The text of the log line of WN2, and the message of `NetworkNameUnknown` | WN2, WN3 |
| The `field` and `message` of the `CF15` problem | CF15 |
