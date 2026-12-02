# Feature: Link commands

Status: draft
Module: [`skills`](./README.md)
Capabilities: `K2`
Depends on: [skill-links](./skill-links.md)

## Objective

Linking is opt-in, and the user runs it. `workbench init --enable-shared-skills` links the skills on first setup. `workbench skills link` links them at any later time: on a teammate's machine after a clone, or after a skill is added. `init` refuses to run once a configuration exists, so it alone could never serve those cases. Both commands take `--platform claude|copilot`, repeatable, and link both platforms without it. When it is done, a user in the Acme Shop workspace can make, re-make and limit the links from the command line, and no other command ever makes one.

## Interface

```bash
workbench skills link [--platform <claude|copilot>]...
workbench init --enable-shared-skills [--platform <claude|copilot>]...
```

Both also take the flags every command takes: `--workspace <dir>` and `-v` ([command-tree](../command-line/command-tree.md)).

| Command | Workspace root | Then |
|---|---|---|
| `workbench skills link` | Found as every command finds it ([workspace-location](../configuration/workspace-location.md)) | `link_skills(root, platforms)` |
| `workbench init --enable-shared-skills` | `InitReport::root`, returned by `init` | `init` ([init-files](../configuration/init-files.md)), then, if it succeeded, `link_skills(report.root, platforms)` |

