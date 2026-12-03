# Feature: Content hash

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G8`
Depends on: [errors-and-rule-ids](./errors-and-rule-ids.md)

## Objective

This feature defines the hash of a file's bytes. A file record holds it, and it decides whether a file has changed since it was last read. When it is done, `ContentHash::of` gives BLAKE3's full 256-bit hash of the bytes, and `ContentHash::parse` reads it back from 64 lowercase hex characters.

## Interface

| Type | Holds | Rule |
|---|---|---|
| `ContentHash` | The BLAKE3 hash of a file's bytes | All 256 bits, as 64 lowercase hex characters. It is never shown to a user |

```rust
/// All 256 bits of a BLAKE3 hash of a file's bytes.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
#[derive(serde::Serialize)] #[serde(into = "String")]   // 64 lowercase hex characters
pub struct ContentHash([u8; 32]);
impl ContentHash {
    pub fn of(bytes: &[u8]) -> Self;
    pub fn parse(hex: &str) -> Result<Self, DomainError>;   // 64 lowercase hex
}
```

A content hash is BLAKE3 over the file's bytes, all 32 bytes, shown as 64 lowercase hex characters. No length prefix is written.

Known value. The Rust implementation must give exactly this:

| Inputs | Result |
|---|---|
| Content hash of no bytes | `af1349b9f5f9a1a6a0404dea36dcc9499bcb25c9adc112b7cc9a93cae41f3262` |

## Rules

None.

## Behaviour

`ContentHash::of` hashes the bytes as they are, with no length prefix, unlike a node id. `parse` accepts only 64 lowercase hex characters.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| `ContentHash::parse` given text that is not 64 lowercase hex characters | `DomainError::Malformed { value: ValueKind::ContentHash, input, reason }` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `content_hash_of_empty_input_is_blake3s` | Unit | Equals BLAKE3's published hash of no bytes, `af1349b9f5f9a1a6a0404dea36dcc9499bcb25c9adc112b7cc9a93cae41f3262` |

## Out of scope (deferred)

None.

## Open questions

None.
