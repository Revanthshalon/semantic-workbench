# Feature: The `workbench` skill

Status: draft
Module: [`skills`](./README.md)
Capabilities: `K1`
Depends on: [skill-files](./skill-files.md)

## Objective

Claude Code and GitHub Copilot reach the graph by running `workbench` themselves, with `--json` (ADR 0024). The `workbench` skill is how they learn to do it: which command answers which question, where to start, how to name a node, how to read an answer, and which commands are never theirs to run. This feature fixes what that skill must say, section by section. When it is done, the text in `templates/skills/workbench/SKILL.md` has every section below in order, names every query command with `--json`, and forbids the commands that write.

## Interface

The file `templates/skills/workbench/SKILL.md`, embedded as the `SharedSkill` named `workbench` in `SHARED_SKILLS` ([skill-files](./skill-files.md#interface)) and written by `init` to `.workbench/skills/workbench/SKILL.md`.

Its front matter, exactly:

```markdown
---
name: workbench
description: Query the Semantic Workbench graph of this workspace with the `workbench` command. Use it before reading many files, before changing shared code, and to find what calls what across projects, services and topics.
---
```

Its sections, in this order:

| Heading | Says |
|---|---|
| `# Workbench` | `workbench` holds a graph of every project in the workspace: the code, the projects, the services that run them, and the links between them (HTTP calls, topics, queues, databases). Ask it before opening files one by one. Every command in the skill only reads. Always add `--json`, and read the JSON it prints |
| `## Start here` | Run `workbench explore "<question in plain words>" --json` first for any question about how something works. One call returns the source of the relevant code, how it connects across projects, and what a change would affect |
| `## Which command for which question` | The command table below |
| `## Naming a node` | The two ways to name a node, and what to do with several matches |
| `## Before changing code` | The three steps below |
| `## Reading an answer` | How a step is known, `freshness`, `truncated`, and the error that says the graph is missing |
| `## Never` | The commands the AI tool never runs, and never guessing a link |

The command table, one row per question:

| Question | Command |
|---|---|
| How does X work? Where is X? | `workbench explore "<question>" --json` |
| Find something by name | `workbench query <text> --kind <kind> --project <id> --json` |
| Show one thing, with its source | `workbench node <node> --json` |
| Show part of a file | `workbench node --file <project>:<path> --offset <n> --limit <n> --json` |
| What calls this? What does it call? | `workbench callers <node> --json`, `workbench callees <node> --json` |
| What breaks if I change this? | `workbench impact <node> --json` |
| Which tests should I run? | `workbench impact <node> --tests --json` |
| What is it connected to (networks, links, topics)? | `workbench neighbors <node> --json` |
| How do the projects depend on each other? | `workbench deps --json` |
| Which files are indexed, failed or unreached? | `workbench files --json`, with `--failed` or `--unreached` |
| Is the graph current? | `workbench status --json` |

The command to find a node by name is `workbench query`; its use case and UTCP tool are named `search` ([search](../queries/search.md)). The commands, their flags and their answers are owned by the [`queries`](../queries/query-results.md) and [`command-line`](../command-line/command-tree.md) modules. This skill quotes them.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| SK6 | The skill's front matter is exactly `name: workbench` and the `description` given under Interface | Review |
| SK7 | The skill has the seven headings under Interface, in that order, and no other `#` or `##` heading | Review |
| SK8 | `## Start here` shows `workbench explore "<question in plain words>" --json` as its first command and tells the AI tool to start with it for any question about how something works | Review |
| SK9 | The skill tells the AI tool to always add `--json`. Every query command it shows for the AI tool to run carries `--json` | Review |
| SK10 | `## Which command for which question` has the eleven rows of the command table under Interface, with those commands. It names every query command: `explore`, `query`, `node`, `node --file`, `callers`, `callees`, `impact`, `impact --tests`, `neighbors`, `deps`, `files` and `status` | Review |
| SK11 | `## Never` says never to run `workbench index`, `init`, `check` or `skills link` on its own, because they are the user's to run. It also says not to guess a link between services: when an HTTP call or a topic is missing from the graph, the answer or `status` names the missing `links` entry, and the AI tool suggests it to the user | Review |
| SK12 | `## Naming a node` gives the form `<scope>:<qualified name>`, with the example `shared-api:shared_api.models.Invoice` and the scope being a project id, or a stack's Compose name for a service; the 16-character id from an earlier answer, with the example `9f2c41d07ab35e18`; and, when an answer lists several matches, to pick one and ask again with it | Review |
| SK31 | `## Before changing code` says, as numbered steps: run `workbench impact <node> --json` and read every project, API and event contract and service it names; run `workbench impact <node> --tests --json` and run the tests it lists; a change to a model in a shared library can break other repositories, whose callers the API contract names | Review |
| SK32 | `## Reading an answer` says: each step says how it is known (read from source, from a manifest or compose file, written by hand, and which rule resolved it), `flow` means it rests on every caller agreeing, and a declared link deserves less trust than a call read from source; when `freshness` shows `changed_files` or `new_files` above `0`, tell the user to run `workbench index` and never run it; `truncated` says what a budget left out, so ask a narrower question rather than repeat; an error that says to run `workbench index` means the graph is missing, so tell the user. The field names are `Freshness::changed_files`, `Freshness::new_files` and `Answer::truncated` of [query-results](../queries/query-results.md); the error is `StoreError::NotIndexed` of [store-port](../storage/store-port.md), whose text is not yet set | Review |

## Behaviour

**Claude Code at the Acme Shop root.** After `workbench init --enable-shared-skills` in `~/acme/workspace`, Claude Code opened there loads the skill from `.claude/skills/workbench/SKILL.md`. Asked "what breaks if I change `Invoice` in `shared-api`?", it runs `workbench explore "what breaks if I change Invoice in shared-api" --json`, then `workbench impact shared-api:shared_api.models.Invoice --json` (SK8, SK10, SK12, SK31).

**A stale graph.** An answer's `freshness` lists changed files. The AI tool tells the user to run `workbench index`. It does not run it (SK11, SK32). Freshness is owned by [freshness](../queries/freshness.md).

**A missing link.** `status` warns that billing calls ledger over HTTP with no `links` entry. The AI tool suggests the entry to the user and does not invent the link (SK11).

**A team's edits.** The team may change the text of its copy in `.workbench/skills/workbench/`. The rules here hold for the text `workbench` ships, not for a team's copy.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `workbench_skill_front_matter` | Unit | The front matter of the `workbench` skill's text holds `name: workbench` and exactly the `description` under Interface (SK6) |
| `workbench_skill_has_its_sections_in_order` | Unit | The `#` and `##` headings of the text are, in order, `# Workbench`, `## Start here`, `## Which command for which question`, `## Naming a node`, `## Before changing code`, `## Reading an answer`, `## Never`, and no others (SK7) |
| `workbench_skill_starts_with_explore` | Unit | The first fenced code block under `## Start here` holds exactly `workbench explore "<question in plain words>" --json` (SK8) |
| `workbench_skill_query_commands_carry_json` | Unit | The text holds `Always add \`--json\``, and every code span or code line under `## Start here` and `## Which command for which question` that starts with `workbench ` holds `--json` (SK9) |
| `workbench_skill_names_every_query_command` | Unit | Under `## Which command for which question` the text holds each of `workbench explore`, `workbench query`, `workbench node <node>`, `workbench node --file`, `workbench callers`, `workbench callees`, `workbench impact <node> --json`, `workbench impact <node> --tests --json`, `workbench neighbors`, `workbench deps`, `workbench files` and `workbench status` (SK10) |
| `workbench_skill_forbids_the_write_commands` | Unit | Under `## Never` the text names `workbench index`, `init`, `check` and `skills link`, and holds `links` (SK11) |
| `workbench_skill_explains_naming_a_node` | Unit | Under `## Naming a node` the text holds `<scope>:<qualified name>`, `shared-api:shared_api.models.Invoice` and `9f2c41d07ab35e18` (SK12) |
| `workbench_skill_lists_steps_before_changing_code` | Unit | Under `## Before changing code` the text holds `workbench impact <node> --json`, then `workbench impact <node> --tests --json`, and `shared library` (SK31) |
| `workbench_skill_explains_reading_an_answer` | Unit | Under `## Reading an answer` the text holds `freshness`, `new_files`, `truncated`, `flow` and `workbench index` (SK32) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| What each command returns and the names of its answer fields | `queries` | This skill quotes them. A rename there changes this text in the same change ([GR22](../ground-rules/README.md#working-rules-gr)) |
| The UTCP manual's tools and their defaults | `utcp-manual` | AI tools that speak UTCP load the manual, not this skill. The command line's own defaults apply on this path (ADR 0024) |

## Open questions

| Question | Blocks |
|---|---|
| The skill's text is to be tuned by trying it with Claude Code and GitHub Copilot. What try, on which question, counts as passing, and where is its result recorded? No source sets it | Marking this feature implemented; the final text |
| `## Never` lists `index`, `init`, `check` and `skills link`. Should it also list `manual`, which writes nothing but is not a query? | SK11 |
| What is the exact text of the `NotIndexed` error that tells the user to run `workbench index`? It is open in [store-port](../storage/store-port.md). The skill describes the error by what it says, so its wording must match once set | SK32 |
