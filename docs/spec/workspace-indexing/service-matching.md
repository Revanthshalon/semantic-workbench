# Feature: Service matching

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `W6`, `W16` (the binary from the command line)
Depends on: [stacks](./stacks.md), [service-command-line](./service-command-line.md)

## Objective

Project, binary and service are three things: billing's `api` and `worker` services are built from one project and one Dockerfile, and run different binaries. This feature decides, for each compose service, which project and binary it is, or that it is an external service such as a database or a broker. It reads that from the configuration's mapping when there is one, else from the build context and target, else from the command line the service runs. When it is done, Acme Shop's four built services each run their binary, `kafka` and `postgres` are external services, and no `services` mapping is needed for that.

## Interface

```rust
// src/use_cases/index/services.rs

/// What a compose service is.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum ServiceRole {
    /// Runs this binary. `from`: `Declared`, `Compose` or `Dockerfile`.
    Runs { project: ProjectId, binary: Name, from: Provenance },
    /// Is built from this project; the binary is unknown. `from`: `Declared` or `Compose`.
    BuiltFrom { project: ProjectId, from: Provenance },
    /// A stock image with no project.
    External,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ResolvedService {
    pub stack: ComposeName,
    pub name: Name,
    pub role: ServiceRole,
    pub location: ComposeLocation,
    /// The keys of the networks it joins.
    pub networks: Vec<String>,
    pub command_line: Option<CommandLine>,
    pub program: Option<Program>,
}

/// `command_lines` holds each built service's command line from `resolve_command_line`.
/// `manifests` gives each project's scripts, for `program`.
pub fn match_services(
    config: &Config,
    project_dirs: &BTreeMap<ProjectId, PathBuf>,
    stacks: &[ResolvedStack],
    command_lines: &BTreeMap<(ComposeName, Name), CommandLine>,
    manifests: &BTreeMap<ProjectId, Manifest>,
) -> Result<Vec<ResolvedService>, Vec<ConfigProblem>>;
```

A configuration `services` mapping is defined in [stacks of configuration](../configuration/stacks.md): on a shared stack it names a `project` and optionally a `binary`; on a project's own stack only a `binary`, the project being implied. An entry's module path is computed by `module_path` of [python-parser](../code-indexing/python-parser.md): `src/billing/worker.py` gives `billing.worker`.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WV1 | A service with a `services` mapping takes the mapping's project, or the stack's owner on a project's own stack, and the mapping's binary when it names one: `Runs` with `Declared` | Indexer |
| WV2 | A service with no mapping and a build context takes the project whose folder is the build context, resolved from the folder of the stack's first compose file. The project then `Uses` the stack ([WS7](./stacks.md)) | Indexer |
| WV3 | When the mapping names no binary, a binary of the service's project whose name equals the service's build target is the one it runs: `Runs` with `Compose` | Indexer |
| WV4 | When neither the mapping nor the build target names a binary, the service runs the binary of its project whose entry its program runs, with the provenance of its command line: `Module(m)` matches an entry whose module path is `m` or `m.__main__`; `File(p)` and `AppFile(p)` an entry equal to `p`; `Script` the module before the `:` of its target, as `Module`; `App { module, .. }` an entry whose module path is `module` | Indexer |
| WV5 | A service whose project is known and whose binary is not is `BuiltFrom` the project: with `Declared` when the mapping named the project, else `Compose` | Indexer |
| WV6 | A service with no build context and no mapping is `External` | Indexer |
| WV7 | A service with no mapping whose build context holds `${` cannot be matched. It gives a `ConfigProblem` with `ConfigRule::Cf26` that names the service and says to map it under `services` | Indexer |
| WV8 | A service gives a `Service` node, and an external service an `ExternalService` node: `Parsed` from its location with `ParsedFrom::Compose`, in its stack's `Stack` scope, with its compose name as name and qualified name | Indexer |
| WV9 | `Runs` gives a `Runs` edge from the service to the binary, and `BuiltFrom` a `BuiltFrom` edge from the service to the project, each with the role's provenance | Indexer |
| CF14 | Every key under a stack's `services` in the configuration is a service in that stack's files. A key that is not gives a `ConfigProblem` with `ConfigRule::Cf14` | Indexer |
| CF16 | When a shared stack gives `projects`, a service mapped to a project in it has that project in the list. One that does not gives a `ConfigProblem` with `ConfigRule::Cf16` | Indexer |
| E10 | A `Runs` edge leads to a binary of the project whose folder the service is built from. Service matching is where the build context is known, so it only ever gives `Runs { project, binary }` with the binary taken from `project`'s own binaries (WV1, WV3, WV4). `Graph::validate` cannot check it, since `ServiceData` holds no build context. Its id is in `RuleId` ([errors-and-rule-ids](../graph-model/errors-and-rule-ids.md)) | Indexer |

