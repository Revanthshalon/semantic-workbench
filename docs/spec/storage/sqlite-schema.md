# Feature: SQLite schema

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S1`
Depends on: [value-encoding](./value-encoding.md)

## Objective

This feature holds the SQL of format `2`: every table, column, check, index and trigger of the store. Both layers share one `nodes` table and one `edges` table, so a walk that crosses layers is one lookup per step, and the data of each edge kind has typed columns that the table checks (ADR 0006). The schema is the second guard after the domain types, for the rules that are cheap to state in SQL. When this feature is done, `schema.sql` holds exactly the SQL below, creates without error in an empty file, and refuses one row for each rule in [What the schema enforces](#what-the-schema-enforces).

## Interface

`src/adapters/driven/store/sqlite/schema.sql`, run as one script when a store is created ([opening-the-store](./opening-the-store.md)). Format version `2`.

```sql
CREATE TABLE meta (
  key   TEXT PRIMARY KEY,
  value TEXT NOT NULL
) WITHOUT ROWID;

CREATE TABLE nodes (
  id              TEXT PRIMARY KEY CHECK (length(id) = 16),
  kind            TEXT NOT NULL,
  name            TEXT NOT NULL CHECK (name <> ''),
  qualified_name  TEXT NOT NULL CHECK (qualified_name <> ''),
  scope_type      TEXT NOT NULL CHECK (scope_type IN ('workspace', 'project', 'stack')),
  scope_name      TEXT,
  path            TEXT,
  start_line      INTEGER,
  start_column    INTEGER,
  end_line        INTEGER,
  end_column      INTEGER,
  -- ProjectData
  language        TEXT CHECK (language IN ('python', 'typescript')),
  -- BinaryData
  framework        TEXT CHECK (framework IN ('fastapi', 'angular', 'vanilla')),
  framework_source TEXT CHECK (framework_source IN ('declared', 'compose', 'dockerfile', 'entry')),
  app              TEXT,
  -- Doc, Callable, TypeDecl, Member
  doc             TEXT,
  signature       TEXT,
  visibility      TEXT CHECK (visibility IN ('public', 'private', 'protected', 'internal')),
  is_exported     INTEGER NOT NULL DEFAULT 0 CHECK (is_exported IN (0, 1)),
  is_async        INTEGER NOT NULL DEFAULT 0 CHECK (is_async IN (0, 1)),
  is_static       INTEGER NOT NULL DEFAULT 0 CHECK (is_static IN (0, 1)),
  is_abstract     INTEGER NOT NULL DEFAULT 0 CHECK (is_abstract IN (0, 1)),
  decorators      TEXT NOT NULL DEFAULT '[]',
  type_parameters TEXT NOT NULL DEFAULT '[]',
  return_type     TEXT,
  declared_type   TEXT,
  default_value   TEXT,
  param_source    TEXT CHECK (param_source IN ('path', 'query', 'header', 'cookie', 'body', 'form', 'file')),
  role            TEXT CHECK (role IN ('app', 'router', 'middleware', 'exception_handler', 'lifecycle_hook', 'fixture', 'model')),
  router_prefix   TEXT,
  router_tags     TEXT NOT NULL DEFAULT '[]',
  -- RouteData
  route_method    TEXT CHECK (route_method IN
                    ('get', 'post', 'put', 'patch', 'delete', 'head', 'options', 'trace', 'websocket')),
  route_path      TEXT,
  route_status    INTEGER,
  route_tags      TEXT NOT NULL DEFAULT '[]',
  -- ServiceData
  hosts           TEXT NOT NULL DEFAULT '[]',
  aliases         TEXT NOT NULL DEFAULT '{}',
  -- CommandData
  command_program TEXT,
  command_path    TEXT,
  command_help    TEXT,
  command_options TEXT,
  CHECK ((scope_type = 'workspace') = (scope_name IS NULL)),
  CHECK ((path IS NULL) = (start_line IS NULL)
     AND (path IS NULL) = (start_column IS NULL)
     AND (path IS NULL) = (end_line IS NULL)
     AND (path IS NULL) = (end_column IS NULL)),
  CHECK ((kind = 'project') = (language IS NOT NULL)),
  CHECK ((kind = 'binary') = (framework IS NOT NULL)),
  CHECK ((framework IS NULL) = (framework_source IS NULL)),
  CHECK (app IS NULL OR framework IS 'fastapi'),
  CHECK (param_source IS NULL OR kind = 'parameter'),
  CHECK (router_prefix IS NULL OR role IS 'router'),
  CHECK (router_tags = '[]' OR role IS 'router'),
  CHECK (kind <> 'route' OR route_path IS NOT NULL),
  CHECK ((kind = 'command') = (command_program IS NOT NULL)
     AND (kind = 'command') = (command_path IS NOT NULL)
     AND (kind = 'command') = (command_options IS NOT NULL)),
  CHECK (command_help IS NULL OR kind = 'command'),
  CHECK ((kind = 'route') = (route_method IS NOT NULL)),
  CHECK (kind = 'route' OR (route_path IS NULL AND route_status IS NULL AND route_tags = '[]')),
  CHECK (hosts = '[]' OR kind IN ('service', 'external_service')),
  CHECK (aliases = '{}' OR kind IN ('service', 'external_service'))
);

