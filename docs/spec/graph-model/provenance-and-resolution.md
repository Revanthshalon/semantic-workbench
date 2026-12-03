# Feature: Provenance and resolution

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G7`, `G12`
Depends on: [errors-and-rule-ids](./errors-and-rule-ids.md), [edge-kinds](./edge-kinds.md)

## Objective

Every edge records where its facts came from, and every resolved edge records the rule that resolved it, so a reader can judge each step of a walk. This feature defines `Provenance`, which says where the facts came from, and `Resolution`, which says which rule connected a reference to its target. Provenance stays coarse, and `resolved_by` records the rule. When it is done, both enums exist with their storage names, and this feature defines E3 and E13, a provenance and a `resolved_by` that suit the edge's kind; [building-edges](./building-edges.md) checks them.

## Interface

### Provenance

| Value | Meaning | Kinds that carry it in Release 1 |
|---|---|---|
| `TreeSitter` | Read from source code by a parser | Every code kind |
| `Manifest` | Read from a dependency manager's files | `DependsOn` |
| `Compose` | Read from a compose file | `Runs`, `BuiltFrom`, `Joins`, `Uses`, `Invokes` |
| `Dockerfile` | Read from a Dockerfile: the command line a service runs | `Runs`, `Invokes` |
| `Declared { note }` | Written by hand in the configuration, with the free text given there, if any | `DependsOn`, `Uses`, `EntryPoint`, `Runs`, `BuiltFrom`, `ConnectsTo`, `Publishes`, `Subscribes` |
| `Scip` | Read from a SCIP index | none yet |
| `Heuristic` | Inferred, and may be wrong | none yet |

A `Contains` edge takes its provenance from the child: `Declared` for a declared child, and for a parsed child the reader that parsed it. So `Contains` takes `TreeSitter`, `Compose` or `Declared`. `Scip` and `Heuristic` are refused on every kind in Release 1. A fact the configuration supplies, such as a service's binary, is `Declared`.

Provenance storage names, in variant order: `tree_sitter`, `scip`, `manifest`, `compose`, `dockerfile`, `declared`, `heuristic`.

### How an edge was resolved

Provenance says where the facts came from. `resolved_by` says which rule connected a reference to its target. It is set on every edge made by resolving a reference, on no other edge, and it is not part of an edge's identity.

| `Resolution` | The rule |
|---|---|
| `Import` | A name the file imported |
| `SelfMember` | `self.<name>`: a member of the class around the reference |
| `SameFile` | A definition in the same file |
| `Project` | The name as a qualified name in the project |
| `CrossProject` | Another project, found through its import names |
| `ReExport` | Followed through re-exports |
| `Annotation` | The receiver's declared type |
| `LocalInference` | A local name assigned once from a class, or from a function with a `Returns` edge |
| `Inherited` | A member found in a resolved base class |
| `Flow` | The receiver is a parameter typed by its callers. Right when the workspace holds every caller |
| `Framework` | A framework profile's reference, including a pytest fixture |
| `RouteMatch` | An HTTP client call matched to a route path |
| `MessageMatch` | A producer or consumer matched to a declared topic or queue |
| `CommandMatch` | A compose command matched to a `Command` of the binary its service runs |

Resolution storage names, in the order above: `import`, `self_member`, `same_file`, `project`, `cross_project`, `re_export`, `annotation`, `local_inference`, `inherited`, `flow`, `framework`, `route_match`, `message_match`, `command_match`.

### Rust

```rust
// edge/provenance.rs
#[derive(Debug, Clone, PartialEq, Eq)]   // `serde::Serialize` by hand: the snake-case name as a string; `Declared` is "declared", and its note is written by `Edge` as `note`
pub enum Provenance { TreeSitter, Scip, Manifest, Compose, Dockerfile, Declared { note: Option<String> }, Heuristic }  // E4 by type
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum Resolution {
    Import, SelfMember, SameFile, Project, CrossProject, ReExport, Annotation,
    LocalInference, Inherited, Flow, Framework, RouteMatch, MessageMatch, CommandMatch,
}
```

## Rules

| Id | Rule | Enforced |
|---|---|---|
| E3 | The provenance suits the kind, as in the provenance table | Build |
| E4 | `note` appears only on a `Declared` edge | Type |
| E13 | `resolved_by` is given only on a code edge with provenance `TreeSitter` or `Scip`, and on `Invokes` (provenance `Compose` or `Dockerfile`). `Flow` is given only on `Calls` and `Instantiates`. `Framework` is given only on `Mounts`, `Handles` and `Injects`, and those three always have it. An `Exports` edge never has `Framework`: it keeps the `resolved_by` of the lookup step that found its target ([RS28](../code-indexing/name-lookup.md)). `RouteMatch` is given only on `Requests`, `MessageMatch` only on `Sends` and `Receives`, and `CommandMatch` only on `Invokes`, and each of those kinds always has its value | Build |

## Behaviour

E3 and E13 are checked by `Edge::new` and by `Edge::restore`, defined in [building-edges](./building-edges.md). How the constructors check them:

| Rule | Refuses |
|---|---|
| E3 | A provenance the provenance table does not give the kind. `Contains` takes `TreeSitter`, `Compose` or `Declared`. `Scip` and `Heuristic` are refused everywhere in Release 1 |
| E13 | Every clause of E13, in both directions: `Mounts` without `Framework` is refused, and so is `Framework` on `Calls` |

E4 is kept by the type: `note` is a field of `Provenance::Declared` and of no other variant.

An edge with `resolved_by: Flow` must also rest on an inferred type. That is rule [E12](./graph-validation.md#rules), checked by `Graph::validate`.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A provenance the provenance table does not give the kind | `DomainError::Rule { rule: RuleId::E3, message }`, printed as `rule E3: <message>` | `n/a` |
| A `resolved_by` that breaks a clause of E13, or a missing one that E13 requires | `DomainError::Rule { rule: RuleId::E13, message }`, printed as `rule E13: <message>` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_e3_refuses_manifest_on_runs` | Unit | `Runs` with `Manifest` is refused with E3 |
| `rule_e3_accepts_dockerfile_on_runs` | Unit | `Runs` with `Dockerfile` is accepted |
| `rule_e13_framework_kinds_need_framework` | Unit | `Handles` with `resolved_by: None` is refused with E13 |
| `rule_e13_flow_only_on_calls_and_instantiates` | Unit | `References` with `Flow` is refused with E13 |
| `rule_e13_invokes_with_compose_takes_command_match` | Unit | `Invokes`, `Compose`, `CommandMatch` is accepted |
| `rule_e13_requests_needs_route_match` | Unit | `Requests` without `RouteMatch` is refused with E13, and `RouteMatch` on `Calls` is refused with E13 |
| `rule_e13_sends_and_receives_need_message_match` | Unit | `Sends` or `Receives` without `MessageMatch` is refused with E13, and `MessageMatch` on `Calls` is refused with E13 |
| `rule_e13_invokes_needs_command_match` | Unit | `Invokes` without `CommandMatch` is refused with E13, and `CommandMatch` on `Calls` is refused with E13 |
| `rule_e13_refuses_resolution_on_compose_runs` | Unit | `Runs` with `Compose` and any `resolved_by` is refused with E13 |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| `Scip` and `Heuristic` edges | Later | No reader produces them in Release 1. E3 refuses them on every kind |

## Open questions

None.
