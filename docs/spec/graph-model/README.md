# Module: Graph model: R1

Status: draft
Module id: `graph-model`
Capabilities: `G1` to `G12` (`G9` is deferred to Later)
Depends on: `ground-rules`
Consolidates: [domain-model.md](../../domain-model.md), [graph-model.md](../../graph-model.md), [capability map §G](../../capability-map.md#g-graph-model), [`examples/acme-shop/lib/ids.py`](../../../examples/acme-shop/lib/ids.py), ADRs [0002](../../adrs/0002-node-ids-are-computed-with-blake3.md), [0012](../../adrs/0012-node-kinds-carry-their-own-data.md), [0016](../../adrs/0016-framework-relationships-are-edges-of-their-own.md), [0017](../../adrs/0017-every-resolved-edge-records-its-rule.md), and the parts of ADRs [0003](../../adrs/0003-the-graph-changes-only-on-index.md), [0004](../../adrs/0004-runtime-links-are-declared-by-hand.md), [0006](../../adrs/0006-one-nodes-table-one-edges-table-typed-columns.md), [0014](../../adrs/0014-types-are-carried-only-when-every-caller-agrees.md), [0020](../../adrs/0020-commands-are-nodes-and-services-invoke-them.md) and [0021](../../adrs/0021-dockerfiles-are-read-for-the-command-a-service-runs.md) that touch node ids, node kinds, edges or provenance

## Objective

This module holds the types of the knowledge graph in `src/domain`, and the rules those types keep. Every other module builds, stores, walks or prints these types, so they are written first. An AI tool that works on one file at a time cannot see how a workspace fits together. The graph stores that as nodes and edges in one tree rooted at the workspace node, with cross-links a query can walk across projects. Ids are computed, so indexing twice updates nodes instead of duplicating them. Each kind holds its own data, so a kind can never carry another kind's fields. Every edge records where its facts came from, and every resolved edge records the rule that resolved it, so a reader can judge each step of a walk.

When this module is done, every Build rule refuses a broken value when it is built, every Graph rule is reported by `Graph::validate`, and the Acme Shop graph built through the constructors passes `validate` with the ids of `examples/acme-shop/site/graph.json`.

## Features

| Feature | Covers | Rules | Depends on |
|---|---|---|---|
| [errors-and-rule-ids](./errors-and-rule-ids.md) | `DomainError`, `ValueKind` and `RuleId`, the full list of rule ids | none | none |
| [names-and-paths](./names-and-paths.md) | `ProjectId`, `ComposeName`, `Name`, `QualifiedName`, `CommitId`, `RelPath` | N1 | errors-and-rule-ids |
| [positions-and-templates](./positions-and-templates.md) | `Line`, `Column`, `Span`, `Site`, `Template`, `TemplatePart` | none | errors-and-rule-ids, names-and-paths |
| [shared-enums](./shared-enums.md) | `HttpMethod`, `Language`, `DependencyManager` and their storage names | none | none |
| [node-identity](./node-identity.md) | `NodeId`, `ReferenceId`, the id byte encoding of nodes and references, the known values | N2, N5 | errors-and-rule-ids, names-and-paths, positions-and-templates, node-kinds, scope-and-origin, edge-kinds |
| [content-hash](./content-hash.md) | `ContentHash` | none | errors-and-rule-ids |
| [node-kinds](./node-kinds.md) | `NodeKind`, `NodeKindName`, the 33 frozen storage names, the code and workspace split | N8 | node-data |
| [scope-and-origin](./scope-and-origin.md) | `Scope`, `Origin`, `ParsedFrom`, the scope table | N3, N4 | names-and-paths, positions-and-templates, shared-enums, node-kinds |
| [node-data](./node-data.md) | The data each node kind holds, frameworks and roles, the language and role tables, qualified names | N9, N10, N11, N12 | names-and-paths, positions-and-templates, shared-enums |
| [building-nodes](./building-nodes.md) | `Node`, its input structs, `Node::parsed`, `declared`, `binary`, `workspace` and the getters | none | node-identity, node-kinds, scope-and-origin, node-data |
| [edge-kinds](./edge-kinds.md) | `EdgeKind`, `EdgeKindName`, edge data, `DependencyScope`, `Protocol`, the workspace and framework edge tables | E1, E2, E11 | errors-and-rule-ids, positions-and-templates, shared-enums, node-kinds |
| [provenance-and-resolution](./provenance-and-resolution.md) | `Provenance`, `Resolution`, the provenance table, storage names | E3, E4, E13 | errors-and-rule-ids, edge-kinds |
| [building-edges](./building-edges.md) | `Edge`, `EdgeInput`, `EdgeKey`, `Edge::new` and `Edge::restore` | none (defines the key of E6) | errors-and-rule-ids, positions-and-templates, node-identity, building-nodes, edge-kinds, provenance-and-resolution |
| [unresolved-references](./unresolved-references.md) | `UnresolvedReference`, `new`, `restore`, `flow_resolved` | R1, R2, R3, R4 | errors-and-rule-ids, names-and-paths, positions-and-templates, node-identity, edge-kinds |
| [file-records](./file-records.md) | `FileRecord`, `ParseStatus` | F1, F2, F3, F4 | names-and-paths, content-hash, shared-enums |
| [flow-records](./flow-records.md) | `CallSite`, `Argument`, `Slot`, `Shape`, `Accessor`, `CollectionKind`, `LiteralKind`, `Binding`, `Return` | C1, C2, C3, L1, L2, L3, B1, B2 | errors-and-rule-ids, names-and-paths, positions-and-templates, node-identity |
| [analysis-records](./analysis-records.md) | `InferredType`, `Root`, `Reach`, `RoutePath`, `Candidates`, `UnmatchedHttpCall`, `UnmatchedMessage`, `MessageDirection`, `MessagePayload` | Y1 to Y4, H1 to H3, U1 to U5, M1 to M3, G1 to G3, D1 to D3 | errors-and-rule-ids, node-identity, positions-and-templates, shared-enums |
| [warnings-and-checkouts](./warnings-and-checkouts.md) | `Warning`, `WarningCode`, `ProjectCheckout`, `Head` | A1, A2, A3, P1, P2, P3, P4 | errors-and-rule-ids, names-and-paths, node-identity |
| [graph-validation](./graph-validation.md) | `Graph`, `RuleViolation`, `validate`, the containment tree, the Acme Shop reference graph and its checks | N6, N7, E5 to E9, E12, T1 to T5 | errors-and-rule-ids, node-identity, node-kinds, scope-and-origin, node-data, building-nodes, edge-kinds, provenance-and-resolution, building-edges, unresolved-references, file-records, flow-records, analysis-records, warnings-and-checkouts |

## Shared decisions

These hold for every feature of the module. A feature repeats none of them.

### Where the types live

Everything here is public from `crate::domain`, unless it is marked `pub(crate)`. The types depend on nothing outside `src/domain`: no SQLite, no parser, no configuration loader. They do no input or output.

### The shape: one tree, many cross-links

The graph has one containment root, the `Workspace` node. Everything else hangs below it through `Contains` edges, so every node can be reached from the containment root and every node has exactly one parent.

```
Workspace
├── Project
│   ├── Binary
│   └── File
│       └── code nodes: Module, Class, Function, Route, ...
│           └── nested code nodes: Method, Field, Parameter, ...
├── Stack
│   ├── Service
│   ├── ExternalService
│   │   ├── Topic
│   │   └── Queue
│   └── Network          (only when its real name is unknown)
└── Network              (when its real name is known)
```

The tree says what exists and where it belongs. Every other edge kind is a cross-link between two nodes of the tree: a call, an import, a dependency, a runtime link. Cross-links are what a query walks.

### How the types are written

Each feature's tables say what each type holds. This says how a Rust type holds it, so that the compiler keeps as many rules as it can and a check keeps only the rest. A rule marked Type has no check and no test: a value that breaks it cannot be written.

Newtypes. Every value with a rule of its own is a newtype: a struct with one private field.

- **One way in.** A value read from text is built by `parse(&str) -> Result<Self, DomainError>`. A computed value has a named constructor, such as `ContentHash::of`. There is no public field, no `From<String>`, and no constructor that skips the rule.
- **The narrowest inner type.** `NodeId` and `ReferenceId` hold `[u8; 8]`, and `ContentHash` holds `[u8; 32]`. The hex text exists only in `Display` and `parse`. `Line` and `evidence` hold a `NonZeroU32`, so 0 cannot be held.
- **Read access, not conversion.** A text newtype offers `as_str(&self) -> &str` and `Display`. It does not implement `Deref<Target = str>`, because that would let every `&str` method treat a `RelPath` as plain text.
- **Derives.** Every newtype derives `Debug`, `Clone`, `PartialEq`, `Eq` and `Hash`. A newtype with a fixed-size inner value also derives `Copy`: `NodeId`, `ReferenceId`, `ContentHash`, `Line`, `Column`, `Span`. `PartialOrd` and `Ord` are derived only where the order means something: `Line`, `Column`, `Span`, `RelPath`.
- **Serde through the rule.** A text newtype that is read with serde uses `#[serde(try_from = "String", into = "String")]`, so reading one runs `parse`.
- **Serialize for results.** Every type that a query result or `--json` output holds derives `serde::Serialize`: `NodeId`, `ReferenceId`, `ContentHash`, `ProjectId`, `ComposeName`, `Name`, `QualifiedName`, `CommitId`, `RelPath`, `Line`, `Column`, `Span`, `Site`, `Template`, `Scope`, `Origin`, `Node`, `NodeKindName`, `Edge`, `EdgeKindName`, `Provenance`, `Resolution`, the data types of [node-data](./node-data.md), the shared enums, `FileRecord`, `ParseStatus`, `Root`, `RoutePath`, `InferredType`, `UnmatchedHttpCall`, `UnmatchedMessage`, `MessagePayload`, `Warning`, `WarningCode` and `ProjectCheckout`. The encoding is the one table in [json-output](../command-line/json-output.md#how-each-type-is-written), which follows `examples/acme-shop/SCHEMA.md`. A fieldless enum derives it with `#[serde(rename_all = "snake_case")]`, so a value is written as its `as_str`; `HttpMethod::WebSocket` is renamed `websocket`. A type whose JSON shape is not what the derive gives (`Scope`, `Origin`, `Span`, `Template`, `Root`, `Provenance`, `Node`, `Edge`) has a hand-written `Serialize` that writes that shape. Only `Serialize` is derived for these, except where the line above reads them. The test is `json_encoding_matches_reference_schema` in [graph-validation](./graph-validation.md#success-criteria).
- **No rule, no newtype.** A doc string, a signature, a decorator, a branch name or a note is a plain `String`.

Other types:

- A type that keeps a rule has private fields and a constructor that returns `Result<Self, DomainError>`. A type that keeps no rule has public fields and no constructor. Getters are added only where fields are private.
- Every public type derives `Debug`, `Clone`, `PartialEq` and `Eq`. A type is `Copy` only when it is a fixed size and holds no `String` or `Vec`.

Enums:

- **A variant holds its data.** When a value is one of several things, and each thing has its own fields, it is one enum whose variants hold those fields. It is never a tag beside an optional struct. `NodeKind`, `EdgeKind`, `Framework`, `Provenance`, `Scope`, `Origin`, `Shape`, `Root` and `ParseStatus` all follow this.
- **Kinds that share data share a type.** `NodeKind::Function(Callable)` and `NodeKind::Method(Callable)`. A kind without data is a unit variant: `NodeKind::Network`, `EdgeKind::Calls`.
- **A fieldless twin names a kind.** Code that needs a kind without its data, to filter, to hash into an id, to store or to look up a rule table, uses a fieldless enum beside the data enum: `NodeKindName`, `EdgeKindName`, `FrameworkName`. `fn name(&self)` maps one to the other in one `match`. The id hashes the name, never the data ([N2](./node-identity.md#rules)).
- **Absence is `Option`.** No enum has a `None` variant: it would shadow `Option::None`, and give two ways to say "nothing". A choice that is a real answer gets a name of its own, as `Framework::Vanilla` does for a binary decided to have no framework.
- **Matches are exhaustive.** No `match` in `src/domain` on these enums has a `_` arm, and none of them is `#[non_exhaustive]`. The crate is one binary, so a new kind should break every match that has to decide about it.
- **Flags stay `bool`** when each is an independent yes or no and every combination is valid, as `is_async`, `is_static`, `is_abstract`, `is_exported` and `type_only` are. A choice between two named things is an enum: `DependencyScope::Build` or `Dev`, never `is_dev`.
- **Large variants are boxed.** clippy's `large_enum_variant` is denied in this crate. A variant that trips it holds its data in a `Box`, such as `NodeKind::Function(Box<Callable>)`. Which variants need it is found by clippy, not decided here.

Building nodes and edges:

- **Private fields, read through methods.** `Node` and `Edge` have no public field and no setter. A changed node is a new node, since its id depends on its fields.
- **One input struct per constructor.** `Node::parsed`, `Node::declared` and `Node::binary` each take one struct of named fields, not a long list of arguments, so two fields of the same type cannot be swapped by mistake. `Node::parsed` also takes what read the node, a source file in a `Language` or a compose file, for N4 and N9. `Node::binary` takes its project's `Language`, for N9. Neither stores the language.
- **An edge is built from its ends.** `Edge::new` takes `&Node` for the source and the target, so it can check E1 and E2 against their kinds. A store that reads edges back uses `Edge::restore`, which takes the ids and skips E1: what a store holds passed `validate` before it was written. Only stores call `restore`.
- **A build error names its rule.** A value that breaks a rule gives `DomainError::Rule`, which carries the rule's `RuleId`, as `RuleViolation` does, so a test can check that the right rule refused the value. Text that does not have the form of its value type gives `DomainError::Malformed`, naming the type.

### Where rule tests run

A feature that owns a Build or Graph rule names the rule's tests, but some of those tests run through a later feature. The tests of node-identity, scope-and-origin and node-data run through the constructors of [building-nodes](./building-nodes.md). The tests of edge-kinds and provenance-and-resolution run through the constructors of [building-edges](./building-edges.md). The Graph-rule tests of the record features, and of E11 in edge-kinds, run through `Graph::validate` in [graph-validation](./graph-validation.md). They pass once that feature is done.

### How a rule is enforced

Enforced is one of Type, Build, Graph or Indexer. A Type rule has no check. A Build rule is checked by the constructor named in its feature's Interface. A Graph rule is checked by `Graph::validate`. An Indexer rule is kept by how the indexer runs; its id is defined in this module so that the indexing modules and their tests can name it.

### What the queries rely on

Each query works only if the model keeps certain rules.

| Query | Needs | Rules |
|---|---|---|
| `explore`, `node` | A file and a span on every code node, to read its source | N4, F2 |
| `callers`, `callees` | `Calls` and `Instantiates` edges with a site each | E5, E6 |
| `impact` | An unbroken path from a code node up to its file, its project and its binaries, and on through the runtime links | T2, T3, E8, E9 |
| `files` | One record per file, with its status | F1, F2 |
| `status` | The warnings of the last index, each with its code, and each project's checkout | A2, A3, P1, P4 |
| `search` | A name and a qualified name on every node | N1 |
| Every query that crosses projects | Ids that differ when only the scope differs | N2, N6 |
| `callers`, `callees`, with how each call was resolved | `resolved_by` on every resolved edge; a `Flow` edge always rests on an inferred type | E12, E13, Y1, Y2 |
| `node` on a parameter | At most one inferred type, with the number of call sites | Y1, Y2, Y3 |
| `node`'s `reached by`, `files --unreached` | Reach records for the last index only | H1, H2, H3 |
| `node` on a route, and `search` by full path | Route paths for the last index, from `Mounts` chains that end at an app | E11, N10, U1 to U4 |
| `node`'s `reached by`, without imports that never run | `type_only` on `Imports` | none: data of the kind |
| `impact --tests` | Reach from test files, `Injects` to fixtures, `Requests` from `TestClient` | E11, E13, H1 to H3 |
| `impact`'s API contract | Route paths, `Requests` edges into a route, `TypeOf` from fields, declared `http` links | E11, U1 to U4, E1 |
| `node`'s HTTP calls on a function | `Requests` edges and unmatched HTTP calls | E11, M1 to M3 |
| `impact`'s event contract | `Sends` and `Receives` edges, payloads, declared links | E11, E13, D1 to D3 |
| `impact` through commands, and `node` on a command | `Handles` from commands, `Invokes` from services | E1, E11, E13 |

### Decisions this module holds

| Point | Decision |
|---|---|
| The id is computed from scope, path, kind, qualified name and ordinal | Why: The same node gets the same id on every index, and edges can be built before storing. A database id would change on every index |
| No line number in the id | Why: Editing a line above a function would change its id |
| BLAKE3, 64 bits, 16 hex characters | Why: Short enough for an AI to read and repeat. 128 bits doubles the text for a negligible risk. One algorithm also hashes file content, faster than SHA-256 |
| The scope is part of the id | Why: Once a workspace has several projects, a file path is not unique, and services belong to no project |
| One graph for the whole workspace | Why: A link between two projects is an ordinary edge, and one walk can cross projects |
| Project, binary and service are three kinds | Why: Billing's `api` service listens for HTTP and `worker` does not, although both are built from one project and one Dockerfile |
| A node is parsed or declared | Why: A service, a network or a topic has no file |
| Data is part of the kind, for nodes and edges | Why: A flat set of optional fields allowed a service with `is_async` and a protected Python method. One data type per kind and language multiplies with each language |
| Language on the `Project` node and the file record, not on code nodes | Why: A code node's language is always its file's. A copy could only disagree |
| Framework relationships are three edge kinds of their own | Why: Each question about a route is one edge kind. `References` with a role could not link a route to its app |
| A route's full path is a record, computed in stage 2 | Why: The prefixes sit in other files, so a change to one would rewrite route nodes elsewhere. Computing it at query time would stop `search` finding it |
| Provenance stays coarse, and `resolved_by` records the rule | Why: A `Flow` provenance would mix "where the facts came from" with "which rule connected them". `Heuristic` would understate edges that are never wrong within what the workspace shows |
| Workspace edges have rules about what they connect | Why: A `Joins` edge from a function to a network is a bug |
| Topics, queues and links are never created from code | Why: A name in code can be a typo or another environment's topic. What the code shows is matched against what the configuration declares |
| Source code | The graph stores where a node is, not its source. A query reads the source from the file through the node's span, and marks a file that has changed since the last index |
| The containment root's name | The qualified name is always `workspace`, so the id is the same on every machine. The folder name is only the display name |
| A network whose real name is unknown | It has a `Stack` scope and sits below its stack, since the configuration treats it as private to the stack |
| `Uses` for a project's own stack | A project gets a `Uses` edge to its own stack as well as to each shared stack that lists it |
| A binary's entry file in a language that is not parsed yet | The file still gets a `File` node and a record with `GrammarUnavailable`, so `EntryPoint` has a target. `web-app` needs this in Release 1 |
| Lines and columns | Lines count from 1, columns from 0 |
| Edge identity | The data of a kind is not part of an edge's identity |
| `callers` on a class | `Instantiates` edges count as calls |
| The depth of `impact` | `--depth` limits the walk through the code only, 2 by default. The runtime links after it are always followed |
| The hash | BLAKE3 for ids and for file content. A node id is 64 bits, written as 16 hex characters |
| Warnings | A structured record: a code, an optional subject node and a message |
| The release a graph was built from | A checkout is kept for each project, not one for the workspace, so that the `operational-support` mode can check each project against its release branch |
| Node data | Part of the kind, as an edge's data is. A field a kind does not have cannot be set. In Rust, each `NodeKind` variant holds its data, so there is no separate data field |
| Rust types | Newtypes for every value with a rule, data held inside enum variants, a fieldless `...Name` enum where a kind is needed without its data, no `None` variants. Rules N1, N8, E4, L2, P3, U2 and Y3 are kept by the types, and part of N10 and C2 |
| A binary with no framework | `Framework::Vanilla`, stored as `vanilla`, not an absent value, so that the configuration's "not given" stays distinct from "decided: vanilla" |
| A plain binary's `framework_source` | `Entry`, the last source read, or `Declared` when the configuration writes `framework: vanilla` |
| Language | On the `Project` node, from the configuration, and on the file record, detected. Not on code nodes |
| Types carried from callers | Only when every call site in the workspace passes the same class. Such edges have `resolved_by: Flow`, and their references are kept. Up to 10 rounds by default, set by `analysis.flow_rounds` |
| How an edge was resolved | Provenance stays coarse. Every resolved edge records `resolved_by`, the rule that connected it. No `Flow` provenance |
| Framework edges | `Mounts`, `Handles` and `Injects`, each a kind of its own |
| A route's full path | Computed by stage 2c and stored as a route path, not on the route node |
| Type-only imports | `Imports` carries `type_only`. Resolution treats them as any import; reach does not follow them |
| HTTP calls in code | Matched to route paths as `Requests` edges. They never create a `ConnectsTo` link; a cross-project match with no declared link is a warning |
| Messages in code | Matched to declared topics and queues as `Sends` and `Receives` edges, with their payloads. Topics and queues are still created only from the configuration |
| Dockerfiles | Read for the command line a service runs: its binary when nothing else names it, its framework, and the command it invokes. Facts from them have the `Dockerfile` provenance |
| Commands | `argparse` parsers and subcommands are `Command` nodes. A compose service is linked to the command it runs by `Invokes`, computed in stage 2, with the provenance of the command line (`Compose` or `Dockerfile`) and `resolved_by: CommandMatch` |
| A stack's origin | `Parsed` when its Compose name comes from its compose file or that file's folder, `Declared` when the configuration names it |
| The reference output | `examples/acme-shop` builds the Acme Shop graph with scripts, and is what the Rust implementation is checked against |
| Ordering of ids | `NodeId` and `ReferenceId` derive no `PartialOrd` or `Ord`, as domain-model.md decides: the order of ids means nothing. Only `Line`, `Column`, `Span` and `RelPath` derive them |
| No public `NodeId::compute` | domain-model.md names `NodeId::compute` as an example of a computed value's constructor. It is replaced by the `pub(crate)` id writer used inside `Node`'s and `UnresolvedReference`'s constructors, so no code outside them can compute an id |
| An unresolved reference's `name` | A `Name`, so an empty name cannot be held. domain-model.md writes it as text |
| `Mounts` data | `prefix` and `tags`, as domain-model.md has it. graph-model.md mentions only the prefix |
| The field `in` of `Binding` and `Return` | Written `within` in Rust, since `in` is a keyword. Rules L1, L3, B1 and B2 keep the name `in` |
| `resolved_by` on `Invokes` | Rule E13 holds: `resolved_by` is given on code edges with `TreeSitter` or `Scip`, and on `Invokes` with `Compose` or `Dockerfile` (ADR 0020, storage-model.md). ADR 0017's "only on parsed edges" predates `Invokes` |

### Tech stack

| Crate | Why |
|---|---|
| `thiserror` | Derives `Display` and `Error` for `DomainError`. Already in `Cargo.toml` (`2.0.21`) |
| `blake3` | Node ids, reference ids and content hashes. Already in `Cargo.toml` (`1.8.8`) |
| `serde` with `derive` | Reads newtypes through their `parse`, with `#[serde(try_from = "String", into = "String")]`, and serialises every type a query result holds. Not yet in `Cargo.toml`; added when first needed ([GR20](../ground-rules/README.md#shared-decisions)) |

No other crate is used in `src/domain`.

### Commands

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
cargo deny check
```

```bash
cargo test --locked domain::                 # this module's tests only
python3 examples/acme-shop/lib/ids.py        # prints "blake3 ok; cf04ba99fe901113"
```

### Project structure

| Path | Holds |
|---|---|
| `src/domain/mod.rs` | `mod` lines and re-exports |
| `src/domain/error.rs` | `DomainError`, `ValueKind` |
| `src/domain/rule.rs` | `RuleId` |
| `src/domain/id.rs` | `NodeId`, `ReferenceId`, `ContentHash`, `IdWriter` |
| `src/domain/name.rs` | `ProjectId`, `ComposeName`, `Name`, `QualifiedName`, `CommitId` |
| `src/domain/path.rs` | `RelPath` |
| `src/domain/position.rs` | `Line`, `Column`, `Span`, `Site` |
| `src/domain/template.rs` | `Template`, `TemplatePart` |
| `src/domain/common.rs` | `HttpMethod`, `Language`, `DependencyManager` |
| `src/domain/node/mod.rs` | `Node`, `ParsedNode`, `DeclaredNode`, `BinaryNode`, `ParsedFrom`, `Scope`, `Origin` |
| `src/domain/node/kind.rs` | `NodeKind`, `NodeKindName` |
| `src/domain/node/data.rs` | `ProjectData`, `BinaryData`, `ServiceData`, `Callable`, `TypeDecl`, `Member`, `RouteData`, `CommandData`, `Doc`, `Visibility`, `ParamSource` |
| `src/domain/node/framework.rs` | `Framework`, `FrameworkName`, `FrameworkSource`, `FrameworkRole` |
| `src/domain/edge/mod.rs` | `Edge`, `EdgeInput`, `EdgeKey` |
| `src/domain/edge/kind.rs` | `EdgeKind`, `EdgeKindName`, `DependencyScope`, `Protocol` |
| `src/domain/edge/provenance.rs` | `Provenance`, `Resolution` |
| `src/domain/edge/reference.rs` | `UnresolvedReference` |
| `src/domain/record/file.rs` | `FileRecord`, `ParseStatus` |
| `src/domain/record/flow.rs` | `CallSite`, `Argument`, `Slot`, `Shape`, `Accessor`, `CollectionKind`, `LiteralKind`, `Binding`, `Return` |
| `src/domain/record/analysis.rs` | `InferredType`, `Reach`, `Root`, `RoutePath`, `Candidates`, `UnmatchedHttpCall`, `UnmatchedMessage`, `MessageDirection`, `MessagePayload` |
| `src/domain/record/warning.rs` | `Warning`, `WarningCode` |
| `src/domain/record/checkout.rs` | `ProjectCheckout`, `Head` |
| `src/domain/graph/mod.rs` | `Graph`, `RuleViolation` |
| `src/domain/fixtures/mod.rs` | `acme_workspace_layer()`, `acme()`, test-only |
| `examples/acme-shop/lib/ids.py` | The reference id encoding |
| `examples/acme-shop/site/graph.json` | The expected Acme Shop graph, with every id |

### Code style

A build error names its rule, and a test checks the rule by its id. Every item outside `#[cfg(test)]` has a doc comment. From `src/domain/error.rs`:

```rust
#[test]
fn rule_error_names_its_rule() {
    let error = DomainError::Rule {
        rule: RuleId::N3,
        message: String::from("the scope does not suit the kind"),
    };
    assert!(error.to_string().starts_with("rule N3:"));
}
```

### Testing strategy

Every test is a unit test beside the code, in a `#[cfg(test)] mod tests` block of the file it tests. A test may return `()`, and `.clippy.toml` allows `unwrap`, `expect` and `panic!` in tests. A test for a rule is named after it: `rule_n3_...`, `rule_e1_...`.

There are three levels:

1. **Each type on its own.** For every rule marked Build: one test that a valid value is accepted, and one that a broken value is refused with an error that names the rule. A rule marked Type has no test, since the broken value cannot be written.
2. **The whole graph.** For every rule marked Graph: one small graph that breaks only that rule, and a check that `validate` reports exactly it.
3. **Acme Shop.** `fixtures::acme_workspace_layer()` and `fixtures::acme()` build the Acme Shop graph through the constructors, never by filling in structs. Their expected ids come from `examples/acme-shop/site/graph.json`. `acme_workspace_layer()` gives exactly its 27 nodes (the 22 nodes `graph.json` tags `layer: workspace` and the entry `File` of each binary) and 54 edges, with the same ids. `acme()` holds the whole of `graph.json`, built the same way: 178 nodes, 287 edges, 112 unresolved references and every record, and every node and reference id equals the one that file gives it. See [The Acme Shop graph](./graph-validation.md#the-acme-shop-graph).

An Indexer rule has no test here. The module whose indexer keeps it tests it.

### Boundaries

- **Always:** build every value through its constructor, in code and in fixtures. Name a rule's test after its id. Keep every rule id and its Enforced value as written here. Run the four commands above before a change is done. Give every item outside `#[cfg(test)]` a doc comment. Change this spec in the same change as the code it describes.
- **Ask first:** changing a value of `NodeKindName::as_str` or `EdgeKindName::as_str`. Changing the id byte encoding: the fields, their order, the length prefix, the ordinal's width or the 8 bytes kept. Adding a rule id, or changing a rule's meaning or its Enforced value. Adding a crate to `src/domain`; the allowed crates are `thiserror`, `blake3` and `serde`.
- **Never:** `src/domain` importing anything from `config`, `ports`, `use_cases` or `adapters`. A `_` arm in a `match` on a domain enum. A `None` variant in any enum. `#[non_exhaustive]` on a domain enum. Hashing an enum's discriminant into an id. A public field, a `From<String>` or a `Deref<Target = str>` on a newtype. `unwrap`, `expect` or `panic!` outside tests. Input or output in `src/domain`. Renumbering a rule id.

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| A confidence score on inferred edges (`G9`) | Later | Nothing produces `Heuristic` edges yet, and every resolution rule is exact within the workspace |
| Keeping the graph in SQLite: tables, columns, the format version | `storage` | This module holds the types, not how they are stored |
| The SQLite layout: one `nodes` table and one `edges` table for both layers, a column per field, edge data as typed columns not JSON, and the tables `files`, `unresolved_refs`, `call_sites`, `bindings`, `returns`, the stage 2 tables, `warnings`, `project_checkouts`, a full-text index and `meta` | `storage` | Decided in domain-model.md ("Storing the model") and ADR 0006. The store maps these types; it does not change them |
| Walks run step by step in the core, above the store port. The store never walks, so `impact` and `explore` behave the same on any store | `storage`, `queries` | ADR 0007. No walk lives in `src/domain` |
| How an index builds the graph: stage 1 reads every file, one at a time; stage 2 analyses the finished graph from each root and reads no file again | `workspace-indexing`, `code-indexing` | ADR 0013. The domain types are the same whichever stage fills them |
| Release 1's code scope: plain Python binaries and FastAPI binaries, HTTP calls matched to routes, the tests to run for a change, API contracts | `code-indexing` | What is produced, not what the types can hold |
| What an import reaches: the `File` of the module, for an import of a module or of a name in it, and the `__init__.py` of each package on the way. Never the imported name itself | `code-indexing` | A reach rule of stage 2e |
| Where test reach starts: at the test file, and at each test function and fixture in it | `code-indexing` | A reach rule of stage 2e |
| Module-level names: a reached file reaches its module-level variables and constants, so `app = FastAPI()` and its mounts are followed | `code-indexing` | A reach rule of stage 2e |
| `set_defaults(func=f)` gives both `Handles` from the command and `References` to `f`: one says which command runs `f`, the other makes `f` reachable from the entry | `code-indexing` | A Python parsing rule |
| A base class bound to a variable: `class M(Base)` with `Base = declarative_base()` stays unresolved, since there is no class to point at | `code-indexing` | A resolution rule |
| Producing nodes, edges and records: stage 1, stage 2, warnings, Indexer rules F4, R4, Y4, H3, U4, M3, G3, D3, P4, A3 | `workspace-indexing`, `code-indexing` | This module defines the rules. The indexer keeps them |
| Services that run outside any compose file | Later | The current assumption is that the compose files describe everything that runs |

## Open questions

None.