CREATE INDEX nodes_kind           ON nodes (kind);
CREATE INDEX nodes_name           ON nodes (name);
CREATE INDEX nodes_lower_name     ON nodes (lower(name));
CREATE INDEX nodes_qualified_name ON nodes (scope_type, scope_name, qualified_name);
CREATE INDEX nodes_file           ON nodes (scope_name, path, start_line);

CREATE TABLE edges (
  id               INTEGER PRIMARY KEY,
  source           TEXT NOT NULL REFERENCES nodes (id) ON DELETE CASCADE,
  target           TEXT NOT NULL REFERENCES nodes (id) DEFERRABLE INITIALLY DEFERRED,
  kind             TEXT NOT NULL,
  site_path        TEXT,
  site_line        INTEGER,
  site_column      INTEGER,
  provenance       TEXT NOT NULL CHECK (provenance IN
                     ('tree_sitter', 'scip', 'manifest', 'compose', 'dockerfile', 'declared', 'heuristic')),
  resolved_by      TEXT CHECK (resolved_by IN
                     ('import', 'self_member', 'same_file', 'project', 'cross_project', 're_export',
                      'annotation', 'local_inference', 'inherited', 'flow', 'framework',
                      'route_match', 'message_match', 'command_match')),
  stage            TEXT NOT NULL CHECK (stage IN ('workspace', '1', '2a', '2b', '2d', '2f')),
  note             TEXT,
  import_specifier TEXT,
  import_alias     TEXT,
  import_type_only INTEGER CHECK (import_type_only IN (0, 1)),
  dependency_scope TEXT CHECK (dependency_scope IN ('build', 'dev')),
  protocol         TEXT CHECK (protocol IN ('http', 'grpc', 'database')),
  mount_prefix     TEXT,
  mount_tags       TEXT,
  request_method   TEXT CHECK (request_method IN
                     ('get', 'post', 'put', 'patch', 'delete', 'head', 'options', 'trace', 'websocket')),
  request_path     TEXT,
  message_name     TEXT,
  invoke_words     TEXT,
  CHECK ((kind = 'imports')     = (import_specifier IS NOT NULL)),
  CHECK (import_alias IS NULL OR kind = 'imports'),
  CHECK ((kind = 'imports')     = (import_type_only IS NOT NULL)),
  CHECK ((kind = 'depends_on')  = (dependency_scope IS NOT NULL)),
  CHECK ((kind = 'connects_to') = (protocol IS NOT NULL)),
  CHECK (mount_prefix IS NULL OR kind = 'mounts'),
  CHECK ((kind = 'mounts')      = (mount_tags IS NOT NULL)),
  CHECK ((kind = 'requests')    = (request_method IS NOT NULL)),
  CHECK ((kind = 'requests')    = (request_path IS NOT NULL)),
  CHECK ((kind = 'sends')       = (message_name IS NOT NULL)),
  CHECK ((kind = 'invokes')     = (invoke_words IS NOT NULL)),
  CHECK ((site_path IS NULL) = (site_line IS NULL)
     AND (site_path IS NULL) = (site_column IS NULL)),
  CHECK (note IS NULL OR provenance = 'declared'),
  CHECK (resolved_by IS NULL OR provenance IN ('tree_sitter', 'scip')
         OR (kind = 'invokes' AND provenance IN ('compose', 'dockerfile'))),
  CHECK (resolved_by IS NOT 'flow' OR kind IN ('calls', 'instantiates')),
  CHECK ((kind IN ('mounts', 'handles', 'injects')) = (resolved_by IS 'framework')),
  CHECK ((kind = 'requests') = (resolved_by IS 'route_match')),
  CHECK ((kind IN ('sends', 'receives')) = (resolved_by IS 'message_match')),
  CHECK ((kind = 'invokes') = (resolved_by IS 'command_match'))
);

CREATE UNIQUE INDEX edges_identity ON edges
  (source, target, kind, ifnull(site_path, ''), ifnull(site_line, -1), ifnull(site_column, -1));
