# Feature: Value encoding

Status: draft
Module: [`storage`](./README.md)
Capabilities: `S1`
Depends on: none (it uses the types of [graph-model](../graph-model/README.md))

## Objective

This feature says how each domain value is written into a SQLite column, and read back. Every table of the schema uses these encodings, so a value is written one way everywhere and reads back equal. Fixed sets of names are stored by the storage names the domain freezes, so a store and `examples/acme-shop/site/graph.json` spell every kind, provenance and status alike. When this feature is done, `encode.rs` writes and reads every value below exactly as listed.

## Interface

`src/adapters/driven/store/sqlite/encode.rs`, `pub(super)` functions, one pair per value type: one that writes the column text or integer, and one that reads it back into the domain value or fails with `StoreError`.

| Value | Stored as |
|---|---|
| `NodeId`, `ReferenceId` | Text, 16 lowercase hex characters: `Display`, read with `parse` |
| `ContentHash` | Text, 64 lowercase hex characters |
| A kind, a provenance, a resolution, a status, a framework, a role, a visibility, a parameter source, a language, a method, a direction, a warning code, or any other fixed set of names | Text, the `as_str` storage name of the enum that owns the set, such as `external_service`, `tree_sitter`, `self_member`, `grammar_unavailable`, `websocket` |
| `Scope` | Two columns. `scope_type`: `workspace`, `project` or `stack`. `scope_name`: the `ProjectId` or the `ComposeName`, and `NULL` for `workspace` |
| `Origin` | Five columns: `path`, `start_line`, `start_column`, `end_line`, `end_column`. All five `NULL` for `Origin::Declared` |
| `Site`, on an edge | Three columns: `site_path`, `site_line`, `site_column`. All three `NULL` for an edge with no site |
| `Line`, `Column` | Integer. Lines from 1, columns from 0 |
| `Template`: a route's local path, a router or mount prefix, a `template` shape | Text. A `Text` part as written, a `Hole(name)` as `{=name}`, an `Unknown` part as `{?}`. Neither form can occur in a literal path, so the text reads back to the same parts |
| `Shape`, on a binding or a return | Two columns: `shape`, the variant's name (`call`, `name`, `text`, `template`, `item`, `collection`, `spread`, `literal`, `other`), and `shape_value` as in the next table |
| A call site's `arguments` | Text: a JSON array, one object per argument, in order: `{"position": 0, "shape": "name", "value": "repo"}` or `{"keyword": "db", "shape": ..., "value": ...}`. `shape` and `value` are the `shape` and `shape_value` of the argument's shape. Read only whole |
| A flag (`bool`) | Integer, `0` or `1` |
| A list of text (`Vec<String>`): decorators, type parameters, tags, a service's `hosts`, a command's path and options, an `Invokes` edge's words | Text, a JSON array of strings, `[]` when empty |
| A map of text to lists of text (`BTreeMap<String, Vec<String>>`): a service's `aliases` | Text, a JSON object of arrays of strings, keys sorted, `{}` when empty |
| A list of node ids (`Candidates`) | Text, a JSON array of 16-character ids, `[]` when empty |
| A time (`indexed_at`) | Text, UTC, ISO 8601, with fractional seconds when the time has them, such as `2026-11-16T09:12:00Z` or `2026-11-16T10:00:00.5Z`. The store keeps the text; a caller that compares it with an `mtime` in nanoseconds, as `check_file` does, converts it itself ([incremental-indexing](../code-indexing/incremental-indexing.md), [freshness](../queries/freshness.md)) |
| `FileRecord::mtime`, `FileRecord::indexed_at` | Integer, nanoseconds since 1970 UTC |
| `FileRecord::size` | Integer, bytes |

`shape_value` by shape:

| Shape | `shape_value` |
|---|---|
| `Call(name)` | The name |
| `Name(name)` | The name |
| `Text(value)` | The value, with unknown parts written `{?}` |
| `Template(t)` | The template's text, as above |
| `Item { name, accessor }` | `<accessor>:<name>`, such as `values:by_id` |
| `Collection { kind, elements }` | `<kind>:` followed by a JSON array of the elements' shapes, such as `list:[...]` |
| `Spread(name)` | The name |
| `Literal(kind)` | The literal's kind: `number`, `bytes`, `bool` or `null` |
| `Other` | `NULL` |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| ST5 | A `NodeId` or `ReferenceId` is stored as its 16 lowercase hex characters, a `ContentHash` as its 64. A stored id that does not parse is an error, never skipped | Indexer |
| ST6 | A value of a fixed set of names is stored as the `as_str` storage name of its enum, and read back with that enum's `FromStr`. An unknown name is an error | Indexer |
| ST7 | A scope is two columns, an origin five, a site three, as in the table above. The columns of an origin, and of a site, are all `NULL` or all filled | Indexer |
| ST8 | A template is stored as text with a hole written `{=name}` and an unknown part written `{?}`, and reads back to the same parts. A prefix is never stored as empty text: no prefix is `NULL` | Indexer |
| ST9 | A shape is stored as its variant's name and the `shape_value` of the table above. `shape_value` is `NULL` exactly for `other`. A call site's arguments are one JSON array in argument order | Indexer |
| ST10 | A flag is `0` or `1`. A list is a JSON array, `[]` when empty, never `NULL`. A map of lists is a JSON object, `{}` when empty, never `NULL`. A time is UTC ISO 8601 text that keeps its fractional seconds | Indexer |

## Behaviour

**Acme Shop examples.**

- The containment root: `scope_type` `workspace`, `scope_name` `NULL`, and `path` and the four span columns `NULL`, since it is declared.
- Billing's route `GET /{invoice_id}`: `route_method` `get`, `route_path` `/{=invoice_id}`. Its route path's `full_path` is `/v1/invoices/{invoice_id}`, which is a record's text, not a template ([analysis-records](../graph-model/analysis-records.md)).
- An `Imports` edge from billing's `worker.py`: `provenance` `tree_sitter`, `resolved_by` `cross_project`, `import_type_only` `0`, and a site of three columns.
- The fixture's file records: `mtime` `1795478400000000000` and `indexed_at` `1795478460000000000`, one minute later, so no fixture file is racy.

**`render` is not the encoding.** `Template::render` writes a hole as `{name}`, for display. The store writes `{=name}`, so that a stored template reads back to its parts.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A stored id, hash, name, path or template does not parse | `StoreError::Domain` with the `DomainError` of the type's `parse`, `stored value refused: <domain error>` | `n/a` |
| A stored name is not in its enum's set | `StoreError::Row { table, message }`, `bad row in "<table>": <message>` | `n/a` |
| A JSON column is not the JSON its value needs | `StoreError::Row { table, message }`, `bad row in "<table>": <message>` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `node_id_column_is_16_lowercase_hex` | Unit | The containment root's id is written `cf04ba99fe901113` (ST5) |
| `bad_id_column_is_an_error` | Unit | Reading `CF04BA99FE901113` gives `StoreError::Domain` (ST5) |
| `names_round_trip_through_their_columns` | Unit | Every `NodeKindName`, `EdgeKindName`, `Resolution`, provenance, `WarningCode`, `HttpMethod` and `Language` value reads back from its column equal (ST6) |
| `unknown_name_is_an_error` | Unit | Reading `kind` `gadget` gives `StoreError::Row`, whose message starts `bad row in "nodes": ` (ST6) |
| `workspace_scope_has_no_name` | Unit | `Scope::Workspace` writes `workspace` and `NULL`; `Scope::Stack(ledger)` writes `stack` and `ledger` (ST7) |
| `declared_origin_is_five_nulls` | Unit | `Origin::Declared` writes five `NULL`s and reads back as `Declared` (ST7) |
| `template_round_trips` | Unit | `[Text("/v1/invoices/"), Hole("invoice_id"), Unknown]` writes `/v1/invoices/{=invoice_id}{?}` and reads back equal (ST8) |
| `shapes_round_trip` | Unit | One value of each of the nine shapes reads back equal; `Item { name: "by_id", accessor: Values }` writes `values:by_id`; `Other` writes `NULL` (ST9) |
| `arguments_are_one_json_array` | Unit | `process(repo)` writes `[{"position":0,"shape":"name","value":"repo"}]` (ST9) |
| `empty_list_is_brackets` | Unit | An empty `decorators` writes `[]`, and `[]` reads back empty (ST10) |
| `time_is_iso_8601_utc` | Unit | `2026-11-16T09:12:00Z` and `2026-11-16T10:00:00.5Z` each round trip unchanged (ST10) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| How is an element of a `collection` shape written inside its JSON array: as `{"shape": ..., "value": ...}` objects like an argument, or another form? No source sets it | ST9 for `Collection`, `shapes_round_trip` |
| How a `Text` part that holds `{=` or `{?}` is written. The sources say neither can occur in a literal path; is a template that holds one refused, or escaped? | ST8 for unusual input |