CF14 and CF16 are the configuration guide's rules 14 and 16, checked here because they need the compose files. CF26, the rule of WV7, has no number in the guide; [configuration](../configuration/README.md#rule-ids) defines it and this feature owns it. The tests of WV8 and WV9 run through `build_workspace_layer` ([workspace-layer](./workspace-layer.md)). [E8](../graph-model/graph-validation.md#edge-rules) holds for what this feature gives. E10 is owned here, and its test runs through `match_services`.

## Behaviour

**Acme Shop.** No stack has a `services` mapping.

| Service | Build context | Target | Program | Role | Id |
|---|---|---|---|---|---|
| `kafka` of `acme-infra` | none | none | none | `External` (WV6) | `29745d83abaa2655` |
| `postgres` of `acme-infra` | none | none | none | `External` (WV6) | `a5826a9c895313f1` |
| `api` of `billing-api` | `../billing-api` | `api` | `App { module: "billing.api", .. }` | `Runs` `billing-api`/`api`, `Compose` (WV3) | `f91e251be7cc4b6a` |
| `worker` of `billing-api` | `../billing-api` | `worker` | `Module("billing.worker")` | `Runs` `billing-api`/`worker`, `Compose` (WV3) | `bd65c290ef9f60b5` |
| `api` of `ledger` | `../ledger-api` | none | `App { module: "ledger.api", .. }` | `Runs` `ledger-api`/`api`, `Dockerfile`: `src/ledger/api.py` has module path `ledger.api` (WV4) | `af8ef51373781ac5` |
| `consumer` of `ledger` | `../ledger-api` | none | `Module("ledger.consumer")` | `Runs` `ledger-api`/`consumer`, `Compose`: `src/ledger/consumer.py` (WV4) | `0b3ed4ec3d33c781` |

Each is parsed from its compose entry: `kafka` from `docker-compose.yml` 3:2 to 3:59, billing's `api` from `../billing-api/docker-compose.yml` 2:2 to 2:78, ledger's `consumer` from `../ledger-api/docker-compose.yml` 3:2 to 3:84 (WV8). The two `api` services have different ids because their stacks differ. Four `Runs` edges, no `BuiltFrom`.

**A mapping.** `services: {billing: {project: billing-api, binary: api}}` on a shared stack gives `Runs` with `Declared`, whatever the target and command line say (WV1).

**A project only.** A service built from `../billing-api` with target `debug`, no binary named `debug`, and a command line that runs no binary's entry, is `BuiltFrom` `billing-api` with `Compose` (WV5).

**A variable context.** `build: ${SRC}/api` with no mapping gives one `ConfigProblem` with `ConfigRule::Cf26`, naming the service (WV7). With a mapping, the mapping is used.

**Wrong keys.** A mapping key `billing` in a stack whose files have no service `billing` breaks CF14. A shared-stack mapping to `web-app` when the stack's `projects` are `[billing-api, ledger-api]` breaks CF16. A shared stack with no `projects` is not checked.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A configuration `services` key that the stack's files do not name | `ConfigProblem { rule: ConfigRule::Cf14, .. }`, text below | `n/a` |
| A shared-stack mapping to a project not in the stack's `projects` | `ConfigProblem { rule: ConfigRule::Cf16, .. }`, text below | `n/a` |
| A build context with a variable and no mapping | `ConfigProblem { rule: ConfigRule::Cf26, .. }`, text below | `n/a` |

A problem prints as `<field>: <message> (<rule id>)`. `<stack field>` is `compose[<i>]` for a shared stack and `projects[<i>].compose` for a project's own stack ([README](./README.md#configuration-problems)).