CREATE INDEX edges_source_kind ON edges (source, kind);
CREATE INDEX edges_target_kind ON edges (target, kind);
CREATE INDEX edges_stage_two   ON edges (resolved_by) WHERE resolved_by IN ('flow', 'route_match', 'message_match', 'command_match');
CREATE INDEX edges_stage       ON edges (stage);

CREATE TABLE files (
  project      TEXT NOT NULL,
  path         TEXT NOT NULL,
  content_hash TEXT NOT NULL CHECK (length(content_hash) = 64),
  size         INTEGER NOT NULL CHECK (size >= 0),
  mtime        INTEGER NOT NULL,
  indexed_at   INTEGER NOT NULL,
  language     TEXT NOT NULL,
  status       TEXT NOT NULL CHECK (status IN ('parsed', 'failed', 'grammar_unavailable')),
  error        TEXT,
  PRIMARY KEY (project, path),
  CHECK ((status = 'failed') = (error IS NOT NULL))
) WITHOUT ROWID;

CREATE INDEX files_status ON files (status);

CREATE TABLE unresolved_refs (
  id               TEXT PRIMARY KEY CHECK (length(id) = 16),
  from_node        TEXT NOT NULL REFERENCES nodes (id) ON DELETE CASCADE,
  name             TEXT NOT NULL CHECK (name <> ''),
  kind             TEXT NOT NULL,
  site_path        TEXT NOT NULL,
  site_line        INTEGER NOT NULL,
  site_column      INTEGER NOT NULL,
  resolved         INTEGER NOT NULL DEFAULT 0 CHECK (resolved IN (0, 1)),
  flow_resolved    INTEGER NOT NULL DEFAULT 0 CHECK (flow_resolved IN (0, 1)),
  -- the data of the reference's kind, as on edges
  import_specifier TEXT,
  import_alias     TEXT,
  import_type_only INTEGER CHECK (import_type_only IN (0, 1)),
  mount_prefix     TEXT,
  mount_tags       TEXT,
  request_method   TEXT CHECK (request_method IN
                     ('get', 'post', 'put', 'patch', 'delete', 'head', 'options', 'trace', 'websocket')),
  request_path     TEXT,
  message_name     TEXT,
  CHECK ((kind = 'imports')  = (import_specifier IS NOT NULL)),
  CHECK (import_alias IS NULL OR kind = 'imports'),
  CHECK ((kind = 'imports')  = (import_type_only IS NOT NULL)),
  CHECK (mount_prefix IS NULL OR kind = 'mounts'),
  CHECK ((kind = 'mounts')   = (mount_tags IS NOT NULL)),
  CHECK ((kind = 'requests') = (request_method IS NOT NULL)),
  CHECK ((kind = 'requests') = (request_path IS NOT NULL)),
  CHECK ((kind = 'sends')    = (message_name IS NOT NULL))
) WITHOUT ROWID;

CREATE INDEX unresolved_refs_name ON unresolved_refs (name);
CREATE INDEX unresolved_refs_from ON unresolved_refs (from_node);

CREATE TABLE call_sites (
  id          INTEGER PRIMARY KEY,
  from_node   TEXT NOT NULL REFERENCES nodes (id) ON DELETE CASCADE,
  site_path   TEXT NOT NULL,
  site_line   INTEGER NOT NULL,
  site_column INTEGER NOT NULL,
  callee      TEXT NOT NULL CHECK (callee <> ''),
  arguments   TEXT NOT NULL DEFAULT '[]',
  UNIQUE (from_node, site_path, site_line, site_column)
);

CREATE TABLE bindings (
  id          INTEGER PRIMARY KEY,
  in_node     TEXT NOT NULL REFERENCES nodes (id) ON DELETE CASCADE,
  name        TEXT NOT NULL CHECK (name <> ''),
  site_path   TEXT NOT NULL,
  site_line   INTEGER NOT NULL,
  site_column INTEGER NOT NULL,
  shape       TEXT NOT NULL CHECK (shape IN
                ('call', 'name', 'text', 'template', 'item', 'collection', 'spread', 'literal', 'other')),
  shape_value TEXT,
  UNIQUE (in_node, name, site_path, site_line, site_column),
  CHECK ((shape = 'other') = (shape_value IS NULL))
);

CREATE INDEX bindings_name ON bindings (in_node, name);

CREATE TABLE returns (
  id          INTEGER PRIMARY KEY,
  in_node     TEXT NOT NULL REFERENCES nodes (id) ON DELETE CASCADE,
  site_path   TEXT NOT NULL,
  site_line   INTEGER NOT NULL,
  site_column INTEGER NOT NULL,
  shape       TEXT NOT NULL CHECK (shape IN
                ('call', 'name', 'text', 'template', 'item', 'collection', 'spread', 'literal', 'other')),
  shape_value TEXT,
  UNIQUE (in_node, site_path, site_line, site_column),
  CHECK ((shape = 'other') = (shape_value IS NULL))
);

