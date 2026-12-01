# Feature: Read-only queries

Status: approved
Module: [`ground-rules`](./README.md)
Capabilities: `X1`
Depends on: none

## Objective

The graph changes only when the user runs `workbench index`. Every query, from the command line or through a UTCP tool, reads the store and never writes to it, so an answer never triggers a re-index behind the user's back. When it is done, running any query leaves the store file byte for byte as it was.

## Interface

None.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| X1 | The graph changes only when `workbench index` is run. No query, and no UTCP tool, re-indexes. A query opens the store read-only and never writes to it. `index`, with or without `--force`, is the only command that writes the store | Command |

## Behaviour

**A query, normal case.** `workbench impact shared-api:shared_api.models.Invoice` on the indexed Acme Shop workspace opens `.workbench/graph.db` read-only, prints the answer on standard output and exits `0`. It writes nothing to the store, even when files have changed since the last index (X1). The answer's freshness says how many files changed; it does not re-index.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `queries_cannot_write` | Binary | After running the twelve UTCP templates on the indexed fixture, the store file's content hash is unchanged (X1) |

## Out of scope (deferred)

None.

## Open questions

None.
