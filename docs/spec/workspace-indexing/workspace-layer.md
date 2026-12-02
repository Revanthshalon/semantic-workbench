# Feature: Workspace layer

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `W1` to `W9`
Depends on: [pyproject-manifest](./pyproject-manifest.md), [local-dependencies](./local-dependencies.md), [compose-files](./compose-files.md), [dockerfiles](./dockerfiles.md), [service-command-line](./service-command-line.md), [stacks](./stacks.md), [networks](./networks.md), [service-matching](./service-matching.md), [binary-frameworks](./binary-frameworks.md), [projects-and-binaries](./projects-and-binaries.md), [links](./links.md), [link-network-check](./link-network-check.md), [project-checkouts](./project-checkouts.md)

## Objective

This feature builds the whole workspace layer from the configuration and what the readers gave, with no disk access, so it can be tested with values alone. It runs every resolver of the module, gathers every configuration problem they find, and turns their results into nodes, edges, file records, warnings and checkouts through the domain's constructors. It adds the `Contains` edges that make the layer one tree under the workspace node. When it is done, the Acme Shop inputs give exactly the layer of `fixtures::acme_workspace_layer()`: 27 nodes, 54 edges, five file records, one warning and four checkouts, and that layer passes `Graph::validate`.

## Interface

```rust
// src/use_cases/index/workspace_layer.rs

/// Everything the builder needs, as the use case read it.
pub struct LayerInput<'a> {
    /// The name of the workspace root's folder.
    pub workspace_folder: &'a Name,
    pub config: &'a Config,
    pub project_dirs: &'a BTreeMap<ProjectId, PathBuf>,
    pub manifests: &'a BTreeMap<ProjectId, Manifest>,
    /// Each stack's files, in stack order ([stacks](./stacks.md)).
    pub stacks: &'a [StackInput],
    /// The text of each Dockerfile the use case looked for, by path from the workspace root.
    /// `None` when it is missing or its bytes are not UTF-8.
    pub dockerfiles: &'a BTreeMap<RelPath, Option<String>>,
    /// Each binary's entry file that exists.
    pub entries: &'a [EntryFile],
    /// The probe of each binary's entry file, for the binaries [WB7](./binary-frameworks.md#rules) probes.
    pub probes: &'a BTreeMap<(ProjectId, Name), Option<Framework>>,
    pub checkouts: &'a BTreeMap<ProjectId, Checkout>,
}

/// Why no layer was built.
#[derive(Debug)]
pub enum LayerError {
    /// One configuration rule or more is broken. Holds every problem found.
    Config(Vec<ConfigProblem>),
    /// A domain constructor refused a value.
    Domain(DomainError),
}

/// The workspace layer, ready for `rebuild_workspace_layer`.
pub fn build_workspace_layer(input: LayerInput<'_>) -> Result<WorkspaceLayer, LayerError>;
```

