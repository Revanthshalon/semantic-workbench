# Feature: Errors and rule ids

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G1` to `G8`, `G10` to `G12`
Depends on: none

## Objective

This feature defines the one error type of `src/domain`, the kinds of value that can be malformed, and the list of every rule id of the domain model. Every constructor in the module returns `DomainError`, and every rule check names a `RuleId`, so a test or a log line can name the rule that refused a value. When it is done, `RuleId`, `ValueKind` and `DomainError` exist, each rule id prints as written in the model, and a rule error's text starts with its rule id.

## Interface

`RuleId` lists every rule of this module. Adding a rule id is an Ask-first boundary.

```rust
/// Every rule id of the domain model, including the Type and Indexer rules,
/// so that a test or a log line can name any of them.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord)]
pub enum RuleId {
    N1, N2, N3, N4, N5, N6, N7, N8, N9, N10, N11, N12,
    E1, E2, E3, E4, E5, E6, E7, E8, E9, E10, E11, E12, E13,
    T1, T2, T3, T4, T5,
    F1, F2, F3, F4,
    R1, R2, R3, R4,
    C1, C2, C3,
    L1, L2, L3,
    B1, B2,
    Y1, Y2, Y3, Y4,
    H1, H2, H3,
    U1, U2, U3, U4, U5,
    M1, M2, M3,
    G1, G2, G3,
    D1, D2, D3,
    P1, P2, P3, P4,
    A1, A2, A3,
}
impl RuleId { pub fn as_str(self) -> &'static str; }   // "N1"
impl fmt::Display for RuleId { /* as_str */ }

/// The value type a malformed input was meant to become.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ValueKind {
    ProjectId, ComposeName, RelPath, ContentHash, NodeId, ReferenceId,
    Name, QualifiedName, CommitId, Line, Span,
}

#[derive(Debug, Clone, PartialEq, Eq, thiserror::Error)]
pub enum DomainError {
    /// Text that does not have the form of its value type.
    #[error("not a valid {value:?}: {input:?}: {reason}")]
    Malformed { value: ValueKind, input: String, reason: &'static str },
    /// A value that breaks a rule of the domain model.
    #[error("rule {rule}: {message}")]
    Rule { rule: RuleId, message: String },
}
```

The order of `RuleId` is the order above. `validate` sorts by it.

`ValueKind` has one value per type that can be malformed: `ProjectId`, `ComposeName`, `RelPath`, `ContentHash`, `NodeId`, `ReferenceId`, `Name`, `QualifiedName`, `CommitId`, `Line`, `Span`.

## Rules

None. This feature lists the rule ids. Each rule is owned by the feature listed in the [module overview](./README.md#features).

## Behaviour

A value is built through its constructor, or it does not exist. A newtype read from text that has the wrong form gives `DomainError::Malformed`, naming its `ValueKind`. A value that breaks a Build rule gives `DomainError::Rule`, naming the rule. The examples of each are in the features that own the types and the rules.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Text that does not have the form of its value type | `DomainError::Malformed { value: ValueKind::<Type>, input, reason }`, printed as `not a valid <Type>: "<input>": <reason>` | `n/a` |
| A value that breaks a Build rule | `DomainError::Rule { rule: RuleId::<Id>, message }`, printed as `rule <Id>: <message>` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_ids_print_as_written_in_the_model` | Unit | `RuleId::N10.to_string()` is `"N10"`, `RuleId::E13` is `"E13"` |
| `rule_error_names_its_rule` | Unit | The text of `DomainError::Rule { rule: N3, .. }` starts with `rule N3:` |

## Out of scope (deferred)

None.

## Open questions

None.