`platforms` is the list of `--platform` values, each parsed with `Platform::from_str` ([skill-links](./skill-links.md#interface)), and empty when none is given.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| SK26 | `workbench skills link` finds the workspace root, then calls `link_skills` with the `--platform` values | Command |
| SK27 | Linking is opt-in. Only `workbench skills link` and `workbench init --enable-shared-skills` make links. `init` without `--enable-shared-skills`, `check`, `index`, `manual` and every query make none | Command |
| SK28 | Without `--platform`, both platforms are linked. With it, only the platforms given are linked. Which values `--platform` accepts, that it may be repeated, and that `init` accepts it only with `--enable-shared-skills`, is [CL6](../command-line/command-tree.md#rules); a value it refuses is a usage error, exit `2` | Command |
| SK29 | `workbench init --enable-shared-skills` runs `init` in the current folder, then links with the `root` of the `InitReport` it returns as the workspace root. When `init` fails, such as when a configuration already exists, no link is made and the command exits `1` with `init`'s error | Command |
| SK30 | A path in `conflicts` does not stop the command: every other link is still made, and the conflict is printed as [CL21](../command-line/manage-output.md#rules) sets. A `SkillsError` stops the command with exit `1` ([X3](../ground-rules/exit-codes.md#rules)) | Command |

## Behaviour

**First setup.** In `~/acme/workspace`, with no `.workbench/`:

```bash
workbench init --enable-shared-skills
```

writes the eight files of `init`, then makes the four links of [skill-links](./skill-links.md#behaviour), and exits `0` (SK29).

**A teammate after a clone.** The workspace is committed with `.workbench/` and no links. The teammate runs `workbench skills link` from `~/acme/workspace`, or from any folder below it. Four links are made, and it exits `0` (SK26).

**One platform.** `workbench skills link --platform claude` makes only the `.claude/skills/` links. `--platform claude --platform copilot` is the same as no flag (SK28).

**A skill added since.** After the team adds `.workbench/skills/billing-conventions/`, `workbench skills link` links it and keeps the rest ([SK21](./skill-links.md#rules)).

**Something in the way.** The team has its own `.claude/skills/python/` folder. `workbench skills link` leaves it unchanged, makes the other links, and reports `.claude/skills/python` (SK30, [SK22](./skill-links.md#rules)).

**An unknown platform.** `workbench skills link --platform vscode` makes no link and exits `2` ([CL6](../command-line/command-tree.md#rules)).

**What is printed.** Both commands print the report in three groups, links made, links kept and conflicts, each conflict saying its path was left alone ([CL21](../command-line/manage-output.md#rules)).

**`init` where a configuration exists.** `workbench init --enable-shared-skills` in a workspace that has `.workbench/config.yml` gives `init`'s error, makes no link and exits `1`. The user runs `workbench skills link` instead (SK29).

**No workspace.** `workbench skills link` in a folder with no `.workbench/` above it, and no `--workspace` or `WORKBENCH_WORKSPACE`, gives the "no workspace found" error of [workspace-location](../configuration/workspace-location.md) and exits `1`.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| No workspace found (`skills link`) | The error of [workspace-location](../configuration/workspace-location.md) | `1` |
| A `--platform` value other than `claude` or `copilot` | A command-line error from [command-tree](../command-line/command-tree.md), naming the value | `2` |
| `init` fails (`init --enable-shared-skills`) | `init`'s error, such as `InitError::AlreadyInitialised` ([init-files](../configuration/init-files.md)) | `1` |
| Linking fails | `SkillsError::Io`, `cannot link "<path>": <reason>` ([skill-links](./skill-links.md#errors)) | `1` |

## Success criteria

Each test runs `workbench` in a new temporary folder.

| Test | Level | Asserts |
|---|---|---|
| `skills_link_links_both_platforms` | Binary | After `workbench init`, `workbench skills link` exits `0`, and `.claude/skills/python`, `.claude/skills/workbench`, `.github/skills/python` and `.github/skills/workbench` are links to `../../.workbench/skills/<name>` (SK26) |
| `skills_link_platform_claude_only` | Binary | After `workbench init`, `workbench skills link --platform claude` exits `0`, makes the two `.claude/skills/` links, and no `.github/` exists (SK28) |
| `skills_link_unknown_platform_exits_2` | Binary | After `workbench init`, `workbench skills link --platform vscode` exits `2`, and neither `.claude/` nor `.github/` exists (SK28, [CL6](../command-line/command-tree.md#rules)) |
| `skills_link_twice_changes_nothing` | Binary | A second `workbench skills link` exits `0`, and the four links have the same targets (SK26, [SK21](./skill-links.md#rules)) |
| `skills_link_reports_a_conflict` | Binary | With a folder `.claude/skills/python/` made before the run, `workbench skills link` leaves its contents unchanged, makes the other three links, and the text `.claude/skills/python` appears in its output (SK30, [CL21](../command-line/manage-output.md#rules)) |
| `skills_link_without_workspace_exits_1` | Binary | In an empty folder, with `WORKBENCH_WORKSPACE` unset, `workbench skills link` exits `1` and makes no link |
| `init_enable_shared_skills_writes_and_links` | Binary | `workbench init --enable-shared-skills` exits `0`; `.workbench/skills/workbench/SKILL.md` and `.workbench/skills/python/SKILL.md` exist, and so do the four links (SK29) |
| `init_enable_shared_skills_platform_copilot` | Binary | `workbench init --enable-shared-skills --platform copilot` exits `0`, makes the two `.github/skills/` links, and no `.claude/` exists (SK28, SK29) |
| `init_enable_shared_skills_on_existing_config_links_nothing` | Binary | With `.workbench/config.yml` present, `workbench init --enable-shared-skills` exits `1`, and neither `.claude/` nor `.github/` exists (SK29) |
| `init_without_flag_makes_no_link` | Binary | `workbench init` exits `0`, and neither `.claude/` nor `.github/` exists (SK27) |
| `check_makes_no_link` | Binary | After `workbench init`, `workbench check` makes neither `.claude/` nor `.github/`, whatever its exit code (SK27) |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Parsing the command line, `--platform`'s values and the usage error (CL6) | `command-line` ([command-tree](../command-line/command-tree.md)) | Shared by every command |
| How the report is printed: its groups, headings and stream (CL21) | `command-line` ([manage-output](../command-line/manage-output.md)) | Every command that changes files prints its report there |
| What `init` writes and when it refuses | `configuration` ([init-files](../configuration/init-files.md)) | `init` owns every file it writes ([IN2](../configuration/init-files.md#rules)) |

## Open questions

| Question | Blocks |
|---|---|
| Does `workbench skills link` load `.workbench/config.yml` or open the store, and so fail on an invalid configuration? `link_skills` needs only the workspace root, but no source says whether the command loads the configuration first. If it does not, a test `skills_link_does_not_read_the_configuration` should prove it | SK26 |
| On which stream is the report printed, and are its paths relative to the workspace root or absolute? Open in [manage-output](../command-line/manage-output.md) | `skills_link_reports_a_conflict` names no stream |
| Does `workbench skills link` exit `0` or `1` when `conflicts` is not empty? ADR 0023 says only that the path is "reported" | SK30; `skills_link_reports_a_conflict` asserts no exit code |
| When `init --enable-shared-skills` writes its files but linking then fails, it exits `1` with the files written. Is that the intended result? | SK29, SK30 |