`WorkspaceLayer` is the store's type ([workspace-layer in storage](../storage/workspace-layer.md)): `{ nodes, edges, warnings, checkouts }`, and `files: Vec<FileRecord>` for the entry file records ([WP5](./projects-and-binaries.md#rules)). `fixtures::acme_workspace_layer()` is defined in [graph-validation](../graph-model/graph-validation.md).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WY1 | `build_workspace_layer` reads no file and calls no port. The same input gives an equal layer: the same nodes, edges, records, warnings and checkouts, in the same order | Indexer |
| WY2 | The builder runs the resolvers in this order, decided by the drafter (no source sets it): stacks, networks, command lines, services, frameworks, dependencies, links, the link network check, and the entry check. It gathers the `ConfigProblem`s of all of them and returns them together as `LayerError::Config`; then no layer is built | Indexer |
| WY3 | Every node but the workspace node gets exactly one `Contains` edge, from the parent the containment table of [graph-validation](../graph-model/graph-validation.md#containment-tree-rules) gives it, with the provenance [provenance-and-resolution](../graph-model/provenance-and-resolution.md) gives a `Contains` edge: the child's | Indexer |
| WY4 | Each `LayerWarning` becomes one `Warning` with the same code and message, whose subject is the id of the node its `Subject` names | Indexer |
| WY5 | Each configured project gets one checkout, from `project_checkout` ([WG6](./project-checkouts.md#rules)). A project with no entry in `checkouts` gets `head: None` | Indexer |
| WY6 | Warnings are listed in the order the resolvers raised them, the resolvers in the order of WY2. Decided by the drafter (no source sets it) | Indexer |
| WY7 | The layer builds each `Service` and `ExternalService` node's `ServiceData` with `ServiceData::new(hosts, aliases)`, with the `container_name` as `hosts` and the aliases per network ([WN8](./networks.md#rules)). It maps each network key of the compose reader's `aliases` to that network node's qualified name: the real name, or the key for a nameless network ([WN6](./networks.md#rules)). `HostIndex::build` ([WN9](./networks.md#host-names)) runs after the layer is in the graph and before code-indexing stages 2d and 2f; the layer builds no `HostIndex` | Indexer |

## Behaviour

**Acme Shop.** The Acme inputs give these counts, as [graph-validation](../graph-model/graph-validation.md#the-acme-shop-graph) has them:

| Nodes | Count | | Edges | Count |
|---|---|---|---|---|
| `Workspace` | 1 | | `Contains` | 26 |
| `Project` | 4 | | `DependsOn` | 2 |
| `Binary` | 5 | | `Uses` | 4 |
| `File` | 5 | | `EntryPoint` | 5 |
| `Stack` | 3 | | `Runs` | 4 |
| `Service` | 4 | | `BuiltFrom` | 0 |
| `ExternalService` | 2 | | `Joins` | 8 |
| `Network` | 2 | | `ConnectsTo` | 3 |
| `Topic` | 1 | | `Publishes` | 1 |
| `Queue` | 0 | | `Subscribes` | 1 |
| **Total** | **27** | | **Total** | **54** |

The 26 `Contains` edges: the workspace to the four projects (`Declared`), the three stacks (`Compose`, `Compose`, `Declared`) and the two networks (`Compose` for `acme-backbone`, `Declared` for `billing-api_default`); each project to its binaries (`Declared`) and entry files (`TreeSitter`, the reader of a `Source` child); `acme-infra` to `kafka` and `postgres`, and each other stack to its two services (`Compose`); `kafka` to the topic (`Declared`) (WY3).

One warning: `StackNamedAfterFolder` about Stack `billing-api`, with the message `stack "billing-api" takes its name from the folder of "../billing-api/docker-compose.yml", and a link of project "web-app" names it: add a name to that file or to the configuration` ([WS6](./stacks.md#rules)). Four checkouts, one per project. Five file records with `GrammarUnavailable` ([WP5](./projects-and-binaries.md#rules)).

**Problems are gathered.** Inputs where ledger's `consumer` entry is missing and web-app's link names a service that does not exist give one `LayerError::Config` holding a `CF19` and a `CF18` problem (WY2).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A configuration rule that needs the files is broken | `LayerError::Config(Vec<ConfigProblem>)` | `n/a` |
| A domain constructor refuses a value | `LayerError::Domain(DomainError)` | `n/a` |

| Error | Text |
|---|---|
| `LayerError::Config(problems)` | each problem's text, `<field>: <message> (<rule id>)`, one per line, in the order the resolvers raised them (WY2), joined by `\n` |
| `LayerError::Domain(error)` | the text of the `DomainError`, such as `rule A1: <message>` |

Every warning message a resolver gives is a non-empty template of its owning feature, so `Warning::new` ([A1](../graph-model/warnings-and-checkouts.md#rules)) never refuses one.
## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `acme_layer_has_the_expected_counts` | Unit | The node and edge counts of the table: 27 nodes, 54 edges |
| `acme_layer_equals_the_fixture` | Unit | The same node ids and edges as `fixtures::acme_workspace_layer()` |
| `acme_layer_is_valid` | Unit | `Graph::validate` on the layer returns nothing |
| `acme_layer_has_one_warning` | Unit | Exactly one warning, `StackNamedAfterFolder`, whose subject is Stack `billing-api` (`1611c6866d41bd23`) |
| `rule_wy1_layer_is_stable` | Unit | Two builds from equal inputs give equal layers |
| `rule_wy2_problems_are_gathered` | Unit | A missing entry and an unknown link service give one `LayerError::Config` with `Cf19` and `Cf18`, whose text is exactly the two problem lines in resolver order joined by `\n`: the `CF18` line, then the `CF19` line |
| `layer_error_text` | Unit | `LayerError::Config` of the problems `projects[3].links[0].service: no service named "redis" in any stack (CF18)` and `projects[2].binaries[1].entry: entry file "src/ledger/missing.py" does not exist in project "ledger-api" (CF19)` prints exactly those two lines, joined by `\n`, in the order the resolvers raised them |
| `rule_wy3_contains_edges` | Unit | 26 `Contains` edges for Acme, with the provenances listed above |
| `rule_wy4_warning_subject_is_a_node_id` | Unit | Without ledger's network entry, the `NetworkNameUnknown` subject is the id of the `Network` node `backbone` in scope `Stack(ledger)` |
| `rule_wy5_checkouts_are_one_per_project` | Unit | Four checkouts; a project missing from `checkouts` has `head: None` |
| `rule_wy7_hosts_are_on_service_nodes` | Unit | A service with `container_name: ledger-db` and alias `db` on `backbone` (real name `acme-backbone`) gives a `Service` node whose `hosts` is `[ledger-db]` and `aliases` is `{acme-backbone: [db]}`; on a nameless network the key is its key; a service with neither gives `[]` and `{}` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The code layer | `code-indexing` | This module parses no code |

## Open questions

| Question | Blocks |
|---|---|
| The order of nodes, edges and records in the layer, beyond being the same for equal inputs | WY1 |
| The resolver order of WY2 and the warning order of WY6 were decided by the drafter. Confirm them, or set another order | WY2, WY6 |
