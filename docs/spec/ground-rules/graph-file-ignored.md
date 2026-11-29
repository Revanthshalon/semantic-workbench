# Feature: Graph file ignored

Status: approved
Module: [`ground-rules`](./README.md)
Capabilities: `X6`
Depends on: none

## Objective

The graph file is built on each machine and is never committed, while the configuration is shared through git. `init` writes a `.gitignore` inside `.workbench/` so the graph file and its SQLite side files stay out of git without the user doing anything. When it is done, a fresh `init` leaves a workspace where `git status` never shows the graph file at its default path.

## Interface

| Path | Rule |
|---|---|
| `.workbench/.gitignore` | Written by `init`. One line: `graph.db*` |
| `.workbench/config.yml` | Meant to be committed |
| `.workbench/graph.db` | The graph file, the default of `storage.path`. Not committed |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| X6 | `init` writes `.workbench/.gitignore` so the graph file is not committed. The file holds one line, `graph.db*`, which matches `graph.db`, `graph.db-wal` and `graph.db-shm`. The configuration file is meant to be committed | Command |

## Behaviour

**`init`.** `workbench init` writes `.workbench/.gitignore` with the line `graph.db*`, beside `.workbench/config.yml` (X6).

**A custom `storage.path`.** When `storage.path` puts the graph file elsewhere, `workbench` does nothing about it: the configuration guide tells the user to ignore that file themselves.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `gitignore_covers_the_store_and_its_wal_files` | Unit | The pattern in `.workbench/.gitignore` matches `graph.db`, `graph.db-wal` and `graph.db-shm` (X6) |

That `init` writes `.workbench/.gitignore` among its eight files is proven by `init_writes_all_eight_files`, owned by [configuration: init-files](../configuration/init-files.md).

## Out of scope (deferred)

None.

## Open questions

None.
