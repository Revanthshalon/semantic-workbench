# Module: Skills: R1

Status: draft
Module id: `skills`
Capabilities: `K1` to `K3` (`K4` is deferred to Release 2)
Depends on: `configuration`
Consolidates: [capability map §K](../../capability-map.md#k-skills), [modes.md](../../modes.md#skills) (Skills), ADRs [0023](../../adrs/0023-skills-reach-ai-tools-through-links-in-the-workspace-root.md) and [0024](../../adrs/0024-claude-code-and-copilot-use-the-command-line-guided-by-a-skill.md), the parts of [ADR 0022](../../adrs/0022-ai-tools-reach-the-graph-through-utcp.md) and [usage-guide.md](../../usage-guide.md#connecting-an-ai-tool) that touch skills, [`templates/skills/workbench/SKILL.md`](../../../templates/skills/workbench/SKILL.md), [`templates/skills/python/SKILL.md`](../../../templates/skills/python/SKILL.md)

## Objective

A skill is a short written guide an AI tool loads when it needs it, the same in every mode. This module holds the text of the shared skills that Release 1 ships, `workbench` and `python`, and the links that let an AI tool find them. Claude Code and GitHub Copilot do not load UTCP manuals. They run `workbench` themselves, and the `workbench` skill tells them which command answers which question, so that skill is part of the product, not an extra (ADR 0024). `init` writes the skills into `.workbench/skills/`. `workbench skills link`, or `init --enable-shared-skills`, links each one into the AI platform's own skills folder in the workspace root, as a relative link that never overwrites anything (ADR 0023). When this module is done, Claude Code opened at the Acme Shop workspace root after `workbench init --enable-shared-skills` sees both skills, and a team's own skills and edits are never touched.

## Features

| Feature | Covers | Rules | Depends on |
|---|---|---|---|
| [skill-files](./skill-files.md) | `SharedSkill`, `SHARED_SKILLS`, the Release 1 list, the folder and `SKILL.md` format, the front matter | SK1 to SK5 | `configuration`'s [init-files](../configuration/init-files.md) |
| [workbench-skill](./workbench-skill.md) | The text of the `workbench` skill: its front matter, its sections and what each must say | SK6 to SK12, SK31, SK32 | skill-files |
| [python-skill](./python-skill.md) | The text of the `python` skill: its front matter, its sections and what each must say | SK13 to SK15 | skill-files |
| [skill-links](./skill-links.md) | `Platform`, `LinkReport`, `SkillsError`, `link_skills`: relative links in the workspace root, never overwriting, safe to run again | SK16 to SK25 | skill-files |
| [link-commands](./link-commands.md) | `workbench skills link`, `workbench init --enable-shared-skills`, `--platform` | SK26 to SK30 | skill-links |

## Shared decisions

These hold for every feature of the module. A feature repeats none of them. The [ground rules](../ground-rules/README.md) apply.

### Where the code and the text live

| Path | Holds |
|---|---|
| `templates/skills/workbench/SKILL.md` | The text of the `workbench` skill |
| `templates/skills/python/SKILL.md` | The text of the `python` skill |
| `src/config/skills.rs` | `SharedSkill`, `SHARED_SKILLS`, `Platform`, `LinkReport`, `SkillsError`, `link_skills`, and their unit tests |
| `src/adapters/driving/cli` | The two commands of [link-commands](./link-commands.md), wired to `link_skills` |
| `tests/` | The binary tests of [link-commands](./link-commands.md) |

The skills live in `src/config` because `init`, which writes them, lives there ([GR13](../ground-rules/README.md#project-structure)). `src/config/skills.rs` depends only on `std` and on `WorkspaceRoot` from [workspace-location](../configuration/workspace-location.md).

### Who writes what

| File or link | Written by | Rule |
|---|---|---|
| `.workbench/skills/<name>/SKILL.md` | `workbench init`: `configuration`'s [init-files](../configuration/init-files.md) embeds every file under `templates/` and writes it. This module specifies the skill files' content and the linking | Written only when absent, never overwritten: [IN2](../configuration/init-files.md#rules), owned by `configuration` |
| `<root>/.claude/skills/<name>` | `workbench skills link`, `workbench init --enable-shared-skills` | [SK16](./skill-links.md#rules) to [SK25](./skill-links.md#rules) |
| `<root>/.github/skills/<name>` | the same | the same |

No other command writes a skill or a link. `index`, `check` and every query leave both alone ([SK27](./link-commands.md#rules)).

### This module and `command-line`

This module depends on `configuration` only. `command-line` depends on `skills`: it wires the two commands of [link-commands](./link-commands.md) and uses `Platform` and `LinkReport`. Where link-commands relies on a `command-line` rule, such as CL6 for `--platform` values or CL21 for how the report is printed, it cites the rule by id and link, never as a Depends on. The behaviour of `init --enable-shared-skills` is owned here ([SK29](./link-commands.md#rules)); `command-line` refers to it.

### Decisions this module holds

| Point | Decision |
|---|---|
| How an AI tool finds the skills | Through links in the AI platform's own skills folder, not through the UTCP manual. Why: AI platforms already load skills from folders of their own, and whether a manual can carry anything but tools was never confirmed (ADR 0023). The manual lists tools only |
| Where the links are made | In the workspace root, one per skill and platform. Why: links in each project would put links into a folder outside that project's repository, and links in the home folder would clash between two workspaces (ADR 0023) |
| How a link points | Relative, `../../.workbench/skills/<name>`. Why: it works on any machine the workspace is cloned to, so a team may commit the links |
| Opt-in | Only `skills link` and `init --enable-shared-skills` make links. Why: making links writes outside `.workbench/`. A setting linked by `index` would make the graph command change files that are not the graph (ADR 0023) |
| A command besides `init` | `skills link` exists because `init` refuses an existing configuration, so `init` alone could never serve a teammate or a skill added later (ADR 0023) |
| How Claude Code and GitHub Copilot reach the graph | They run `workbench` with `--json`, guided by the `workbench` skill. Why: they speak MCP and run shell commands, and do not load UTCP manuals. A UTCP-to-MCP bridge or an MCP adapter would be a second thing to build or install (ADR 0024) |
| What keeps that path safe | The AI tool writes the command line itself, so the manual's argument patterns do not apply. Every query command only reads ([X1](../ground-rules/read-only-queries.md#rules)), and the `workbench` skill forbids the commands that write ([SK11](./workbench-skill.md#rules)) |
| What a skill can change | Nothing a command returns. A skill is guidance for the AI tool, not configuration. No command reads a skill's text ([SK5](./skill-files.md#rules)) |
| The platforms' folders | `.claude/skills/` and `.github/skills/` are built in. A platform that moves its folder needs a new release of `workbench` |
| Who owns a skill's text | The team, once `init` has written it. `init` never overwrites it ([IN2](../configuration/init-files.md#rules)), and linking never writes inside `.workbench/` ([SK24](./skill-links.md#rules)) |
| Names in a skill | A skill names commands, flags and answer fields of other modules. A change to one of those names changes the skill text in the same change ([GR22](../ground-rules/README.md#working-rules-gr)) |

### Tech stack

No crate is added. Links are made with `std::os::unix::fs::symlink`, which exists on every supported platform ([X8](../ground-rules/no-network-supported-platforms.md#rules)). The skill text is embedded with `include_str!`. Tests use `tempfile` and, for binary tests, `assert_cmd`, both dev-dependencies listed in the [ground rules](../ground-rules/README.md#tech-stack).

### Commands

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
```

```bash
cargo test --locked config::skills::     # this module's unit tests only
```

### Testing strategy

- **Unit** tests sit in `src/config/skills.rs`. The text tests read `SHARED_SKILLS`, so they check exactly the text the binary embeds. The link tests run `link_skills` in a temporary folder made with `tempfile`.
- **Binary** tests sit in `tests/` and run `workbench` on a copy of `tests/fixtures/acme/` in a temporary folder.
- A rule marked Review is checked by a reviewer reading the skill text, and, for the `workbench` skill, by trying it with Claude Code and GitHub Copilot. A unit test covers the part of such a rule that text matching can check.

### Boundaries

- **Always:** keep the text in `templates/skills/` and embed it; make every link relative; report what is in the way and leave it there; change a skill in the same change as a command name it uses.
- **Ask first:** adding a shared skill or a platform; changing a platform's folder; changing a skill's front matter `description`.
- **Never:** overwrite, move or delete anything at a link's path; write inside `.workbench/` while linking; make a link from `index`, `check` or a query; list a skill in the UTCP manual; make a link outside the workspace root.

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The `typescript` skill: the best practices of TypeScript and Angular (`K4`) | Release 2 | TypeScript is parsed from Release 2 |
| Writing `init` and its never-overwrite rule | `configuration` ([init-files](../configuration/init-files.md), IN2) | Owner decision: `init` owns every file it writes |
| Listing skills in the UTCP manual | none: rejected | ADR 0023. The manual lists tools only ([utcp-manual](../utcp-manual/manual-document.md)) |
| Links inside each project, or in the home folder | none: rejected | ADR 0023 |
| A command that removes links | Later | Linking removes nothing. No source asks for one |
| AI platforms other than Claude Code and GitHub Copilot | Later | The two tools the team uses |

## Open questions

| Question | Blocks |
|---|---|
| Is `.github/skills/` the folder GitHub Copilot loads skills from? ADR 0023 marks it `TO_REFINE`, to confirm against Copilot's documentation | The value of `Platform::Copilot.skills_dir()` in [skill-links](./skill-links.md) |
| Do Claude Code and GitHub Copilot load a skill whose folder is a symbolic link? No source confirms it | Whether [skill-links](./skill-links.md) works at all for each platform; the roadmap's check that Claude Code answers the impact question |
| How does a workspace get the text of a newer release's shared skills? `init` never overwrites a skill (IN2), and no command refreshes one | Nothing in Release 1 |
