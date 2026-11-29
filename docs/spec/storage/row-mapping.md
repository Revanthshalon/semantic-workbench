# Feature: Row mapping

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S1`
Depends on: [value-encoding](./value-encoding.md), [sqlite-schema](./sqlite-schema.md), [store-port](./store-port.md)

## Objective

This feature maps each domain value to its row and back, for every table. Node data and edge data are held inside enum variants in Rust, and spread over typed columns in SQLite, so a row is read by its kind first and then by that kind's columns. Every value read back is built through the domain's constructors and `restore` functions, so the store can never hand out a value the domain would refuse. When this feature is done, the Acme Shop graph written through the port reads back equal, field by field, on SQLite.

## Interface

`src/adapters/driven/store/sqlite/rows.rs`: one function that writes the columns of each value, and one that reads a row back into it. They are private to the adapter.

### `nodes`

Each column is the field of the same name. The node data of a kind fills its own columns only. A column the kind's data does not have is `NULL`, a flag is `0`, and a list is `[]`.

| Columns | Filled for | From |
|---|---|---|
| `id`, `kind`, `name`, `qualified_name` | every node | `id()`, `kind_name().as_str()`, `name()`, `qualified_name()` |
| `scope_type`, `scope_name` | every node | `scope()` |
| `path`, `start_line`, `start_column`, `end_line`, `end_column` | parsed nodes | `origin()` |
| `language` | `project`, always | `ProjectData::language`. Code nodes have no language: it is the file's, in `files` |
| `framework`, `framework_source` | `binary`, always | `BinaryData`. `Framework::NoFramework` is `none` |
| `app` | `binary`, when `framework` is `fastapi` and the app is known | `Framework::Fastapi { app }` |
| `doc` | callables, type declarations, `file`, `module`, `namespace` | `Callable::doc`, `TypeDecl::doc`, `Doc::doc` |
| `signature`, `visibility`, `is_exported`, `is_abstract`, `decorators`, `type_parameters` | callables and type declarations | `Callable`, `TypeDecl` |
| `is_async`, `return_type` | callables | `Callable` |
| `is_static` | callables, and `field`, `variable`, `constant`, `parameter` | `Callable::is_static`, `Member::is_static` |
| `visibility`, `is_exported` | also `field`, `variable`, `constant`, `parameter` | `Member` |
| `declared_type`, `default_value` | `field`, `variable`, `constant`, `parameter` | `Member::declared_type`, `Member::default` |
| `param_source` | `parameter`, when something says where it comes from | `NodeKind::Parameter { source }` |
| `role` | `variable` (`app`, `router`), `function` and `method` (`middleware`, `exception_handler`, `lifecycle_hook`), `class` (`model`), and `fixture` where it is set | the `role` of `Callable`, `TypeDecl` or `Member` |
| `router_prefix`, `router_tags` | a node whose role is `router` | `FrameworkRole::Router { prefix, tags }` |
| `route_method`, `route_path`, `route_status`, `route_tags` | `route`. `route_method` and `route_path` always | `RouteData { method, path, status_code, tags }` |
| `command_program`, `command_path`, `command_options`, `command_help` | `command`. All but `command_help` always; the path and the options are JSON arrays | `CommandData { program, path, options, help }` |

### `edges`

| Columns | Filled for | From |
|---|---|---|
| `source`, `target`, `kind` | every edge | `source()`, `target()`, `kind().name().as_str()` |
| `site_path`, `site_line`, `site_column` | edges with a site | `site()` |
| `provenance`, `note` | every edge; `note` only for `declared` | `provenance()`. `Provenance::Declared { note }` |
| `resolved_by` | edges made by resolution | `resolved_by()` |
| `import_specifier`, `import_alias`, `import_type_only` | `imports` | `EdgeKind::Imports { specifier, alias, type_only }` |
| `dependency_scope` | `depends_on` | `EdgeKind::DependsOn { scope }` |
| `protocol` | `connects_to` | `EdgeKind::ConnectsTo { protocol }` |
| `mount_prefix`, `mount_tags` | `mounts`; the prefix when there is one | `EdgeKind::Mounts { prefix, tags }` |
| `request_method`, `request_path` | `requests` | `EdgeKind::Requests { method, path }` |
| `message_name` | `sends` | `EdgeKind::Sends { name }` |
| `invoke_words` | `invokes` | `EdgeKind::Invokes { words }` |

The edge's `id` column is the store's own row number. It is not part of the domain edge.

### `unresolved_refs`

`id`, `from_node`, `name`, `kind`, the three site columns and `flow_resolved`, and the kind's data in the columns of the same name as on `edges`: `import_specifier`, `import_alias`, `import_type_only` for `imports`; `mount_prefix`, `mount_tags` for `mounts`; `request_method`, `request_path` for `requests`; `message_name` for `sends`. A reference of any other code kind fills none of them.

### The other tables

| Table | Value | Mapping |
|---|---|---|
| `files` | `FileRecord` | `project`, `path`, `content_hash`, `size`, `mtime`, `language`, `status`. `ParseStatus::Failed { message }` is `failed` with `error` = message |
| `call_sites` | `CallSite` | `from_node` = `from`, the site, `callee`, `arguments` as a JSON array |
| `bindings` | `Binding` | `in_node` = `within`, `name`, the site, `shape`, `shape_value` |
| `returns` | `Return` | `in_node` = `within`, the site, `shape`, `shape_value` |
| `inferred_types` | `InferredType` | `node`, `class`, `evidence` |
| `reach` | `Reach` | `node`, and the root's kind (`binary`, `module`, `test`) and id in `root_kind` and `root` |
| `route_paths`, `route_path_providers` | `RoutePath` | `route`, `binary`, `method`, `full_path`, `complete` = `is_complete()`, `uses_defaults`, `tags`; one `route_path_providers` row per provider |
| `unmatched_http_calls` | `UnmatchedHttpCall` | `from_node`, the site, `method`, `path`, `candidates` |
| `unmatched_messages` | `UnmatchedMessage` | `from_node`, the site, `direction`, `name`, `broker`, `candidates` |
| `message_payloads` | `MessagePayload` | `topic`, `node`, `direction`, `class` |
| `warnings` | `Warning` | `code`, `subject`, `message` |
| `project_checkouts` | `ProjectCheckout` | `project`; `head: Some(Head { commit, branch })` is `commit_id` and `branch`; `head: None` is both `NULL` |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST22 | A row is read by its kind first: `kind` is read into a `NodeKindName` or `EdgeKindName`, then the variant is built with its data from that kind's columns only. `framework` `none` is `Framework::NoFramework`; `app` is read only into `Framework::Fastapi`; `note` is read only into `Provenance::Declared`; a `NULL` `commit_id` is no `Head` | Indexer |
| ST23 | Every value read back is built through its constructor or `restore`: nodes with `Node::restore` once graph-model adds it (see Open questions), `Edge::restore`, `UnresolvedReference::restore`, `Warning::new`, `CallSite::new`, `Candidates::new`, and the `parse` of each newtype. A row that does not build is an error, never skipped | Indexer |
| ST24 | A value written and read back is equal to the value written, for every node with its data, edge, file record, reference, call site, binding, return, stage 2 record, warning and checkout | Indexer |

## Behaviour

**Billing's `api` binary.** Written as `kind` `binary`, `framework` `fastapi`, `framework_source` from its data, `app` `billing.api.app`. Read back as `NodeKind::Binary(BinaryData { framework: Framework::Fastapi { app: Some(billing.api.app) }, .. })`.

**Billing's `worker` binary.** `framework` `none`, `app` `NULL`. Read back as `Framework::NoFramework` (ST22).

**The `ledger-consumer run` command.** `command_program` `ledger-consumer`, `command_path` `["run"]`, `command_options` as a JSON array, `command_help` `NULL` when it has none.

**A declared `ConnectsTo` with a note.** `provenance` `declared`, `note` the text, `protocol` `http`. Read back as `Provenance::Declared { note: Some(..) }` (ST22).

**A reference for `pydantic.BaseModel`.** The first reference of `graph.json`: `from` `f5a0e93cff6ed70a`, kind `imports`, site `src/shared_api/models.py` line `1` column `0`, with its specifier and `type_only` in the import columns. Read back through `UnresolvedReference::restore`, its id is `e4a4bafef9607dfa` (ST15, ST23).

**A row that does not build.** A `nodes` row with `kind` `function` and `language` `python` cannot be written, since the schema refuses it. A row whose `qualified_name` is not a valid `QualifiedName` is read as `StoreError::Domain` (ST23).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A stored value does not parse | `StoreError::Domain` | `n/a` |
| A row's columns do not fit its kind | `StoreError::Row { table, message }` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `round_trip_of_acme` | Store | After `seed` of `acme()`, every node read with `node`, every edge read with `edges`, every file record, warning and checkout, every call site, binding and return from a writer's `call_sites`, every reference from a writer's `unresolved`, and every stage 2 record from the analysis reads, equal what `acme()` holds (ST24) |
| `binary_framework_round_trips` | Store | Billing's `api` reads back with `Fastapi { app: Some(billing.api.app) }`, and `worker` with `NoFramework` (ST22) |
| `declared_note_round_trips` | Store | A declared `ConnectsTo` edge with note `via the gateway` reads back with that note, and a `Compose` edge with no note (ST22) |
| `checkout_without_head_round_trips` | Store | `ProjectCheckout { project: web-app, head: None }` reads back with `head: None` (ST22) |
| `reference_kind_data_round_trips` | Store | An `Imports` reference with specifier `pydantic.BaseModel`, alias `None` and `type_only` false, and a `Sends` reference with name `invoice.created`, read back equal, with id `e4a4bafef9607dfa` for the first (ST15, ST24) |
| `route_path_providers_round_trip` | Store | Billing's route path `GET /v1/invoices/{invoice_id}` reads back with its binary `api`, `uses_defaults`, tags and every provider (ST24) |
| `failed_status_round_trips` | Store | A record with `ParseStatus::Failed { message: "unexpected indent" }` reads back equal (ST24) |
| `bad_row_is_an_error` | Unit | A `nodes` row written by SQL with `qualified_name` `a..b` makes `node` give `StoreError::Domain` (ST23) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| A node cannot be rebuilt with its stored id through the constructors. `Node::parsed` computes the id from the ordinal, which `nodes` does not keep, and needs a `ParsedFrom` (the file's language) that code rows do not hold; `Node::binary` needs the project's language. Recommended, for the owner to decide: graph-model adds `Node::restore(id: NodeId, kind: NodeKind, name: Name, qualified_name: QualifiedName, scope: Scope, origin: Origin) -> Result<Self, DomainError>`, used only by stores. It keeps the stored id, skips N2, N5 and N9, and checks N3, N4 and N10. Not an ordinal column: graph-model.md rejects storing the ordinal | ST23 for nodes, `round_trip_of_acme`, every read of a node |
| Which variant `role` `fixture` sits on (a function, per python-parsing), and whether the store checks it, is not set by storage-model.md's table, which omits `fixture` | The `role` row of the `nodes` table |