| Rule | Field | Message |
|---|---|---|
| CF14 | `<stack field>.services.<key>` | `no service named "<key>" in the compose files of stack "<stack>"` |
| CF16 | `<stack field>.services.<service>.project` | `service "<service>" is mapped to project "<project>", which is not in the "projects" of stack "<stack>": add it to "projects"` |
| CF26 (WV7) | `<stack field>.services` | `service "<service>" has the build context "<context>", which holds a variable: map it under "services"` |

For example, with `acme-infra` as `compose[0]`: `compose[0].services.billing: no service named "billing" in the compose files of stack "acme-infra" (CF14)`, `compose[0].services.postgres.project: service "postgres" is mapped to project "web-app", which is not in the "projects" of stack "acme-infra": add it to "projects" (CF16)`, and for `build: ${SRC}/api` on a service `api`, `compose[0].services: service "api" has the build context "${SRC}/api", which holds a variable: map it under "services" (CF26)`.
## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_wv1_mapping_wins` | Unit | A mapping gives `Runs` with `Declared`, against a build target that names another binary |
| `rule_wv3_billing_services_run_their_binaries_from_compose` | Unit | Both are `Runs` with `Compose` |
| `rule_wv4_ledger_services_run_their_binaries_from_their_command_lines` | Unit | `api` runs `api` with `Dockerfile`, from the `CMD` of ledger's Dockerfile, and `consumer` runs `consumer` with `Compose`, from its compose command. The configuration maps neither |
| `rule_wv4_module_matches_a_package_main` | Unit | `python -m tool` matches an entry `src/tool/__main__.py` |
| `rule_e10_runs_leads_to_own_project_binary` | Unit | With `billing-api` (binaries `api` and `worker`) and `ledger-api` (binaries `api` and `consumer`), `match_services` on billing's `api` service, built from `../billing-api` with target `api`, gives `Runs { project: billing-api, binary: api }`, never `ledger-api`'s `api`, although both projects have a binary named `api`. No `Runs` role names a binary that is not of its `project` |
| `rule_wv5_no_binary_gives_built_from` | Unit | `BuiltFrom` with `Compose`; with a project-only mapping, `BuiltFrom` with `Declared` |
| `rule_wv6_kafka_and_postgres_are_external` | Unit | `External` |
| `rule_wv7_build_context_with_a_variable_needs_a_mapping` | Unit | One problem, `ConfigRule::Cf26`, printing exactly `compose[0].services: service "api" has the build context "${SRC}/api", which holds a variable: map it under "services" (CF26)` |
| `rule_wv8_service_nodes` | Unit | Through `build_workspace_layer`: the six service and external service nodes with the ids and spans above |
| `rule_wv9_runs_edges` | Unit | Through `build_workspace_layer`: four `Runs` edges, with `Compose`, `Compose`, `Dockerfile` and `Compose` for billing `api`, billing `worker`, ledger `api` and ledger `consumer`; no `BuiltFrom` |
| `rule_cf14_unknown_service_key` | Unit | One problem, `ConfigRule::Cf14`, printing exactly `compose[0].services.billing: no service named "billing" in the compose files of stack "acme-infra" (CF14)` |
| `rule_cf16_project_not_in_the_stack` | Unit | One problem, `ConfigRule::Cf16`, printing exactly `compose[0].services.postgres.project: service "postgres" is mapped to project "web-app", which is not in the "projects" of stack "acme-infra": add it to "projects" (CF16)` |
| `rule_cf16_checked_when_projects_given` | Unit | A mapped project missing from a given `projects` is a `ConfigProblem` `Cf16` |
| `rule_cf16_skipped_without_projects` | Unit | A shared stack with no `projects` and a mapping gives no problem |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Services that run outside any compose file | Later | The current assumption is that the compose files describe everything that runs |

## Open questions

| Question | Blocks |
|---|---|
| A build context that is the folder of no listed project, with no mapping: an external service, or a problem? | WV2 |
| Two binaries of one project whose entries both match the program | WV4 |
| Does `File(p)` compare `p` with the entry as written, given that a command line's path is inside the image, under its `WORKDIR`? | WV4 |