CREATE TABLE inferred_types (
  node     TEXT PRIMARY KEY REFERENCES nodes (id) ON DELETE CASCADE,
  class    TEXT NOT NULL REFERENCES nodes (id) ON DELETE CASCADE,
  evidence INTEGER NOT NULL CHECK (evidence >= 1)
) WITHOUT ROWID;

CREATE TABLE reach (
  node      TEXT NOT NULL REFERENCES nodes (id) ON DELETE CASCADE,
  root_kind TEXT NOT NULL CHECK (root_kind IN ('binary', 'module', 'test')),
  root      TEXT NOT NULL REFERENCES nodes (id) ON DELETE CASCADE,
  PRIMARY KEY (node, root_kind, root)
) WITHOUT ROWID;

CREATE INDEX reach_root ON reach (root);

CREATE TABLE route_paths (
  id        INTEGER PRIMARY KEY,
  route     TEXT NOT NULL REFERENCES nodes (id) ON DELETE CASCADE,
  binary    TEXT REFERENCES nodes (id) ON DELETE CASCADE,
  method    TEXT NOT NULL CHECK (method IN
              ('get', 'post', 'put', 'patch', 'delete', 'head', 'options', 'trace', 'websocket')),
  full_path TEXT NOT NULL CHECK (full_path <> ''),
  complete  INTEGER NOT NULL CHECK (complete IN (0, 1)),
  uses_defaults INTEGER NOT NULL CHECK (uses_defaults IN (0, 1)),
  tags      TEXT NOT NULL DEFAULT '[]',
  CHECK (complete = (instr(full_path, '{?}') = 0))
);

CREATE UNIQUE INDEX route_paths_identity ON route_paths (route, ifnull(binary, ''), full_path);
CREATE INDEX route_paths_path ON route_paths (full_path);

CREATE TABLE route_path_providers (
  route_path INTEGER NOT NULL REFERENCES route_paths (id) ON DELETE CASCADE,
  provider   TEXT NOT NULL REFERENCES nodes (id) ON DELETE CASCADE,
  PRIMARY KEY (route_path, provider)
) WITHOUT ROWID;

CREATE INDEX route_path_providers_provider ON route_path_providers (provider);

CREATE TABLE unmatched_http_calls (
  id          INTEGER PRIMARY KEY,
  from_node   TEXT NOT NULL REFERENCES nodes (id) ON DELETE CASCADE,
  site_path   TEXT NOT NULL,
  site_line   INTEGER NOT NULL,
  site_column INTEGER NOT NULL,
  method      TEXT NOT NULL CHECK (method IN
                ('get', 'post', 'put', 'patch', 'delete', 'head', 'options', 'trace', 'websocket')),
  path        TEXT NOT NULL CHECK (path <> ''),
  candidates  TEXT NOT NULL DEFAULT '[]',
  CHECK (json_array_length(candidates) <> 1)
);

CREATE TABLE unmatched_messages (
  id          INTEGER PRIMARY KEY,
  from_node   TEXT NOT NULL REFERENCES nodes (id) ON DELETE CASCADE,
  site_path   TEXT NOT NULL,
  site_line   INTEGER NOT NULL,
  site_column INTEGER NOT NULL,
  direction   TEXT NOT NULL CHECK (direction IN ('send', 'receive')),
  name        TEXT NOT NULL CHECK (name <> ''),
  broker      TEXT REFERENCES nodes (id) ON DELETE CASCADE,
  candidates  TEXT NOT NULL DEFAULT '[]',
  CHECK (json_array_length(candidates) <> 1)
);

CREATE TABLE message_payloads (
  topic     TEXT NOT NULL REFERENCES nodes (id) ON DELETE CASCADE,
  node      TEXT NOT NULL REFERENCES nodes (id) ON DELETE CASCADE,
  direction TEXT NOT NULL CHECK (direction IN ('send', 'receive')),
  class     TEXT NOT NULL REFERENCES nodes (id) ON DELETE CASCADE,
  PRIMARY KEY (topic, node, direction, class)
) WITHOUT ROWID;

CREATE INDEX message_payloads_class ON message_payloads (class);

CREATE TABLE warnings (
  id      INTEGER PRIMARY KEY,
  code    TEXT NOT NULL CHECK (code IN
            ('network_name_unknown', 'link_without_shared_network', 'dependency_path_not_a_project',
             'framework_mismatch', 'framework_app_not_found', 'entry_command_mismatch',
             'flow_round_limit', 'http_call_without_link', 'message_without_link', 'command_not_found', 'dockerfile_unreadable', 'stack_named_after_folder', 'shared_stack_unused',
             'program_unknown', 'compose_value_ignored')),
  subject TEXT REFERENCES nodes (id) ON DELETE CASCADE,
  message TEXT NOT NULL CHECK (message <> '')
);

