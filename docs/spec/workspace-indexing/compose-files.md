# Feature: Compose files

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `W4`, `W5`
Depends on: none

## Objective

A stack is described by one compose file or several, given to Docker in order. This feature finds a project's compose files when the configuration lists none, reads a stack's files, and merges them as Docker does, a later file overriding an earlier one. It keeps only what the graph uses: each service's build context, target, Dockerfile, build arguments, entrypoint, command, networks, container name and network aliases, each network's name, and where each service and network is written. It reads text only and knows nothing of the configuration. When it is done, `read_compose` gives the three Acme Shop stacks as the tests below describe, and `discover_compose_files` finds billing's and ledger's files.

## Interface

```rust
// src/adapters/driven/parse/compose.rs

/// A stack's compose files, merged.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ComposeStack {
    /// The top-level `name`, if a file gives one.
    pub name: Option<String>,
    pub services: BTreeMap<String, ComposeService>,
    pub networks: BTreeMap<String, ComposeNetwork>,   // key: the network as named in the files
    /// Keys that were read and not followed: `include`, `extends`, `profiles`.
    pub skipped_keys: Vec<String>,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ComposeService {
    pub build_context: Option<String>,             // as written
    pub build_target: Option<String>,
    pub dockerfile: Option<String>,                // `build.dockerfile`, relative to the context
    pub build_args: BTreeMap<String, String>,      // `build.args`
    pub entrypoint: Option<String>,
    pub command: Option<String>,
    /// The networks the service joins, by key. Empty when `network_mode` is `host` or `none`.
    pub networks: Vec<String>,
    pub network_mode: Option<String>,
    /// `container_name`, as written. `None` when absent or when it holds `${`.
    pub container_name: Option<String>,
    /// The `aliases` under each network the service joins in mapping form, keyed by the network
    /// key as written in the files. Each list is sorted and deduplicated. Values that hold `${`
    /// are dropped. A network in list form has no entry.
    pub aliases: BTreeMap<String, Vec<String>>,
    /// Where the service is written: the first file that defines it.
    pub location: ComposeLocation,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ComposeNetwork {
    pub name: NetworkName,
    pub external: bool,
    /// Where the network is written: the first file that defines it. `None` for the
    /// implicit `default` network.
    pub location: Option<ComposeLocation>,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum NetworkName {
    /// A `name` given in a file.
    Stated(String),
    /// A `name` that holds a variable, such as `"${BACKBONE_NET}"`, as written.
    Unreadable(String),
    /// No `name`.
    Unstated,
}

/// One place in a compose file. `file` is a path from the workspace root.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ComposeLocation { pub file: RelPath, pub span: Span }

#[derive(Debug, Clone, PartialEq, Eq)]   // and `Display`, `Error`: text open
pub enum ComposeError {
    /// A file is not valid YAML, or not a mapping where compose expects one.
    Syntax { file: RelPath, message: String },
}

/// Reads and merges a stack's files, in the order given. Each item is a file's path from
/// the workspace root, and its text.
pub fn read_compose(files: &[(RelPath, String)]) -> Result<ComposeStack, ComposeError>;

/// Given the names of the files in a project's root folder, the compose files Docker would
/// read by default, in order.
pub fn discover_compose_files(present: &[String]) -> Vec<String>;

/// The span of a whole file: from line 1, column 0, to the end of its last line.
pub fn whole_span(text: &str) -> Span;
```

`RelPath` and `Span` are the domain's ([names-and-paths](../graph-model/names-and-paths.md), [positions-and-templates](../graph-model/positions-and-templates.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WC1 | `discover_compose_files` returns the first of `compose.yaml`, `compose.yml`, `docker-compose.yaml` and `docker-compose.yml` that is present, followed by its override file when that is present: `compose.override.yaml`, `compose.override.yml`, `docker-compose.override.yaml` or `docker-compose.override.yml`, with the same stem and extension. With none present it returns nothing | Indexer |
| WC2 | Files are merged in the order given. A later file adds the services and networks an earlier one lacks | Indexer |
| WC3 | A later file that repeats a service replaces that service's build target, command and `container_name`. Its `aliases` are added to the earlier ones, per network key | Indexer |
| WC4 | A `command` written as a list is joined with single spaces: `["uvicorn", "billing.api:app"]` gives `uvicorn billing.api:app` | Indexer |
| WC5 | `build: <path>` is read as `build: {context: <path>}` | Indexer |
| WC6 | A service's `networks` are read from a list or from the keys of a mapping. A service that lists no network, and gives no `network_mode`, joins `default`. A `default` network exists in every stack, with `Unstated` and no location, even when no file declares it | Indexer |
| WC7 | A service whose `network_mode` is `host` or `none` joins no network: its `networks` is empty | Indexer |
| WC8 | A network `name` that contains `${` is `Unreadable`, holding the text as written. Any other `name` is `Stated`. No `name` is `Unstated`. `external: true` is recorded as `external` | Indexer |
| WC9 | A top-level `include`, and a service's `extends` and `profiles`, are not followed. Each key is added once to `skipped_keys`, and the service is read as written | Indexer |
| WC10 | A service's or network's location is in the first file that defines it. Its span starts at the column of its key, on the key's line, and ends at the end of the last line that is not blank and is indented further than the key | Indexer |
| WC11 | `whole_span` ends at the last line and its length in characters. A final newline does not start a line. An empty text gives line 1, column 0 to line 1, column 0 | Indexer |
| WC12 | A file that is not valid YAML gives `ComposeError::Syntax` naming that file. Nothing is merged | Indexer |
| WC13 | A service's `container_name` is kept as written. A value that contains `${` is dropped: `container_name` is `None` | Indexer |
| WC14 | A service's `aliases` are kept per network, as Docker resolves them: a map from the network key as written to the `aliases` list under that network in mapping form (`networks: {backbone: {aliases: [billing]}}`). Each list is sorted and deduplicated. A network written in list form has no entry. A value that contains `${` is dropped, and a network left with no value has no entry. An alias is looked up only on its own network in [networks](./networks.md#host-names) | Indexer |
| WC15 | A `<<:` merge key is expanded before anything is read: its mapping, or each mapping in its list (earlier ones first), is merged into the mapping that holds the key. A key written in the parent mapping wins over a merged one, and a key in an earlier mapping of the list wins over a later one. Spans stay those of where each value is written, so a merged value keeps the span of the anchor it came from | Indexer |

## Behaviour

**How a file is read.** Each file is read with `saphyr` (`0.4`) as `MarkedYaml`, which gives the line and column of every key and value. Spans (WC10) start from those positions, so no span is worked out by searching the text. A `serde` struct is not used, because it loses positions. `saphyr` does not expand `<<:` merge keys, so `read_compose` does it (WC15). `serde_yaml`, `serde_yaml_ng` and `serde_yml` are not used. A YAML error from `saphyr` becomes `ComposeError::Syntax`, with the file's path and the library's text (WC12).

**Acme's shared file**, `docker-compose.yml` at the workspace root:

```yaml
name: acme-infra
services:
  kafka:    {image: apache/kafka:3.8, networks: [backbone]}
  postgres: {image: postgres:16,      networks: [backbone]}
networks:
  backbone: {name: acme-backbone}
```

gives `name == Some("acme-infra")`, services `kafka` and `postgres` with no build context, each joining `backbone`, and network `backbone` with `Stated("acme-backbone")`, not external, at line 6, column 2 to line 6, column 33. `kafka` is at line 3, column 2 to line 3, column 59 (WC10). The stack also holds `default`, `Unstated` with no location (WC6). `whole_span` of the file is line 1, column 0 to line 6, column 33 (WC11).

**Billing's file**, `../billing-api/docker-compose.yml`: no `name`. `api` has context `.` and target `api`, `worker` context `.` and target `worker`, each joining `default` and `backbone`. `backbone` is `Stated("acme-backbone")` and external. `api` is at line 2, column 2 to line 2, column 78.

**Ledger's file**, `../ledger-api/docker-compose.yml`: `api` has context `.` from `build: .` (WC5) and no target. `consumer` has context `.` and the command `python -m ledger.consumer run`. `backbone` is `Unreadable("${BACKBONE_NET}")` and external (WC8).

**Discovery.** Given `compose.yaml`, `compose.yml`, `docker-compose.yaml`, `docker-compose.yml` and `compose.override.yaml`, it returns `compose.yaml`, then `compose.override.yaml`. Given only `docker-compose.yml`, as in billing and ledger, it returns `docker-compose.yml` (WC1).

**Two files.** A first file with `api: {build: {context: ., target: dev}}` and a second with `api: {build: {target: api}}, worker: {build: .}` give `api` with target `api`, and two services (WC2, WC3).

**Host names.** A service `api` with `container_name: billing_api` and `networks: {backbone: {aliases: [billing, billing-api]}, default: {aliases: [billing]}}` gives `container_name == Some("billing_api")` and `aliases == {"backbone": ["billing", "billing-api"], "default": ["billing"]}` (WC13, WC14). Acme's three files write neither, so every Acme service has `container_name == None` and no aliases.

**Not followed.** A file with `include:` and a service with `extends:` gives `skipped_keys == ["include", "extends"]` (WC9). The use case logs one line per key ([index-workspace-layer](./index-workspace-layer.md)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A file is not valid YAML | `ComposeError::Syntax { file, message }` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `acme_infrastructure_file` | Unit | Name `acme-infra`; `kafka` and `postgres` have no build context; network `backbone` is `Stated("acme-backbone")` at line 6, column 2 to line 6, column 33 |
| `acme_billing_file` | Unit | `api` and `worker` have build targets `api` and `worker`, and each joins `default` and `backbone`; `backbone` is external |
| `acme_ledger_file` | Unit | `backbone` is `Unreadable("${BACKBONE_NET}")`; neither service has a build target; `consumer` has the command `python -m ledger.consumer run` |
| `rule_wc1_discovery_prefers_compose_yaml_and_adds_its_override` | Unit | Given all four names and `compose.override.yaml`, returns `compose.yaml` then the override |
| `rule_wc3_later_file_overrides_build_target` | Unit | The second file's target wins |
| `rule_wc2_later_file_adds_a_service` | Unit | Two services after the merge |
| `rule_wc4_list_command_is_joined` | Unit | `command: ["uvicorn", "billing.api:app"]` gives `uvicorn billing.api:app` |
| `rule_wc5_build_shorthand_is_a_context` | Unit | `build: .` and `build: {context: .}` give the same service |
| `rule_wc6_service_without_networks_joins_default` | Unit | `networks == ["default"]`, and the stack has a `default` network with no location |
| `rule_wc7_host_network_mode_joins_nothing` | Unit | `network_mode: host` and `network_mode: none` each give `networks == []` |
| `rule_wc8_variable_network_name_is_unreadable` | Unit | `name: "${X}"` gives `Unreadable("${X}")`; no `name` gives `Unstated` |
| `rule_wc9_include_and_extends_are_skipped_and_reported` | Unit | `skipped_keys` holds both |
| `rule_wc10_service_span_covers_its_entry` | Unit | A block-style service of three lines spans from its key's column to the end of its third line |
| `rule_wc11_whole_span_of_text` | Unit | `"a\nbc\n"` gives 1:0 to 2:2; `""` gives 1:0 to 1:0 |
| `rule_wc12_broken_yaml_is_an_error` | Unit | `ComposeError::Syntax` naming the file, whose message is not empty |
| `rule_wc13_container_name_is_kept_unless_variable` | Unit | `container_name: billing_api` is kept; `container_name: "${NAME}"` gives `None` |
| `compose_merge_key_is_expanded_and_parent_wins` | Unit | With `x-base: &base {build: ., command: a}` and `api: {<<: *base, command: b}`, `api` has context `.` and the command `b`; the merged build keeps the span of where it is written under `x-base` (WC15) |
| `rule_wc14_aliases_are_kept_per_network` | Unit | Aliases under two networks give two entries, each sorted and deduplicated; list-form networks give no entry; an alias holding `${` is dropped |
| `rule_wc3_later_file_replaces_container_name_and_adds_aliases` | Unit | Two files for one service: the second's `container_name` wins; the aliases of both are present under their network keys |
| `acme_files_have_no_host_names` | Unit | No Acme service has a `container_name` or aliases |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Following `include`, `extends` and profiles | Later | The file is read as written |

## Open questions

| Question | Blocks |
|---|---|
| Which file's top-level `name` wins when several give one: the last, as Docker does? | WC2 |
| How a later file merges the fields other than build target, command, `container_name` and `aliases`: `build.context`, `build.dockerfile`, `build.args`, `entrypoint`, `networks`, `network_mode` | WC3 |
| Is an `entrypoint` written as a list joined with spaces, as `command` is? | WC4 |
| What a `network_mode` other than `host` or `none` gives, such as `service:api` or `container:x` | WC7 |
| The `Display` text of `ComposeError::Syntax` | `rule_wc12_broken_yaml_is_an_error` beyond its variant |
