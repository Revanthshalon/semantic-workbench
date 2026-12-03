# Feature: Naming a node

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q2`, `Q3`, `Q4`, `Q10`, `Q12`
Depends on: [query-results](./query-results.md)

## Objective

`node`, `callers`, `callees`, `neighbors`, `impact` and `impact --tests` each start at a node the user names. A node is named by its id, or by a scope and a qualified name joined by a colon, such as `shared-api:shared_api.models.Invoice`. A name that matches several nodes is not guessed: the query lists every match and asks for a more specific name. A file is named the same way, as `<project>:<path>`. When it is done, `NodeRef::parse` turns the text into a reference and `find_node` turns the reference into exactly one node, or an error that lists the matches or names what was asked.

## Interface

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum NodeRef { Id(NodeId), Named { scope: Option<String>, qualified_name: String } }

impl NodeRef { pub fn parse(text: &str) -> Result<NodeRef, QueryError>; }

pub fn find_node<S: GraphStore>(store: &S, node: &NodeRef) -> Result<Node, QueryError>;

/// `<project>:<path>`, as `node --file` and `impact --tests --file` take it.
pub fn parse_file_ref(text: &str) -> Result<FileRef, QueryError>;
```

`find_node` reads through the store's lookups by id and by scope and qualified name ([node-lookup](../storage/node-lookup.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY7 | Text of exactly sixteen hex characters is a node id, `NodeRef::Id` | Command |
| QY8 | Any other text is a name. The text before the first `:` is a scope name, a project id or a Compose name, and the rest is the qualified name. Text with no `:` is a qualified name with `scope == None`, which matches nodes in any scope | Command |
| QY54 | `parse_file_ref` splits the text at the first `:`. The part before is a `ProjectId`, the part after a `RelPath` ([names-and-paths](../graph-model/names-and-paths.md)), giving `FileRef { project, path }`. Text with no `:`, or a part that is not a valid `ProjectId` or `RelPath`, is refused | Command |
| QY9 | `find_node` returns the one node a reference names. A name that matches several nodes is `QueryError::Ambiguous`, listing every match as a `Location`, in the location order ([QY3](./query-results.md#rules)). A reference that matches none is `QueryError::NotFound`, naming the text asked | Command |

## Behaviour

**An id.** `cf04ba99fe901113` parses to `NodeRef::Id` (QY7). `find_node` returns that node, or `NotFound` when the store has no node with that id.

**A scope and a name.** `shared-api:shared_api.models.Invoice` parses to `Named { scope: Some("shared-api"), qualified_name: "shared_api.models.Invoice" }`. Only the first colon splits, so a qualified name may hold a colon (QY8). `find_node` returns Class `Invoice`.

**A scope name that is both a project and a stack.** The scope name is matched as a project id and as a Compose name. `billing-api:api` matches Binary `api` of project `billing-api` and Service `api` of stack `billing-api`, so it is `Ambiguous` with both locations (QY9).

**No scope.** `shared_api.models.Invoice` parses with `scope == None`, and matches the qualified name in every scope.

**A file.** `billing-api:src/billing/worker.py` gives `FileRef { project: billing-api, path: src/billing/worker.py }` (QY54). Whether the file exists is checked by the use case that takes it.

**Nothing.** `shared-api:shared_api.models.Nope` is `NotFound { asked: "shared-api:shared_api.models.Nope" }` (QY9).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The reference matches no node | `QueryError::NotFound { asked }` | `n/a` |
| The name matches several nodes | `QueryError::Ambiguous(Vec<Location>)`, one per match | `n/a` |
| The store fails | `QueryError::Store(error)` | `n/a` |
| `parse_file_ref` text with no `:` or an invalid part | `QueryError::BadReference { text, form: "\"<project>:<path>\"" }`, `"<text>" is not a valid reference: write "<project>:<path>"` | `n/a` |
| `NodeRef::parse` of an empty text, an empty scope (`:Invoice`) or an empty qualified name (`shared-api:`) | `QueryError::BadReference { text, form: "\"<scope>:<qualified name>\", a qualified name or a node id" }`, `"<text>" is not a valid reference: write "<scope>:<qualified name>", a qualified name or a node id` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `sixteen_hex_characters_are_an_id` | Unit | `NodeRef::parse("cf04ba99fe901113")` is `NodeRef::Id` (QY7) |
| `scope_and_name_are_split_at_the_first_colon` | Unit | `shared-api:shared_api.models.Invoice` gives scope `shared-api` and qualified name `shared_api.models.Invoice` (QY8) |
| `name_without_scope_is_allowed` | Unit | `shared_api.models.Invoice` gives `scope == None` (QY8) |
| `invoice_is_found_by_scope_and_name` | Unit | `find_node` returns Class `Invoice` (QY9) |
| `api_in_billing_api_is_ambiguous` | Unit | `billing-api:api` gives `Ambiguous` with two locations, in this order: Binary `api` of project `billing-api` (a project scope comes first), then Service `api` of stack `billing-api` (QY9) |
| `unknown_name_is_not_found` | Unit | `NotFound`, with `asked` the text given (QY9) |
| `file_ref_is_split_at_the_first_colon` | Unit | `billing-api:src/billing/worker.py` gives project `billing-api` and path `src/billing/worker.py` (QY54) |
| `file_ref_without_colon_is_refused` | Unit | `src/billing/worker.py` is refused (QY54) |
| `bad_references_are_refused_with_text` | Unit | `src/billing/worker.py` through `parse_file_ref` gives `BadReference` whose message is `"src/billing/worker.py" is not a valid reference: write "<project>:<path>"`; `:Invoice` through `NodeRef::parse` gives `BadReference` whose message is `":Invoice" is not a valid reference: write "<scope>:<qualified name>", a qualified name or a node id` (QY8) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| Whether hex is matched case-insensitively for an id | QY7's test of upper-case text |
| A qualified name that is itself sixteen hex characters is read as an id and cannot be named without a scope | Whether QY7 needs an escape |
| How a node in the `Workspace` scope, such as Network `acme-backbone`, is named with a scope, if at all | Naming workspace nodes |