CREATE TABLE project_checkouts (
  project   TEXT PRIMARY KEY,
  branch    TEXT,
  commit_id TEXT CHECK (commit_id IS NULL OR length(commit_id) = 40),
  CHECK (branch IS NULL OR commit_id IS NOT NULL)
) WITHOUT ROWID;

-- Holds the split tokens of each node's text, not the text: split_words is an
-- application-defined function (see ST49), registered on every connection.
CREATE VIRTUAL TABLE nodes_fts USING fts5 (
  name, qualified_name, doc, signature,
  tokenize = 'unicode61'
);

CREATE TRIGGER nodes_fts_insert AFTER INSERT ON nodes BEGIN
  INSERT INTO nodes_fts (rowid, name, qualified_name, doc, signature)
  VALUES (new.rowid, split_words(new.name), split_words(new.qualified_name),
          split_words(new.doc), split_words(new.signature));
END;

CREATE TRIGGER nodes_fts_delete AFTER DELETE ON nodes BEGIN
  DELETE FROM nodes_fts WHERE rowid = old.rowid;
END;

CREATE TRIGGER nodes_fts_update AFTER UPDATE ON nodes BEGIN
  DELETE FROM nodes_fts WHERE rowid = old.rowid;
  INSERT INTO nodes_fts (rowid, name, qualified_name, doc, signature)
  VALUES (new.rowid, split_words(new.name), split_words(new.qualified_name),
          split_words(new.doc), split_words(new.signature));
