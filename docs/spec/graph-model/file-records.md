# Feature: File records

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G8`
Depends on: [names-and-paths](./names-and-paths.md), [content-hash](./content-hash.md), [shared-enums](./shared-enums.md)

## Objective

A file record exists for each source file the indexer has read. It decides whether a file is read again, and it feeds `status` and `files`. It holds the file's content hash, its size and modification time, its language and whether it parsed. When it is done, `FileRecord` and `ParseStatus` exist, and `Graph::validate` checks that records and `File` nodes match one to one.

## Interface

| Field | Type | Meaning |
|---|---|---|
| `project` | `ProjectId` | The project the file belongs to |
| `path` | `RelPath` | From the project's root |
| `content_hash` | `ContentHash` | The hash of the file's bytes when it was read |
| `size` | number | The file's size in bytes when it was read |
| `mtime` | number | The file's modification time when it was read, in nanoseconds since 1970 UTC |
| `indexed_at` | number | When the index that last wrote this record started, in nanoseconds since 1970 UTC. It is this file's own time, not the store's: the racy-file rule compares `mtime` with it |
| `language` | `Language` | Detected from the file |
| `status` | `ParseStatus` | `Parsed`, `Failed` with a message, or `GrammarUnavailable` |

```rust
// record/file.rs. No rule of its own: public fields.
#[derive(serde::Serialize)]
pub struct FileRecord {
    pub project: ProjectId, pub path: RelPath, pub content_hash: ContentHash,
    pub size: u64, pub mtime: i64, pub indexed_at: i64, pub language: Language, pub status: ParseStatus,   // mtime and indexed_at in nanoseconds since 1970 UTC
}
#[derive(serde::Serialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum ParseStatus { Parsed, Failed { message: String }, GrammarUnavailable }
```

| Enum | Storage names, in variant order |
|---|---|
| `ParseStatus` | `parsed`, `failed`, `grammar_unavailable` |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| F1 | No two records share project and path | Graph |
| F2 | Every `File` node has a record with the same project and path, and every record has a `File` node | Graph |
| F3 | A file whose record is not `Parsed` has a `File` node and no nodes below it | Graph |
| F4 | A record with `GrammarUnavailable` is read again on the next index, even when the hash is unchanged | Indexer |

## Behaviour

The content hash decides whether a file has changed. The size and mtime let that be answered without reading the file, unless the file is racy. When a file's hash still matches, `index` writes its new size and mtime into the record, and the start time of that index as its `indexed_at`. A record that `check_file` trusts without reading the file keeps its `indexed_at`.

A file that fails to parse is not a warning; its file record holds that.

F1, F2 and F3 are checked by `Graph::validate` ([graph-validation](./graph-validation.md)). F4 is kept by the indexer, which tests it.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A finished graph that breaks F1, F2 or F3 | Not an error: `Graph::validate` returns a `RuleViolation` naming the rule | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_f1_refuses_duplicate_file_record` | Unit | `validate` returns exactly one violation, F1 |
| `rule_f2_file_node_needs_record` | Unit | `validate` returns exactly one violation, F2 |
| `rule_f3_refuses_nodes_below_unparsed_file` | Unit | `validate` returns exactly one violation, F3 |

## Out of scope (deferred)

None. Keeping the Indexer rules is deferred at module level: see [README](./README.md#out-of-scope-deferred).

## Open questions

None.
