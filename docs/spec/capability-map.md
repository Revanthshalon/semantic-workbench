# Spec map

The modules of Release 1, their features, and the order they are built in. Each module groups rows of the product [capability map](../capability-map.md) by their letter, so every spec traces back to capability ids.

The specs in this folder are the source of truth. Where a spec consolidates an older page in `docs/`, the spec wins where the two differ. Each module is a folder: `README.md` is its overview and lists its features, and each feature has its own file. Every spec is written from [TEMPLATE.md](./TEMPLATE.md).

## Modules

| Module id | Responsibility | Capabilities | Depends on | Consolidates | Specs |
|---|---|---|---|---|---|
| `ground-rules` | Behaviour every command and every module shares | X1 to X8, X10 | none | capability map §X | [ground-rules/](./ground-rules/README.md): 7 features |
| `graph-model` | Domain types, ids, Build and Graph rules | G1 to G12 | `ground-rules` | [domain-model.md](../domain-model.md), [graph-model.md](../graph-model.md), ADRs 0002, 0012, 0016, 0017 | [graph-model/](./graph-model/README.md): 19 features |
| `configuration` | Finding, reading and checking the configuration, and what `init` writes | C1 to C10, C14, C15 | `graph-model` | [configuration-guide.md](../configuration-guide.md) | [configuration/](./configuration/README.md): 14 features |
| `storage` | The store port, SQLite, `MemoryStore` | S1 to S3 | `graph-model` | [storage-model.md](../storage-model.md), ADR 0006 | [storage/](./storage/README.md): 17 features |
| `skills` | The shared skills and their links in the workspace root | K1 to K3 | `configuration` | [modes.md](../modes.md), ADRs 0023, 0024 | [skills/](./skills/README.md): 5 features |
| `workspace-indexing` | Projects, binaries, dependencies, compose, Dockerfiles, networks, links | W1 to W9, W13, W16, W15 (command words and scripts), C14, G10, I16 (the decision) | `configuration`, `storage` | [example-workspace.md](../example-workspace.md) | [workspace-indexing/](./workspace-indexing/README.md): 15 features |
| `code-indexing` | Python parsing, resolution, flow, FastAPI, pytest, reach | I1 to I6, I10, I14 to I23 (I16: the Python probe), W11, W14, W15 (matching), C15 (what it does) | `workspace-indexing` | [python-parsing.md](../python-parsing.md) | [code-indexing/](./code-indexing/README.md): 28 features |
| `queries` | The use cases behind `explore`, `node`, `query` (use case `search`), `callers`, `callees`, `impact`, `neighbors`, `files`, `deps`, `status` | Q1 to Q7, Q10 to Q14 | `storage`, `code-indexing` | [usage-guide.md](../usage-guide.md) | [queries/](./queries/README.md): 17 features |
| `command-line` | The `workbench` commands, the full `index` run, the `manual` command, and installation | U1 to U8, U11, M1 | `queries`, `configuration`, `skills`, `utcp-manual`, `workspace-indexing`, `code-indexing`, `storage` | [usage-guide.md](../usage-guide.md) | [command-line/](./command-line/README.md): 7 features |
| `utcp-manual` | The UTCP manual and its tool list, as a library (the `manual` command that prints it is in `command-line`, M1) | M2, M3, M5, M6, M8 | `graph-model` | [utcp-manual.md](../utcp-manual.md) | [utcp-manual/](./utcp-manual/README.md): 4 features |

Operational support (O, Release 3) gets its own module when Release 3 is specified.

## Build order

`ground-rules`, then `graph-model`, then `configuration` and `storage`, then `skills` and `workspace-indexing`, then `code-indexing`, then `queries`, then `utcp-manual`, then `command-line`.

This is the [roadmap](../roadmap.md)'s order. `queries` reuses `code-indexing`'s file-change check for freshness, and its tests run on the indexed Acme Shop graph.
