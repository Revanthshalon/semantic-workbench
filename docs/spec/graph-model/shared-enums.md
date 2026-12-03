# Feature: Shared enums

Status: draft
Module: [`graph-model`](./README.md)
Capabilities: `G5`, `G11`
Depends on: none

## Objective

This feature defines the small fieldless enums that several node kinds, edge kinds and records share: an HTTP method, a language and a dependency manager. Each has a fixed storage name, written out rather than derived, so a value is stored and read back as the same text. When it is done, every value of `HttpMethod`, `Language` and `DependencyManager` has its storage name and parses back from it.

## Interface

```rust
// common.rs, all fieldless and Copy
#[derive(serde::Serialize)] #[serde(rename_all = "snake_case")]
pub enum HttpMethod { Get, Post, Put, Patch, Delete, Head, Options, Trace, #[serde(rename = "websocket")] WebSocket }
#[derive(serde::Serialize)] #[serde(rename_all = "snake_case")]
pub enum Language { Python, TypeScript }
#[derive(serde::Serialize)] #[serde(rename_all = "snake_case")]
pub enum DependencyManager { Uv, Poetry, Npm, Pnpm, Yarn, Bun }
```

Each fieldless enum has `as_str(self) -> &'static str`, giving its storage name, and the matching `FromStr`. The storage names are written out here and in the feature that owns each other enum, not derived: every fixed set of names is stored as snake-case text (storage-model.md, "How a value is written"; SCHEMA.md), and `WebSocket` is the one value whose name is not the plain snake case of its variant.

| Enum | Storage names, in variant order |
|---|---|
| `HttpMethod` | `get`, `post`, `put`, `patch`, `delete`, `head`, `options`, `trace`, `websocket` |
| `Language` | `python`, `typescript` |

`DependencyManager`'s storage names are not listed in storage-model.md. By the snake-case rule they are `uv`, `poetry`, `npm`, `pnpm`, `yarn`, `bun`.

## Rules

None.

## Behaviour

`as_str` gives the storage name in the table above, and `FromStr` parses that name back to the same value. `HttpMethod::WebSocket` is stored as `websocket`.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `enum_names_round_trip` | Unit | Every `HttpMethod`, `Language` and `DependencyManager` value parses back from `as_str` |
| `enum_serialises_as_its_storage_name` | Unit | `serde_json::to_string` of every `HttpMethod`, `Language` and `DependencyManager` value is its `as_str` in quotes, so `HttpMethod::WebSocket` is `"websocket"`, not `"web_socket"` |

## Out of scope (deferred)

None.

## Open questions

None.
