# Module: UTCP manual: R1

Status: draft
Module id: `utcp-manual`
Capabilities: `M2`, `M3`, `M5`, `M6`, `M8` (`M1`, the `manual` command, is owned by [command-line/manual-subcommand](../command-line/manual-subcommand.md))
Depends on: `graph-model` (the node and edge kind names in the tool schemas). It does not depend on `command-line`: `command-line` depends on this module
Consolidates: [utcp-manual.md](../../utcp-manual.md), [capability-map.md](../../capability-map.md) §M, [ADR 0022](../../adrs/0022-ai-tools-reach-the-graph-through-utcp.md), [ADR 0024](../../adrs/0024-claude-code-and-copilot-use-the-command-line-guided-by-a-skill.md) (what the manual is for), [ADR 0011](../../adrs/0011-mcp-modes-and-read-only-operations-over-ssh.md) (modes, as amended by ADR 0022), [modes.md](../../modes.md) §Modes, [usage-guide.md](../../usage-guide.md) §`workbench manual` and §Any AI tool that speaks UTCP

## Objective

This module is a library. It builds a UTCP manual from the tool list and a command table that it owns. The `workbench manual` command, which calls it, belongs to [command-line/manual-subcommand](../command-line/manual-subcommand.md). `workbench manual` prints a UTCP manual: one JSON document that lists the query tools of one mode. Each tool is a call template over a `workbench` query command with `--json`. An AI tool's UTCP client loads the manual and then runs `workbench` itself for each tool call, so no server sits between them and a tool gives the same answer as its command. The users are AI tools that speak UTCP. Claude Code and GitHub Copilot do not load the manual: they run `workbench` directly, guided by the `workbench` skill (ADR 0024). A tool call is a line of shell built from the AI tool's arguments, so the manual quotes every placeholder and allow-lists every argument as a second guard (M8). When the module is done, `build_manual` builds the twelve `developer-support` tools for a workspace path, `tool_specs` is empty for the two modes that have not shipped, and the command that prints the manual (in `command-line`) has what it needs. A session of tool calls cannot change the graph.

## Features

| Feature | Covers | Rules | Depends on |
|---|---|---|---|
| [manual-document](./manual-document.md) | The JSON shape and version, the tool object, the absolute workspace in every command, same bytes for same inputs | UM1 to UM6 | [argument-safety](./argument-safety.md) |
| [modes](./modes.md) | The three mode names, the default, which modes are available, the tools each mode lists | UM7 to UM10 | none |
| [argument-safety](./argument-safety.md) | Quoted placeholders, allow-list patterns, integer ranges, refusing a template or a workspace path that can break out of its quotes | UM11 to UM15 | none |
| [graph-tools](./graph-tools.md) | The twelve graph tools: name, description, input schema, call template, defaults | UM16 to UM20, UM22 | [manual-document](./manual-document.md), [modes](./modes.md), [argument-safety](./argument-safety.md) |

The rules UM21 and UM23 to UM26 belong to [command-line/manual-subcommand](../command-line/manual-subcommand.md), which owns the `manual` command. Binary-level tests named in this module's features run through that command and pass once `command-line` is built. Each feature names its own tests.

## Shared decisions

**One core, two doors.** The command line and the manual are the two doors to the same use cases. The manual is data only: it runs no query, so it cannot answer differently from the command line (ADR 0022).

**A mode is a list, not a lock.** A UTCP client runs `workbench` itself, so it can run any subcommand. What keeps every mode safe is that every command only reads ([X1](../ground-rules/read-only-queries.md)) and that the query commands open the store read-only. The tool list of a mode is a convenience, not a guard.

**The client is assumed safe (M8).** The project owner accepts that a UTCP client either checks each argument against the manual's schema before inserting it, or inserts it exactly as given. The quoting and allow-list rules of [argument-safety](./argument-safety.md) are a second guard. If a client is found to insert values unchecked, the fallbacks are listed under Out of scope.

**Tools only.** The manual lists tools and nothing else. Skills reach the AI tool through links in the workspace root ([ADR 0023](../../adrs/0023-skills-reach-ai-tools-through-links-in-the-workspace-root.md)); see the [`skills`](../skills/skill-links.md) module.

**Tool defaults belong here.** The defaults in a tool's schema are what the AI tool is told to send. They may differ from the command's own defaults, which the [`queries`](../queries/README.md) module owns, because the template always passes the value explicitly.

**Tech stack.** `serde_json` builds the manual as a plain JSON value. No UTCP crate is added. The code lives in `src/adapters/driving/utcp`, which depends on `use_cases` and `config` only (ground rules, Project structure).

**Ground rules apply.** Standard output holds only the manual ([X2](../ground-rules/output-streams.md)). Exit codes follow [X3](../ground-rules/exit-codes.md). No network ([X7](../ground-rules/no-network-supported-platforms.md)).

**Tests.** Unit tests sit beside the code. Binary tests run `workbench` on a copy of `tests/fixtures/acme/`. Examples use the Acme Shop workspace at `/home/you/acme/workspace`.

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| M4: serve the manual by URL and make the commands reachable over HTTP | Later | Brings back a process, which ADR 0022 removed |
| M7: language-server tools in `developer-support` | Later | Not designed |
| M9: the `testing-support` mode | Later | Not designed. The name is reserved and refused ([modes](./modes.md)) |
| O10: the graph tools in `operational-support` | Release 3 | The operational mode gets its own module |
| Skills in the manual | Never | ADR 0023: skills are linked into the AI platform's folder |
| An MCP adapter over the same use cases | Later | ADR 0022, ADR 0024 |
| Fallbacks if a client inserts values unchecked: node ids only, a local HTTP call template, a sandbox, dropping `search` and `explore` | Only if the M8 assumption fails | utcp-manual.md, "The solution". Base64 arguments are rejected |
| Windows and PowerShell templates | Later | X8: Windows is not supported |

## Open questions

| Question | Blocks |
|---|---|
| Check the whole manual with a real UTCP client once: it lists twelve tools, and the `impact` question of the roadmap returns all six steps of the walk. No automated test can stand in for a client | Approval of the module |
| Load path: the `cli` call template that runs `workbench manual`, or a `text` call template with `file_path` over a written file. The second is not checked against a client (TO_REFINE) | [command-line/manual-subcommand](../command-line/manual-subcommand.md) |
| The feature-level open questions are listed in each feature | Each feature |
