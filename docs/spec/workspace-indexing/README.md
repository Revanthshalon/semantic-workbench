# Module: Workspace indexing: R1

Status: draft
Module id: `workspace-indexing`
Capabilities: `W1` to `W9`, `W13`, `W16`, `W17`, the scripts and command words of `W15`, `G10` (reading checkouts), `C14` and the decision part of `I16`
Depends on: `configuration`, `storage`
Consolidates: [example-workspace.md](../../example-workspace.md), [capability map §W](../../capability-map.md#w-workspace-indexing), [configuration-guide.md](../../configuration-guide.md) rules 14 to 19 and the fields the indexer reads, [python-parsing.md](../../python-parsing.md) sections "The command a service runs" and "How a binary's framework is decided", [graph-model.md](../../graph-model.md) decisions 4, 5 and 9, ADRs [0004](../../adrs/0004-runtime-links-are-declared-by-hand.md), [0015](../../adrs/0015-a-binarys-framework-is-decided-before-parsing.md), [0020](../../adrs/0020-commands-are-nodes-and-services-invoke-them.md) (scripts), [0021](../../adrs/0021-dockerfiles-are-read-for-the-command-a-service-runs.md), and [`examples/acme-shop/workspace.py`](../../../examples/acme-shop/workspace.py), the reference output

## Objective

This module turns the configuration, each project's `pyproject.toml`, the compose files, the Dockerfiles and each project's `.git` folder into the workspace layer of the graph. That layer holds the workspace, its projects, binaries and their entry files, stacks, services, external services, networks, topics and queues, and how they connect. An AI tool that sees one repository at a time cannot tell that billing's worker publishes to a topic that ledger's consumer reads, or which binary a compose service runs. The workspace layer records these facts, and every edge says whether it was read from a file or declared by hand. The module also decides each binary's framework before any code is parsed, and works out the command line each built service runs. It parses no source code, except for one probe of each binary's entry file. When the module is done, `workbench index` on the Acme Shop fixture writes exactly the 27 nodes and 54 edges of `examples/acme-shop/out/workspace.json`, with its one warning and four checkouts, and the layer passes `Graph::validate`.

## Features

| Feature | Covers | Rules | Depends on |
|---|---|---|---|
| [pyproject-manifest](./pyproject-manifest.md) | Reading `pyproject.toml` for uv and poetry: local paths and their scope, scripts, import names, `ManifestError` | WM1 to WM7 | none |
| [local-dependencies](./local-dependencies.md) | Discovered and declared local dependencies merged into `DependsOn` edges; `DependencyPathNotAProject` | WD1 to WD5 | pyproject-manifest |
| [compose-files](./compose-files.md) | Finding a project's compose files, reading and merging a stack's files: services, build contexts, commands, networks, entry spans | WC1 to WC18 | none |
| [dockerfiles](./dockerfiles.md) | Reading a Dockerfile's stages, `FROM`, `ARG`, `ENV`, `ENTRYPOINT` and `CMD` | WF1 to WF7 | none |
| [service-command-line](./service-command-line.md) | The command line a built service runs, by Docker's rules, its source, the program it names and its command words; `DockerfileUnreadable`, `ProgramUnknown` | WE1 to WE14 | compose-files, dockerfiles, pyproject-manifest |
| [stacks](./stacks.md) | Which stacks exist, their Compose names and origins, `Uses` edges; `StackNamedAfterFolder`, `SharedStackUnused`, `ComposeValueIgnored` | WS1 to WS9 | compose-files |
| [networks](./networks.md) | Each network's real name, its node, scope and origin, `Joins` edges; `NetworkNameUnknown`; `CF15` | WN1 to WN9, CF15 | stacks |
| [service-matching](./service-matching.md) | Which project and binary each service is: `Runs`, `BuiltFrom` or an external service; `E10`, `CF14`, `CF16` | WV1 to WV9, E10, CF14, CF16 | stacks, service-command-line |
| [binary-frameworks](./binary-frameworks.md) | The framework-probe port, each binary's framework and app; `FrameworkMismatch`, `EntryCommandMismatch` | WB1 to WB8 | service-matching |
| [projects-and-binaries](./projects-and-binaries.md) | The workspace, project and binary nodes, each entry file's node and record, `EntryPoint`; `CF17`, `CF19` | WP1 to WP7, CF17, CF19 | binary-frameworks, compose-files |
| [links](./links.md) | Declared links as `ConnectsTo`, `Publishes` and `Subscribes`, and the topic and queue nodes; `CF18` | WK1 to WK5, CF18 | stacks, service-matching |
| [link-network-check](./link-network-check.md) | Checking links against networks; `LinkWithoutSharedNetwork` | WK6 to WK8 | links, networks |
| [project-checkouts](./project-checkouts.md) | The `Git` port and reading each project's branch and commit from `.git` | WG1 to WG6 | none |
| [workspace-layer](./workspace-layer.md) | Building the whole layer from what the readers give, with no disk access; the Acme Shop layer | WY1 to WY7 | every feature above |
| [index-workspace-layer](./index-workspace-layer.md) | The `Files` port, and `IndexWorkspace::run` from configuration to a writer it is given, for the workspace layer | WX1 to WX9 | workspace-layer, project-checkouts |

## Shared decisions

These hold for every feature of the module. A feature repeats none of them.

### How the module is cut

Three kinds of code, each tested on its own:

1. **Readers** turn the text of one file into plain values: `read_pyproject`, `read_compose`, `read_dockerfile`, and `DiskGit` for `.git`. A reader reads no other file and knows nothing about the configuration. Each is tested with text written in the test.
2. **Resolvers** take the configuration and what the readers gave, and decide: stack names, networks, which binary a service runs, a binary's framework, links. They do no input or output, so each is tested with values alone. A resolver returns plain values and `LayerWarning`s, or `ConfigProblem`s.
3. **The builder** ([workspace-layer](./workspace-layer.md)) turns the resolved values into `Node`s, `Edge`s, file records and `Warning`s, through the constructors of [building-nodes](../graph-model/building-nodes.md) and [building-edges](../graph-model/building-edges.md). The use case ([index-workspace-layer](./index-workspace-layer.md)) reads the files, runs the readers, resolvers and builder, runs `Graph::validate`, and writes.

A feature that owns a rule about which node or edge a resolved value becomes names that rule's tests. Those tests run through `build_workspace_layer` and pass once [workspace-layer](./workspace-layer.md) is done.

### Warnings before they have a subject

A `Warning`'s subject is a `NodeId` ([warnings-and-checkouts](../graph-model/warnings-and-checkouts.md)), and only node constructors compute ids. A resolver therefore names its subject by what the node will be, and the builder turns it into the node's id:

```rust
// src/use_cases/index/warning.rs
/// A warning raised before the nodes exist. The builder turns `subject` into a `NodeId`.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct LayerWarning { pub code: WarningCode, pub subject: Subject, pub message: String }

/// The node a warning is about, named by what identifies it in the configuration and the files.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum Subject {
    Project(ProjectId),
    Binary { project: ProjectId, binary: Name },
    Stack(ComposeName),
    Service { stack: ComposeName, service: Name },
    Network { stack: ComposeName, key: String },   // the network as named in that stack's files
}
```

This module raises ten warning codes: `DependencyPathNotAProject`, `DockerfileUnreadable`, `ProgramUnknown`, `ComposeValueIgnored`, `StackNamedAfterFolder`, `SharedStackUnused`, `NetworkNameUnknown`, `FrameworkMismatch`, `EntryCommandMismatch` and `LinkWithoutSharedNetwork` (defined in [warnings-and-checkouts](../graph-model/warnings-and-checkouts.md)). The other five codes of `WarningCode` are raised by `code-indexing`. `DockerfileUnreadable` is only for a Dockerfile that is missing or not UTF-8; no program found is `ProgramUnknown`.

### The order of stacks

Wherever the module goes through stacks one by one, it takes them in **stack order**: the shared stacks in the order of the top-level `compose` list, then each project's own stack in the order of `projects`. In Acme Shop: `acme-infra`, `billing-api`, `ledger`. Stack order decides which compose entry a network shared by several stacks is parsed from ([WN5](./networks.md#rules)).

### Paths

A compose file or Dockerfile path stored in a node's origin is a `RelPath` from the workspace root, so it may start with `..`: billing's compose file is `../billing-api/docker-compose.yml`. A binary's entry is a `RelPath` from its project. A path in a manifest or compose file is resolved from the folder of the file that holds it.

### Configuration problems

`CF14` to `CF19` and `CF26` are rules of the configuration guide that need files on disk, and `CF11` has two halves ([WS4](./stacks.md#rules)) that do too. This module checks them during `index`, and reports each as a `ConfigProblem { rule, field, message }` with the `ConfigRule` of [config-errors](../configuration/config-errors.md). `check` does not report them. A broken one stops the index before anything is written. A warning never stops it.

A problem prints as `<field>: <message> (<rule id>)`. A `field` is a path into the configuration, with list indexes from `0`: `projects[<i>]` and `compose[<i>]`. `<stack field>`, used by the features below, is `compose[<i>]` for a shared stack and `projects[<i>].compose` for a project's own stack.

### Message texts

Every error, warning and problem of this module has an exact template in a table in the Errors section of the feature that owns it, with `<name>` for each placeholder: [compose-files](./compose-files.md#errors), [pyproject-manifest](./pyproject-manifest.md#errors), [service-command-line](./service-command-line.md#errors), [stacks](./stacks.md#errors), [networks](./networks.md#errors), [service-matching](./service-matching.md#errors), [binary-frameworks](./binary-frameworks.md#errors), [projects-and-binaries](./projects-and-binaries.md#errors), [links](./links.md#errors), [link-network-check](./link-network-check.md#errors), [local-dependencies](./local-dependencies.md#errors), [workspace-layer](./workspace-layer.md#errors) and [index-workspace-layer](./index-workspace-layer.md#errors). The style is: a lower-case first word, no final period, names of things in double quotes, and a hint after a colon where one helps. A warning prints as `warning: <message>`, plus ` (<subject location>)` when it has a subject. A test asserts the full string.

### Ports

| Port | Defined in | Real adapter | Implemented by |
|---|---|---|---|
| `Files` | [index-workspace-layer](./index-workspace-layer.md) | `DiskFiles`, in `src/adapters/driven/fs/files.rs` | this module, except `walk`, which [file-walk](../code-indexing/file-walk.md) implements |
| `Git` | [project-checkouts](./project-checkouts.md) | `DiskGit`, in `src/adapters/driven/fs/git.rs` | this module |
| `ProbeFramework` | [binary-frameworks](./binary-frameworks.md) | The Python parser | [framework-probe](../code-indexing/framework-probe.md). This module's tests use a stub |

### Decisions this module holds

| Point | Decision |
|---|---|
| Nothing is run | Docker and `git` are never called. Compose files, Dockerfiles and `.git` are only read. Why: an index must stay fast and offline (X7), and must not depend on what is installed |
| The configuration's facts win | A mapping, a `name`, a network entry or a `framework` in the configuration always wins over what a file says. Why: the configuration exists to fill what files cannot say, or say wrongly (ADR 0004) |
| A Dockerfile is read for one thing | The command line a service runs. Only `FROM`, `ARG`, `ENV`, `ENTRYPOINT` and `CMD` are read. Why: the graph uses nothing else (ADR 0021) |
| The framework is decided here | Before any code is parsed, from the configuration, then a service's command line, then a probe of the entry file. Why: resolution needs the app to be known (ADR 0015) |
| Commands are not matched here | This module works out each service's command line and its command words. Matching them to `Command` nodes as `Invokes` edges belongs to [command-matching](../code-indexing/command-matching.md), because commands exist only after the code is parsed (ADR 0020) |
| Every entry file has a record | The workspace layer gives each binary's entry file a `File` node and a file record with `GrammarUnavailable`. `code-indexing` replaces both when it parses the file. The nodes and records belong to the workspace layer, in `WorkspaceLayer::files`. Why: `EntryPoint` needs a target, and F1 needs a record for every `File` node. `web-app`'s `main.ts` keeps its record in Release 1 |
| A network shared by several stacks | One `Network` node per known real name, parsed from the first compose entry in stack order that states the name. Why: one node lets one walk cross stacks. Taking the first in stack order gives the ids of the reference output |

### Tech stack

| Crate | Why |
|---|---|
| `toml` | Reading `pyproject.toml`. Added when first needed ([GR20](../ground-rules/README.md#shared-decisions)) |
| `saphyr` (`0.4`) | Reading compose files as `MarkedYaml`, which gives the span of every node. `config.yml` is read by `serde-saphyr` in `configuration` |
| `serde` with `derive` | Reading TOML into structs |

No other crate. The Dockerfile reader and `.git` reader are written by hand: each reads a handful of line forms.

### Commands

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
```

```bash
cargo test --locked index::          # this module's resolvers, builder and use case
cargo test --locked parse::          # the readers
python3 -I examples/acme-shop/workspace.py   # the reference output: "ok: 27 nodes, 54 edges; ..."
```

### Project structure

| Path | Holds |
|---|---|
| `src/ports/outbound/files.rs` | `Files`, `FileStat`, `FilesError` |
| `src/ports/outbound/git.rs` | `Git`, `Checkout` |
| `src/ports/outbound/probe.rs` | `ProbeFramework` |
| `src/adapters/driven/fs/files.rs` | `DiskFiles` |
| `src/adapters/driven/fs/git.rs` | `DiskGit` |
| `src/adapters/driven/parse/manifest/pyproject.rs` | `read_pyproject`, `Manifest`, `ManifestError` |
| `src/adapters/driven/parse/compose.rs` | `read_compose`, `discover_compose_files`, `ComposeStack` |
| `src/adapters/driven/parse/dockerfile.rs` | `read_dockerfile`, `Dockerfile` |
| `src/use_cases/index/warning.rs` | `LayerWarning`, `Subject` |
| `src/use_cases/index/command_line.rs` | `command_line`, `CommandLine`, `ProgramCall` |
| `src/use_cases/index/dependencies.rs` | `resolve_dependencies` |
| `src/use_cases/index/stacks.rs` | `resolve_stacks` |
| `src/use_cases/index/networks.rs` | `resolve_networks` |
| `src/use_cases/index/services.rs` | `match_services` |
| `src/use_cases/index/frameworks.rs` | `decide_frameworks` |
| `src/use_cases/index/links.rs` | `resolve_links`, `check_link_networks` |
| `src/use_cases/index/workspace_layer.rs` | `build_workspace_layer` |
| `src/use_cases/index/mod.rs` | `IndexWorkspace` |
| `tests/fixtures/acme/` | The Acme Shop workspace as files, laid out as in [example-workspace.md](../../example-workspace.md#the-application): `workspace/.workbench/config.yml`, the three compose files, the two Dockerfiles, a `pyproject.toml` in each Python project and the source of `examples/acme-shop/src/`, whose nodes and spans are those of `examples/acme-shop/site/graph.json` |

### Code style

The ground rules apply ([ground-rules](../ground-rules/README.md#shared-decisions)). A reader returns a `Result` and never panics on bad input. A resolver takes references and returns owned values. A test that checks a configuration problem asserts its `ConfigRule`:

```rust
#[test]
fn rule_cf19_missing_entry() {
    let problems = build_with_missing_entry("ledger-api", "consumer");
    assert_eq!(problems.len(), 1);
    assert_eq!(problems[0].rule, ConfigRule::Cf19);
}
```

### Testing strategy

- **Readers:** unit tests on text written in the test. The Acme Shop tests read the text of the files under `tests/fixtures/acme/` (read only, from `CARGO_MANIFEST_DIR`), so the specs' examples and the fixture cannot drift apart.
- **Resolvers and builder:** unit tests on values. `fixtures::acme_config()` gives the validated Acme configuration, and the Acme files are passed as strings. No test of a resolver touches the disk.
- **Disk adapters:** unit tests in a temporary folder made with `tempfile`. A test that needs the Acme files on disk, and git repositories in its project folders, calls `fixtures::acme_checkout()` ([ground-rules](../ground-rules/README.md#testing-strategy)), which copies `tests/fixtures/acme/` to a temporary folder and runs `git init -b main`, `git add -A` and `git commit` in each project folder with author and committer `Acme Test <test@acme.invalid>` and date `2026-01-01T00:00:00Z`. `git` is a dev-time tool of the tests, not a crate.
- **Use case:** store tests on `MemoryStore` with a copy from `fixtures::acme_checkout()`. A test that breaks a file changes the copy, never `tests/fixtures/acme/`.
- **Acme Shop:** `build_workspace_layer` on the Acme inputs equals `fixtures::acme_workspace_layer()` of [graph-validation](../graph-model/graph-validation.md), node for node and edge for edge, and so the ids of `examples/acme-shop/site/graph.json`.

Each test names its level: **Unit**, **Store** or **Binary**, as the [ground rules](../ground-rules/README.md#testing-strategy) define them.

### Boundaries

- **Always:** build every node and edge through the domain constructors. Report a broken `CF14` to `CF19` as a `ConfigProblem` naming its rule. Keep readers free of the configuration, and resolvers free of input and output. Name every test that checks a rule after the rule's id.
- **Ask first:** reading another kind of file. Reading another Dockerfile instruction. Adding a warning code. Changing stack order.
- **Never:** running Docker, `git` or any other program. Fetching anything. Parsing source code beyond `ProbeFramework`. Creating a `Topic` or `Queue` from anything but a declared link. Building `Invokes` edges.

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Local dependencies from npm, pnpm, yarn and bun files (`W10`) | R2 | Release 1 reads Python manifests only. A TypeScript project's dependencies come from `dependencies.local` |
| Suggesting runtime links with an LLM (`W12`) | Later | Links are declared by hand (ADR 0004) |
| Matching producers and consumers to topics and queues (`W11`) | `code-indexing`, [message-matching](../code-indexing/message-matching.md) | It needs parsed code |
| Matching HTTP calls to routes (`W14`) | `code-indexing`, [http-call-matching](../code-indexing/http-call-matching.md) | It needs parsed code |
| `Invokes` edges and `CommandNotFound` (`W15` matching) | `code-indexing`, [command-matching](../code-indexing/command-matching.md) | Commands exist only after the code is parsed. This module supplies the command line, its words and the manifest scripts |
| The Python probe of an entry file, and `FrameworkAppNotFound` | `code-indexing`, [framework-probe](../code-indexing/framework-probe.md) | The probe reads Python. The app is looked up after the code is indexed |
| Following compose `include`, `extends` and profiles | Later | The file is read as written, and a log line names the key that was skipped |
| A runtime scope for local dependencies (`C11`) | Later | Not designed |
| External services that no compose file describes (`C12`) | Later | The current assumption is that the compose files describe everything that runs |
| Showing warnings and checkouts | `queries`, [status](../queries/status.md) | This module writes them; `status` reads them |

## Open questions

| Question | Blocks |
|---|---|
| `module_path` (drop a leading `src/`, drop `.py`, `/` to `.`, drop a trailing `.__init__`) is used here to match a command line to an entry, and passed to the probe. It is defined by `code-indexing`, which is built after this module. Should this module own it? | [service-matching](./service-matching.md), [binary-frameworks](./binary-frameworks.md) |
| Under `index --project <id>`, is the workspace layer still rebuilt in full? | [index-workspace-layer](./index-workspace-layer.md) |
| The text of every warning message except `StackNamedAfterFolder`'s, and of every `ConfigProblem` message this module raises | Each feature that raises one; listed there |
