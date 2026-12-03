# Semantic Workbench

Turns the source code and infrastructure files of a workspace into a graph that AI tools can query.

## Language

**Workspace**:
A set of projects described by one configuration file and indexed into one graph.
_Avoid_: Repository, monorepo

**Workspace root**:
The folder that holds `.workbench/`. A project's path in the configuration is written relative to it.
_Avoid_: Base directory, config folder

**Project**:
One unit of source code listed in the workspace configuration, with its own root folder and dependency manager.
_Avoid_: Package, module, app

**Import name**:
A name other projects' code imports a project by, which can differ from the name the project is installed by.
_Avoid_: Package name, module name

**Node**:
One thing the graph knows about, such as a file, a function, a project or a service.
_Avoid_: Symbol, entity, vertex

**Code node**:
A node read from source code, such as a file, a class or a function. It always belongs to one project.
_Avoid_: Symbol

**Workspace node**:
Any node of a workspace kind: one that comes from the configuration or a compose file rather than source code, such as a project, a binary, a service, a topic or the `Workspace` node itself ([node-kinds](./spec/graph-model/node-kinds.md)). Use **containment root** for the one `Workspace` node at the top of the `Contains` tree.
_Avoid_: Infrastructure node

**Containment root**:
The one node of kind `Workspace`, whose qualified name is always `workspace`. Every other node hangs below it through `Contains` edges ([graph-model](./spec/graph-model/README.md)). Not a **reach root**, and not the **workspace root** folder.
_Avoid_: Root (alone)

**Edge**:
A directed relationship of one kind from one node to another.
_Avoid_: Link, relation, reference

**Scope**:
What a node belongs to: the workspace, one project or one stack. The scope is part of the node's id.
_Avoid_: Namespace, owner

**Origin**:
Where a node came from: parsed from a file, or declared with no file.
_Avoid_: Source, location

**Service**:
One running unit declared in a compose file, belonging either to one project or to none.
_Avoid_: Container, image

**Stack**:
All the services that run together under one Compose name, from one compose file or several.
_Avoid_: Compose project, deployment

**Compose name**:
The name Docker Compose runs a stack under. It identifies the stack, and no two stacks share one.
_Avoid_: Compose project name, stack id

**Network**:
A named container network that services join; services on the same network can reach each other.

**Host name**:
The name code uses to reach a service on a Docker network: its compose key, its `container_name`, or an alias on that network. Resolved by WN9 ([networks](spec/workspace-indexing/networks.md)).
_Avoid_: Hostname, address

**Alias**:
A network alias in a compose file. It names a service only on the network it is declared under ([networks](spec/workspace-indexing/networks.md)).
_Avoid_: Host alias, DNS name

**Common network**:
A network two services both join: the same known real name, or the same nameless network in the same stack (WK6, see [networks](spec/workspace-indexing/networks.md)). "Shared network" means the same.

**External service**:
A service that runs a stock image and belongs to no project, such as a database or a message broker.
_Avoid_: Stock image, external container, infrastructure

**Project compose file**:
A compose file inside one project that describes only that project's services.

**Shared compose file**:
A compose file outside any single project whose services come from more than one project.
_Avoid_: Root compose, global compose

**Binary**:
One runnable entry point inside a project.
_Avoid_: Executable, app, target

**Framework**:
The library a binary is built on, such as FastAPI, which decides what more the indexer reads from the code. A binary built on none is a **plain binary**.
_Avoid_: Stack (that is a set of services), platform

**Route**:
One HTTP or WebSocket endpoint that a binary serves: a method and a path, handled by one function.
_Avoid_: Endpoint, URL, API

**Provider**:
A function or class that a framework calls to supply a value to a route or to another provider, such as one named in FastAPI's `Depends`.
_Avoid_: Dependency (that is a local dependency), injectable

**Command**:
One thing a command-line binary can be told to do, such as `ledger-consumer replay`, with its options and the code that runs it.
_Avoid_: Subcommand, verb, task