END;
```

### The tables

| Table | One row per | Notes |
|---|---|---|
| `meta` | key | `format_version`, `workbench_version`, `indexed_at` ([format-version](./format-version.md)) |
| `nodes` | node, both layers | Each column is the node field, or node data field, of the same name. The comments group the data columns by data type. `kind` is not checked by the table: there are 33 kinds and the list grows with each language, and the domain types refuse an unknown kind |
| `edges` | edge, both layers | `stage` says which writer operation wrote the edge: `workspace` by `rebuild_workspace_layer`, `1` by `replace_file`, `2a` by `resolve`, and `2b`, `2d` or `2f` by `replace_analysis` for its flow, request, and message and invoke edges. It is not a field of the domain `Edge`, and no read returns it. The data of a kind has typed columns, each filled for its own kind only. A kind that gains data later gets a column in a new format version |
| `files` | file record | `size` in bytes and `mtime` in nanoseconds, both taken when the file was hashed, and `indexed_at` in nanoseconds, the start of the index that wrote the record. `error` holds the parser's message, only for `failed` |
| `unresolved_refs` | reference | `resolved` is `1` for a reference that stage 2a resolved or dropped, and `0` for one that is unresolved: the row is kept either way, and `clear_resolutions` sets it to `0` at every index ([resolving-references](./resolving-references.md)). `flow_resolved` is `1` for a reference stage 2b resolved. The kind's data has the same columns as on `edges`, for the code kinds that carry data: `imports`, `mounts`, `requests`, `sends` |
| `call_sites`, `bindings`, `returns` | call site, assignment, return | Replaced with their file. `shape_value` as in [value-encoding](./value-encoding.md) |
| `inferred_types`, `reach`, `route_paths`, `route_path_providers`, `unmatched_http_calls`, `unmatched_messages`, `message_payloads` | stage 2 record | Replaced at every index. Candidates are a JSON array of ids, never exactly one. `broker` is the external service a message's connection names, when known |
| `warnings` | warning of the last index | `subject` is `NULL` for a warning about no node |
| `project_checkouts` | project | `branch` `NULL` when on no branch; both `NULL` when not a git repository |
| `nodes_fts` | node | A full-text index over `name`, `qualified_name`, `doc` and `signature`. Its columns hold the split tokens of each text (ST49), not the text |

### What each index serves

| Index | Serves |
|---|---|
| `nodes_qualified_name` | The `scope:qualified name` form of naming a node |
| `nodes_file` | Every node of one file: `node --file`, and replacing a file |
| `edges_identity` | E6: no two edges share source, target, kind and site |
| `edges_source_kind`, `edges_target_kind` | Every walk step: the edges out of, or into, a set of nodes, by kind |
| `edges_stage_two` | Deleting the stage 2 edges at every index |
| `edges_stage` | Deleting the `workspace` edges at every index |
| `unresolved_refs_name` | Resolution: the references waiting for a name |
| `bindings_name` | Every binding of one name in one place, to tell a name bound once from one bound more than once |
| `reach_root` | Everything one root may run. The primary key serves which roots run one node |
| `route_paths_path` | `search` by full path |
| `message_payloads_class` | The event contract: which topics and queues carry a class |

### What the schema enforces

Each rule below is owned by the feature linked. The schema refuses a row that breaks it.

| Rule | How |
|---|---|
| [N1](../graph-model/names-and-paths.md#rules): names are not empty | `CHECK` on `name` and `qualified_name` |
| [N3](../graph-model/scope-and-origin.md#rules), in part: a `workspace` scope has no name, the others have one | `CHECK` on `scope_type` and `scope_name` |
| [N6](../graph-model/graph-validation.md#rules): no two nodes share an id | Primary key |
| An origin is all or nothing ([ST7](./value-encoding.md#rules)) | `CHECK` across `path` and the span columns |
| Edge data suits its kind ([edge-kinds](../graph-model/edge-kinds.md)) | `CHECK` on each data column |
| [E4](../graph-model/provenance-and-resolution.md#rules): a note only on a declared edge | `CHECK` on `note` and `provenance` |
| [E5](../graph-model/graph-validation.md#rules): both ends of an edge exist | Foreign keys, the target's checked at commit |
| [E6](../graph-model/graph-validation.md#rules): edge identity | `edges_identity` |
| [F1](../graph-model/file-records.md#rules): one record per project and path | Primary key |
| A `failed` file has a message, and only a failed one ([file-records](../graph-model/file-records.md)) | `CHECK` on `status` and `error` |
| [R1](../graph-model/unresolved-references.md#rules): a reference's `from` exists | Foreign key |
| [R3](../graph-model/unresolved-references.md#rules): no two references share an id | Primary key |
| Reference data suits its kind ([edge-kinds](../graph-model/edge-kinds.md)) | `CHECK` on each data column of `unresolved_refs` |
| [P1](../graph-model/warnings-and-checkouts.md#rules): one checkout per project | Primary key |
| [P3](../graph-model/warnings-and-checkouts.md#rules): a branch only with a commit | `CHECK` on `branch` and `commit_id` |
| [A1](../graph-model/warnings-and-checkouts.md#rules): a warning's message is not empty | `CHECK` |
| [A2](../graph-model/warnings-and-checkouts.md#rules): a warning's subject exists | Foreign key |
| [N8](../graph-model/node-kinds.md#rules), in part: a project has a language, a binary a framework, a route a method, and no other kind has them | `CHECK` on `language`, `framework` and `route_method` with `kind` |
| [N10](../graph-model/node-data.md#rules), in part: `app` only with `fastapi`; a router prefix only on a router | `CHECK` on `app` and `router_prefix` |
| [E13](../graph-model/provenance-and-resolution.md#rules): `resolved_by` only on parsed edges and on `invokes`; `flow` only on `calls` and `instantiates`; `framework`, `route_match`, `message_match` and `command_match` each on exactly their kinds | `CHECK` on `resolved_by`, `provenance` and `kind` |
| `type_only` on every import, and only on imports ([edge-kinds](../graph-model/edge-kinds.md)) | `CHECK` on `import_type_only` |
| [U2](../graph-model/analysis-records.md#rules): `complete` exactly when the path has no `{?}` | `CHECK` |
| [U3](../graph-model/analysis-records.md#rules): one route path per route, binary and full path | `route_paths_identity` |
| `requests` data, and only on `requests` | `CHECK` on `request_method` and `request_path` |
| [M1](../graph-model/analysis-records.md#rules), in part: the caller exists | Foreign key |
| [M2](../graph-model/analysis-records.md#rules), [G2](../graph-model/analysis-records.md#rules): never exactly one candidate | `CHECK` |
| [D2](../graph-model/analysis-records.md#rules): one payload per topic, node, direction and class | Primary key |
| Command data on commands only, and always | `CHECK` on the `command_` columns |
| `sends` and `invokes` data on their kinds only | `CHECK` on `message_name` and `invoke_words` |
| [C1](../graph-model/flow-records.md#rules), [L1](../graph-model/flow-records.md#rules) in part, [Y1](../graph-model/analysis-records.md#rules) in part, [H1](../graph-model/analysis-records.md#rules) in part: the nodes named exist | Foreign keys |
| [C3](../graph-model/flow-records.md#rules): one call site per node and site | `UNIQUE` |
| [L3](../graph-model/flow-records.md#rules): one binding per place, name and site | `UNIQUE` |
| [B2](../graph-model/flow-records.md#rules): one return per callable and site | `UNIQUE` |
| [B1](../graph-model/flow-records.md#rules) in part, [U5](../graph-model/analysis-records.md#rules) in part: the nodes named exist | Foreign keys |
| [Y2](../graph-model/analysis-records.md#rules): one inferred type per node | Primary key |
| [Y3](../graph-model/analysis-records.md#rules): at least one piece of evidence agreed | `CHECK` |
| [H2](../graph-model/analysis-records.md#rules): one reach record per node and root | Primary key |

Every other rule of the domain needs more than one row to decide, and `Graph::validate` checks it before anything is written.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST11 | The schema of format `2` is exactly the SQL above. Any change to it is a new format version ([ST20](./format-version.md#rules)) | Review |
| ST12 | Deleting a node never deletes the edges that end at it. A commit is refused while an edge ends at a node that does not exist, because the foreign key on `edges.target` is checked at commit | Indexer |
| ST13 | Deleting a node deletes the edges that start at it, the references, call sites, bindings and returns it holds, and every stage 2 record and warning that names it | Indexer |
| ST14 | Its three triggers keep `nodes_fts` in step with every insert, delete and update of `nodes` | Indexer |
| ST49 | `nodes_fts` holds `split_words(text)` for each of its four columns. `split_words` lowercases nothing and puts a space at every `_`, every `.`, and every case change: between a lower-case letter or digit and an upper-case letter (`InvoiceRow` becomes `Invoice Row`), and between an upper-case letter and an upper-case letter followed by a lower-case one (`HTTPServer` becomes `HTTP Server`). The `unicode61` tokenizer then folds case. The function is registered on every connection that writes, so the triggers can call it | Indexer |
| ST15 | `unresolved_refs` keeps the data of the reference's kind in the columns of the same name as on `edges`, each filled for its own kind only, so a stored reference reads back with its full `EdgeKind` | Indexer |

## Behaviour

**Creating the schema.** The script runs in an empty file without error, on the SQLite that `rusqlite`'s `bundled` feature builds.

**A refused row.** Inserting a `nodes` row with kind `binary` and no `framework` fails with a `CHECK` error. Through the port, such a row cannot be written: the domain types refuse the value first. The schema refusal is the second guard.

**An edge that loses its target.** Deleting Class `Invoice` of `shared-api` leaves the `Imports` edge from billing's `worker.py` in place (ST12). If the transaction tried to commit then, the commit would fail. [replacing-a-file](./replacing-a-file.md) deletes the stage `1` ones, and `clear_resolutions` and `replace_analysis` delete the rest, before commit.

**Updating a node.** An `UPDATE` of a row keeps its `rowid`, so the edges that point at it stay, and the update trigger replaces its entry in `nodes_fts` (ST14).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A row breaks a `CHECK`, a `UNIQUE` index or a foreign key | `StoreError::Backend`, `store failed: <message>`, with SQLite's message | `n/a` |
| A commit while an edge ends at a missing node | `StoreError::Backend`, `store failed: <message>`, with SQLite's message | `n/a` |

## Success criteria

All Unit, on SQLite only, in the adapter's tests. Each schema test creates the schema in a new file and inserts rows by SQL.

| Test | Level | Asserts |
|---|---|---|
| `schema_creates_in_an_empty_file` | Unit | `schema.sql` runs without error, and `sqlite_master`, leaving out the FTS5 shadow tables `nodes_fts_data`, `nodes_fts_idx`, `nodes_fts_docsize` and `nodes_fts_config` and the indexes named `sqlite_autoindex_*`, lists exactly the 17 tables, `nodes_fts`, the 3 triggers and the 19 named indexes above (ST11) |
| `schema_refuses_empty_name` | Unit | A node with `name` `''` is refused (N1) |
| `schema_refuses_workspace_scope_with_a_name` | Unit | `scope_type` `workspace` with `scope_name` `x` is refused (N3) |
| `schema_refuses_duplicate_node_id` | Unit | A second node with the same id is refused (N6) |
| `schema_refuses_half_an_origin` | Unit | `path` set with `start_line` `NULL` is refused (ST7) |
| `schema_refuses_edge_data_on_the_wrong_kind` | Unit | A `calls` edge with `protocol` `http` is refused; an `imports` edge with no `import_specifier` is refused |
| `schema_refuses_note_on_a_parsed_edge` | Unit | `note` with provenance `tree_sitter` is refused (E4) |
| `schema_refuses_edge_from_a_missing_node` | Unit | An edge whose `source` is no node is refused at once (E5) |
| `schema_refuses_commit_with_a_missing_target` | Unit | An edge whose `target` is no node is accepted, and the commit is refused (E5, ST12) |
| `schema_refuses_an_edge_without_a_known_stage` | Unit | An edge with `stage` `NULL` is refused, and one with `stage` `3` is refused; one with each of `workspace`, `1`, `2a`, `2b`, `2d`, `2f` is accepted (ST11) |
| `schema_refuses_duplicate_edge_identity` | Unit | Two edges with the same source, target, kind and no site are refused; two with different `site_line` are accepted (E6) |
| `schema_refuses_duplicate_file_record` | Unit | Two records for one project and path are refused (F1) |
| `schema_refuses_failed_file_without_error` | Unit | `status` `failed` with `error` `NULL` is refused, and `parsed` with an `error` too |
| `schema_refuses_reference_from_a_missing_node` | Unit | (R1) |
| `schema_refuses_duplicate_reference_id` | Unit | (R3) |
| `schema_refuses_hosts_on_the_wrong_kind` | Unit | A `nodes` row of kind `function` with `hosts` `["billing"]` is refused; a `service` row with `hosts` `["billing"]` is accepted (ST11) |
| `schema_refuses_aliases_on_the_wrong_kind` | Unit | A `nodes` row of kind `function` with `aliases` `{"net": ["billing"]}` is refused; a `service` row with that `aliases` is accepted (ST11) |
| `schema_refuses_reference_data_on_the_wrong_kind` | Unit | A `calls` reference with `import_specifier` is refused; an `imports` reference with no `import_type_only` is refused (ST15) |
| `schema_refuses_second_checkout_of_a_project` | Unit | (P1) |
| `schema_refuses_branch_without_commit` | Unit | (P3) |
| `schema_refuses_empty_warning_message` | Unit | (A1) |
| `schema_refuses_warning_about_a_missing_node` | Unit | (A2) |
| `schema_refuses_kind_data_on_other_kinds` | Unit | A `function` with `language`, a `binary` with no `framework`, a `route` with no `route_method` are each refused (N8) |
| `schema_refuses_app_without_fastapi` | Unit | `app` with `framework` `vanilla`, and `router_prefix` with `role` `app`, are refused (N10) |
| `schema_refuses_resolved_by_on_the_wrong_edge` | Unit | `resolved_by` on a `compose` `uses` edge, `flow` on `imports`, `mounts` without `framework`, `requests` without `route_match`, `sends` without `message_match`, `invokes` without `command_match` are each refused (E13) |
| `schema_refuses_type_only_off_imports` | Unit | `import_type_only` on a `calls` edge is refused |
| `schema_refuses_complete_path_with_unknown_part` | Unit | `full_path` `{?}/invoices` with `complete` `1` is refused (U2) |
| `schema_refuses_duplicate_route_path` | Unit | Two route paths with the same route, `NULL` binary and full path are refused (U3) |
| `schema_refuses_requests_data_elsewhere` | Unit | `request_path` on a `calls` edge is refused |
| `schema_refuses_unmatched_call_from_a_missing_node` | Unit | (M1) |
| `schema_refuses_exactly_one_candidate` | Unit | `candidates` `["cf04ba99fe901113"]` is refused in `unmatched_http_calls` and in `unmatched_messages` (M2, G2) |
| `schema_refuses_duplicate_payload` | Unit | (D2) |
| `schema_refuses_command_data_elsewhere` | Unit | A `command` with no `command_options`, and a `function` with `command_help`, are refused |
| `schema_refuses_sends_and_invokes_data_elsewhere` | Unit | `message_name` on `receives` and `invoke_words` on `runs` are refused |
| `schema_refuses_records_of_missing_nodes` | Unit | A call site, a binding, a return, an inferred type, a reach record and a route path provider naming no node are each refused (C1, L1, B1, Y1, H1, U5) |
| `schema_refuses_duplicate_call_site` | Unit | (C3) |
| `schema_refuses_duplicate_binding` | Unit | (L3) |
| `schema_refuses_duplicate_return` | Unit | (B2) |
| `schema_refuses_second_inferred_type` | Unit | (Y2) |
| `schema_refuses_zero_evidence` | Unit | (Y3) |
| `schema_refuses_duplicate_reach` | Unit | (H2) |
| `deleting_a_node_keeps_edges_into_it` | Unit | Deleting a node leaves an edge that ends at it (ST12) |
| `deleting_a_node_cascades` | Unit | Deleting a node deletes the edge that starts at it, its reference, call site, binding, return, inferred type, reach record and the warning about it (ST13) |
| `split_words_splits_names` | Unit | `split_words("InvoiceRow")` is `Invoice Row`, `split_words("invoice_repo")` is `invoice repo`, `split_words("billing.repo.InvoiceRepo")` is `billing repo Invoice Repo`, `split_words("HTTPServer")` is `HTTP Server` (ST49) |
| `fts_follows_insert_update_delete` | Unit | A node named `Invoice` is found by `nodes_fts MATCH 'invoice'`; after an update to `Bill` it is found by `Bill` and not `Invoice`; after a delete by neither (ST14) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| `nodes_lower_name` serves no operation of the port. Keep it for `search`, or drop it? | ST11 |
