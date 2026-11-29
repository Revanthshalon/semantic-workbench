# Feature: Skill files

Status: draft
Module: [`skills`](./README.md)
Capabilities: `K1`, `K3`
Depends on: `configuration`'s [init-files](../configuration/init-files.md)

## Objective

This feature fixes which shared skills Release 1 ships and the form every skill takes on disk: one folder per skill, holding a `SKILL.md` that starts with a `name` and a `description`. The text of each shared skill is embedded in the binary, and `init` writes it into `.workbench/skills/` without overwriting anything ([IN2](../configuration/init-files.md#rules)). A team owns its copy: it may edit the shared skills and add folders of its own. When it is done, `SHARED_SKILLS` holds exactly `workbench` and `python`, and each has valid front matter whose `name` matches its folder.

## Interface

```rust
// src/config/skills.rs

/// One skill that `init` writes, with its text embedded in the binary.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct SharedSkill {
    /// The skill's name, which is also its folder's name.
    pub name: &'static str,
    /// The full text of its `SKILL.md`.
    pub text: &'static str,
}

impl SharedSkill {
    /// The skill's file, relative to `.workbench/`: `skills/<name>/SKILL.md`.
    pub fn path(&self) -> PathBuf;
}

/// The shared skills of this release.
pub const SHARED_SKILLS: [SharedSkill; 2] = [
    SharedSkill { name: "workbench", text: include_str!("../../templates/skills/workbench/SKILL.md") },
    SharedSkill { name: "python",    text: include_str!("../../templates/skills/python/SKILL.md") },
];
```

`SHARED_SKILLS` embeds the same template files that [init-files](../configuration/init-files.md) embeds and writes to `.workbench/skills/<name>/SKILL.md`, so the tests here check exactly the text `init` writes. This module specifies that text; `configuration` writes it.

On disk, in the Acme Shop workspace after `init`:

```
~/acme/workspace/.workbench/skills/
├── workbench/SKILL.md
└── python/SKILL.md
```

The form of a `SKILL.md`:

```markdown
---
name: <name>
description: <one line: what the skill is for and when to load it>
---

# <Title>

<the guide, as Markdown>
```

## Rules

| Id | Rule | Enforced |
|---|---|---|
| SK1 | Release 1 ships exactly two shared skills, `workbench` and `python`. Their text is `templates/skills/workbench/SKILL.md` and `templates/skills/python/SKILL.md`, embedded with `include_str!` | Review |
| SK2 | A skill is one folder directly under `.workbench/skills/`, named after the skill, holding a file named `SKILL.md`. A shared skill is written at `.workbench/skills/<name>/SKILL.md` | Command |
| SK3 | A `SKILL.md` starts with a front matter block: a line `---`, the key `name`, the key `description`, and a closing line `---`. The guide follows as Markdown | Review |
| SK4 | The front matter's `name` equals the skill's folder name. Its `description` is one non-empty line that says what the skill is for and when to load it | Review |
| SK5 | No `workbench` command reads the text of a skill. A skill never changes what a command returns. `skills link` looks only at folder names and whether `SKILL.md` exists ([SK17](./skill-links.md#rules)) | Review |

That `init` writes a shared skill only when its file is absent, and never overwrites one, is rule [IN2](../configuration/init-files.md#rules), owned by `configuration`. That linking never writes inside `.workbench/` is [SK24](./skill-links.md#rules).

## Behaviour

**`init` in a new workspace.** `workbench init` in `~/acme/workspace` writes `.workbench/skills/workbench/SKILL.md` and `.workbench/skills/python/SKILL.md`, each holding exactly the `text` of its `SharedSkill` (SK2).

**A team's edits.** The Acme team edits `.workbench/skills/python/SKILL.md` to require `pyright`. Nothing in `workbench` writes that file again: `init` keeps it ([IN2](../configuration/init-files.md#rules)), and `skills link` only links its folder.

**A team's own skill.** The team adds `.workbench/skills/billing-conventions/SKILL.md`. It is a skill like the shared ones: `skills link` links it ([SK17](./skill-links.md#rules)). No command writes into it.

**A skill's text and the answers.** Editing or deleting a skill changes no answer of any query, `check` or `index` (SK5).

## Errors

None. Writing the files and its errors belong to [init-files](../configuration/init-files.md).

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `shared_skills_are_workbench_and_python` | Unit | The names of `SHARED_SKILLS` are exactly `workbench` and `python`, in any order (SK1) |
| `shared_skill_path_is_under_skills` | Unit | `path()` of each shared skill is `skills/workbench/SKILL.md` and `skills/python/SKILL.md` (SK2) |
| `every_shared_skill_has_front_matter` | Unit | Each `text` starts with `---\n`, has a closing `---` line, and the block between holds the keys `name` and `description` (SK3) |
| `front_matter_name_matches_folder` | Unit | Each `text`'s front matter `name` equals its `SharedSkill.name` (SK4) |
| `front_matter_description_is_one_line` | Unit | Each `description` is not empty and holds no line break (SK4) |

That `init` writes both files and keeps an edited one is tested by `init_writes_all_eight_files` and `init_fills_in_a_partial_folder` in [init-files](../configuration/init-files.md).

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The `typescript` skill (`K4`) | Release 2 | TypeScript is parsed from Release 2 |

## Open questions

| Question | Blocks |
|---|---|
| Both templates start with a `TO_REFINE: rough draft` note. Does the text Release 1 ships keep that note, or must it be gone before release? | The final text of both skills; whether a test should refuse `TO_REFINE` in `SHARED_SKILLS` |
| Do Claude Code and GitHub Copilot require or allow other front matter keys, such as `allowed-tools`? Until this is closed, SK3 requires `name` and `description` and neither allows nor forbids other keys, and SK1 fixes no order of the shared skills | SK1, SK3 |