**Reach root**:
A place from which code starts to run: a binary's entry file, a module named in a command, or a test file.
_Avoid_: Entry (that is a binary's file), starting point

**Reach**:
The code a reach root may run: everything its calls, imports and references lead to.
_Avoid_: Coverage, call graph, reachability

**Local dependency**:
One project using another project's code, either read from the dependency manager's files or declared by hand.
_Avoid_: Internal dependency, workspace dependency

**Topic**:
A named stream inside an external service, where every subscriber receives each published message.
_Avoid_: Channel, event, stream

**Queue**:
A named line of messages inside an external service, where each message goes to one consumer.
_Avoid_: Channel, job list

**Link**:
A runtime connection declared by hand in the configuration: an HTTP or gRPC call, a database connection, or publishing or subscribing to a topic or queue. Each link becomes an edge.
_Avoid_: Connection, dependency

**Mode**:
Which tools the UTCP manual offers: developer support, operational support or testing support. The mode is chosen when the manual is printed with `workbench manual --mode`.
_Avoid_: Profile (alone: say **framework profile**), role

**Context**:
One deployment of the workspace that the operational mode can look into, such as staging or production.
_Avoid_: Environment (that is a project's own environment, for language servers), cluster, stage

**Release branch**:
The branch of a project that is deployed to a context.
_Avoid_: Deploy branch, version

**Checkout**:
The branch and commit a project was on when it was last indexed.
_Avoid_: Revision, snapshot

**Skill**:
A short written guide an AI tool loads when it needs it, shared by every mode.
_Avoid_: Prompt, rule, instruction file

**AI platform**:
An AI coding tool that loads skills from its own folder in the workspace root, such as Claude Code (`.claude/skills/`) or GitHub Copilot (`.github/skills/`).
_Avoid_: Agent, assistant, client

**Skill link**:
A relative symbolic link in an AI platform's skills folder that points at a skill in `.workbench/skills/`, so every platform reads the same text.
_Avoid_: Copy, shortcut

**UTCP manual**:
The JSON document `workbench manual` prints, which tells an AI tool that speaks UTCP which tools it can call and how.
_Avoid_: Tool list, MCP server

**Tool**:
One entry of the UTCP manual: a name, a description, an input schema and a call template.
_Avoid_: Function, endpoint, command

**Call template**:
The part of a tool that says how to run it: the `workbench` command line, with each argument as a quoted placeholder.
_Avoid_: Invocation, command string

**Caller**:
A function or method that calls a given node. The node it calls is its **callee**.
_Avoid_: Parent, user

**Call flow**:
The chain of calls, imports and links that connects a set of nodes, inside one project or across several.
_Avoid_: Call graph, trace

**Blast radius**:
Everything that may be affected when a node changes: the code that uses it, and the projects, binaries and services that code reaches.
_Avoid_: Impact set, ripple

**Provenance**:
How an edge came to exist: read from source code, read from a dependency manager's files, read from a compose file, declared by hand, or inferred.
_Avoid_: Source, origin

**Framework profile**:
The list of framework facts the indexer knows for one framework, such as which decorators make a route and which names make an app. Not a **mode**.
_Avoid_: Profile (alone)

**Workspace layer**:
The part of the graph built from the configuration, manifests, compose files and Dockerfiles: projects, binaries, stacks, services, networks and their links. It is rebuilt at every index, before any code is read ([workspace-layer](./spec/storage/workspace-layer.md)).

**Stage 1**:
The first part of an index. It reads each file alone into nodes, `Contains` edges, unresolved references, call sites, bindings, returns and a file record ([analysis-pipeline](./spec/code-indexing/analysis-pipeline.md)).

**Stage 2**:
The second part of an index. It reads no file: it works over the finished graph in six steps, 2a to 2f, in order: 2a resolves references, 2b carries types and text through calls, 2c works out route paths, 2d matches HTTP calls to routes, 2e records which reach roots may run each node, and 2f matches messages to topics and queues and compose commands to `Command` nodes ([analysis-pipeline](./spec/code-indexing/analysis-pipeline.md)).

**Stage (of an edge)**:
Which writer operation wrote an edge: `1`, `2a`, `2b`, `2d`, `2f` or `workspace`. The store records it; an `Edge` value does not hold it ([store-port](./spec/storage/store-port.md)).

**Call site**:
One call in a file, recorded in stage 1 with its arguments, so that stage 2 can follow values through it ([flow-facts](./spec/code-indexing/flow-facts.md)).

**Binding**:
One assignment of a name in a file, recorded in stage 1 with the shape of the value assigned ([flow-facts](./spec/code-indexing/flow-facts.md)).

**Route path**:
A route's full path on one binary: the app's and routers' prefixes and the route's own path joined, with the binaries that serve it and its providers ([route-paths](./spec/code-indexing/route-paths.md)).

**Unresolved reference**:
A name stage 1 saw but could not point at a definition. Stage 2a resolves it into an edge, or it stays unresolved ([unresolved-references](./spec/graph-model/unresolved-references.md)).

**File record**:
What the store keeps about a file the indexer has read: its content hash, size, modification time, the time of the index that wrote it, language and parse status ([file-records](./spec/graph-model/file-records.md)).

**Inferred type**:
The class of a node that stage 2b worked out because all the evidence agrees ([analysis-records](./spec/graph-model/analysis-records.md)).

**Freshness**:
Part of every answer: when the graph was indexed, how many recorded files have changed since, and how many files on disk are new ([freshness](./spec/queries/freshness.md)).

**Budget**:
The size limit of an answer, such as a `limit`, a node count or a number of files. A default and a range for each ([budgets](./spec/queries/budgets.md)).

**Truncated**:
The part of an answer that says what a budget left out, such as `more than 20 callers`. It is `null` when the answer is complete ([query-results](./spec/queries/query-results.md)).

**Format version**:
The version of the store's schema, kept in its `meta`. A store of another version is refused, and `workbench index --force` builds it again ([format-version](./spec/storage/format-version.md)).

**Walk**:
A query that follows edges from a node, one step at a time, above the store ([walk](./spec/queries/walk.md)).

**Probe**:
The read of a binary's entry file that finds out which framework it builds and which app it holds ([framework-probe](./spec/code-indexing/framework-probe.md)).

**Receiver**:
The value a method is called on, as `invoice` in `invoice.total()`. The call resolves only when the receiver's class is known ([receiver-resolution](./spec/code-indexing/receiver-resolution.md)).

**Stub**:
A `.pyi` file that annotates a module without running. It never wins over the code it describes ([stub-files](./spec/code-indexing/stub-files.md)).

**Resolution** (`resolved_by`):
How an edge was found: the step of the name lookup that found its target, or a framework, route, message or command match ([provenance-and-resolution](./spec/graph-model/provenance-and-resolution.md)).

**Fixture** (pytest):
A pytest function marked as a fixture, whose return value is given to the tests that name it ([pytest-fixtures](./spec/code-indexing/pytest-fixtures.md)). Not a **test fixture**.

**Test fixture** (Acme):
The Acme Shop workspace used by the tests: a `Graph` value, `fixtures::acme()`, and the workspace as files under `tests/fixtures/acme/` ([ground-rules](./spec/ground-rules/README.md)). Not a pytest **fixture**.

**Payload**:
The class carried on a topic or queue, found from what producers send ([analysis-records](./spec/graph-model/analysis-records.md)).

**Mount**:
A router or app attached to an app or another router, with an optional prefix, as `include_router` does. The edge is `Mounts` ([fastapi-routes](./spec/code-indexing/fastapi-routes.md)).

**Qualified name**:
A node's dotted name from its module or scope, such as `shared_api.models.Invoice` ([names-and-paths](./spec/graph-model/names-and-paths.md)).

**Ordinal**:
How many earlier nodes of the same file share a node's scope, path, kind and qualified name. It keeps ids apart ([node-identity](./spec/graph-model/node-identity.md)).

**Content hash**:
The BLAKE3 hash of a file's bytes, 64 lowercase hex characters. It decides whether a file has changed ([content-hash](./spec/graph-model/content-hash.md)).

**Racy file**:
A file whose recorded modification time is less than two seconds older than its own file record's index time, so its size and time cannot prove it unchanged and it is hashed ([incremental-indexing](./spec/code-indexing/incremental-indexing.md)).

**Re-export**:
A name that a package's `__init__.py` imports from another module so that it can be imported from the package. Lookup follows it to the definition ([re-exports](./spec/code-indexing/re-exports.md)).

**Location order**:
The one order of nodes in every answer: scope, path, line and column, kind, qualified name, then id ([query-results](./spec/queries/query-results.md)).

**Entry file**:
The file a binary starts from. Its `File` node ends an `EntryPoint` edge and belongs to the workspace layer ([workspace-layer](./spec/storage/workspace-layer.md)).

**Shape**:
What stage 1 can tell about a value from the syntax alone, such as a string literal, a name or a call ([flow-facts](./spec/code-indexing/flow-facts.md)).

**Flow round**:
One pass of stage 2b that carries types and text one call deeper. `analysis.flow_rounds` limits them ([flow-types](./spec/code-indexing/flow-types.md)).
