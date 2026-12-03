# Feature: Skill links

Status: draft
Module: [`skills`](./README.md)
Capabilities: `K2`, `K3`
Depends on: [skill-files](./skill-files.md)

## Objective

`init` writes the skills into `.workbench/skills/`, but an AI platform loads skills only from a folder of its own. This feature links every skill into that folder, in the workspace root: `.claude/skills/` for Claude Code and `.github/skills/` for GitHub Copilot. Each link is relative, so it works on any machine the workspace is cloned to and may be committed. Linking never overwrites and removes nothing: what is already at a link's path is left alone and reported, so a team's own skills are safe, and running it again only adds the skills added since. When it is done, `link_skills` on the Acme Shop workspace makes four relative links that still resolve after the folder moves, and a second run changes nothing.

## Interface

```rust
// src/config/skills.rs

/// An AI platform whose skills folder `workbench` links into.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum Platform {
    /// Claude Code.
    Claude,
    /// GitHub Copilot.
    Copilot,
}

impl Platform {
    /// Both platforms, in this order.
    pub const ALL: [Platform; 2] = [Platform::Claude, Platform::Copilot];
    /// The platform's name on the command line: `claude` or `copilot`.
    pub fn as_str(self) -> &'static str;
    /// The platform's skills folder, relative to the workspace root:
    /// `.claude/skills` or `.github/skills`.
    pub fn skills_dir(self) -> &'static str;
}

/// Parses `claude` or `copilot`. Any other text is refused.
impl FromStr for Platform { type Err = UnknownPlatform; /* ... */ }

/// Text that names no platform. Proposed: no source names the error type of `FromStr`.
#[derive(Debug, Clone, PartialEq, Eq, thiserror::Error)]
#[error("unknown platform \"{0}\": use \"claude\" or \"copilot\"")]
pub struct UnknownPlatform(pub String);

/// What one run of `link_skills` did, one path per link it considered.
#[derive(Debug, Clone, PartialEq, Eq, Default)]
pub struct LinkReport {
    /// Links made by this run. Every path in the report is relative to the workspace root, with `/` separators.
    pub linked: Vec<PathBuf>,
    /// Links that already pointed to their skill, left as they were.
    pub kept: Vec<PathBuf>,
    /// Paths that held something else, left as they were.
    pub conflicts: Vec<PathBuf>,
}

/// Linking could not read a folder or write a link.
#[derive(Debug, thiserror::Error)]
pub enum SkillsError {
    /// A file system call failed on this path.
    #[error("cannot link \"{path}\": {source}")]
    Io { path: PathBuf, source: std::io::Error },
}

/// Links every skill under `<root>/.workbench/skills/` into the skills folder
/// of each platform given, or of both when `platforms` is empty.
pub fn link_skills(root: &WorkspaceRoot, platforms: &[Platform]) -> Result<LinkReport, SkillsError>;
```

`WorkspaceRoot` is the folder that holds `.workbench/`, from [workspace-location](../configuration/workspace-location.md).

| Platform | `as_str` | `skills_dir` | Link | Its target, as written |
|---|---|---|---|---|
| `Claude` | `claude` | `.claude/skills` | `<root>/.claude/skills/<name>` | `../../.workbench/skills/<name>` |
| `Copilot` | `copilot` | `.github/skills` | `<root>/.github/skills/<name>` | `../../.workbench/skills/<name>` |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| SK16 | For each skill and each platform given, the link is at `<root>/<skills_dir>/<name>`, with `skills_dir` from the table under Interface: `.claude/skills` for `claude`, `.github/skills` for `copilot`. No link is made anywhere else: not in a project's folder, not in the home folder | Command |
| SK17 | A skill to link is an entry directly under `<root>/.workbench/skills/` that is a folder holding a file named `SKILL.md`. A shared skill and a team's own skill are linked alike. Any other entry is not linked and not reported. No skill's text is read | Command |
| SK18 | A link is a symbolic link whose target is the relative text `../../.workbench/skills/<name>`, so it resolves to the skill's folder wherever the workspace is moved or cloned | Command |
| SK19 | An empty `platforms` list means both platforms, `Platform::ALL` | Command |
| SK20 | When a link is to be made and the platform's skills folder is missing, it is created with its parents (`.claude/` or `.github/`) | Command |
| SK21 | When a symbolic link is already at a link's path and its target resolves to the skill's folder `<root>/.workbench/skills/<name>`, whether written as exactly `../../.workbench/skills/<name>`, as another relative path or as an absolute path, it is left as it is and its path is listed in `kept` ([ADR 0023](../../adrs/0023-skills-reach-ai-tools-through-links-in-the-workspace-root.md)) | Command |
| SK22 | When anything else is at a link's path (a file, a folder, a symbolic link that resolves elsewhere, or a broken link), it is left unchanged and its path is listed in `conflicts`. Linking never overwrites | Command |
| SK23 | Linking removes nothing. It never deletes, renames or replaces a file, a folder or a link, including a link to a skill that is no longer under `.workbench/skills/` | Command |
| SK24 | Linking writes only the links and the platform folders of SK20. It never writes inside `.workbench/` | Command |
| SK25 | When `<root>/.workbench/skills/` is missing, or holds no skill, `link_skills` returns an empty `LinkReport` and no error, and creates nothing | Command |

Running `link_skills` again is safe as a result of SK21 to SK23: every link from the first run is in `kept`, a skill added since is in `linked`, and nothing is removed. That `init` never overwrites a skill file is [IN2](../configuration/init-files.md#rules), owned by `configuration`.

## Behaviour

**First run, both platforms.** In `~/acme/workspace`, after `init`, `link_skills(root, &[])` makes four links and returns them in `linked`:

```
.claude/skills/python     -> ../../.workbench/skills/python
.claude/skills/workbench  -> ../../.workbench/skills/workbench
.github/skills/python     -> ../../.workbench/skills/python
.github/skills/workbench  -> ../../.workbench/skills/workbench
```

`.claude/skills/` and `.github/skills/` are created first, if missing (SK16, SK18, SK19, SK20).

**One platform.** `link_skills(root, &[Platform::Claude])` makes the two `.claude/skills/` links. `.github/skills/` is not created (SK16, SK20).

**Running again.** A second run makes no link. All four paths are in `kept` (SK21).

**A skill added since.** The team adds `.workbench/skills/billing-conventions/SKILL.md`. The next run links it for each platform, in `linked`; the other four are in `kept` (SK17, SK21).

**A folder without `SKILL.md`.** `.workbench/skills/drafts/` holds only `notes.md`. It is not linked and not reported (SK17).

**A team's own skill in the way.** The team already has its own folder `.claude/skills/python/`. It is left unchanged and its path is in `conflicts`. `.github/skills/python` is linked as usual (SK22).

**A link that resolves to the skill.** `.claude/skills/workbench` is a link to the absolute path of `<root>/.workbench/skills/workbench`. It is left unchanged and its path is in `kept` (SK21).

**A link that points elsewhere.** `.github/skills/workbench` is a link to `/opt/skills/workbench`. It is left unchanged and its path is in `conflicts` (SK22).

**A skill removed.** The team deletes `.workbench/skills/python/`. The next run does not visit `python`, and the links `.claude/skills/python` and `.github/skills/python` stay where they are, now broken (SK17, SK23).

**The workspace moves.** The team moves `~/acme/workspace` to `~/work/acme`. Each link still resolves to its skill's `SKILL.md`, because its target is relative (SK18).

**No skills folder.** In a workspace with `.workbench/` and no `skills/`, `link_skills` returns an empty report, creates no `.claude/` or `.github/`, and gives no error (SK25).

**A file system failure.** A folder cannot be read or a link cannot be made, for example because `.claude/skills/` is not writable: `link_skills` returns `SkillsError::Io` with that path.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| Reading `.workbench/skills/`, creating a platform folder or making a link fails | `SkillsError::Io { path, source }`: `cannot link "<path>": <reason>` | `n/a` |
| Text that is not `claude` or `copilot` is parsed as a platform | `UnknownPlatform`: `unknown platform "<text>": use "claude" or "copilot"` (proposed) | `n/a` |

## Success criteria

All in a temporary folder made with `tempfile`, holding `.workbench/skills/python/SKILL.md` and `.workbench/skills/workbench/SKILL.md` unless the test says otherwise.

| Test | Level | Asserts |
|---|---|---|
| `platform_names_round_trip` | Unit | `"claude"` and `"copilot"` parse to `Claude` and `Copilot`, `as_str` gives them back, and `"vscode"` gives `UnknownPlatform("vscode")`, whose text is `unknown platform "vscode": use "claude" or "copilot"` |
| `platform_skills_dirs` | Unit | `Claude.skills_dir()` is `.claude/skills` and `Copilot.skills_dir()` is `.github/skills` (SK16) |
| `links_every_skill_for_both_platforms` | Unit | With `&[]`: `python` and `workbench` under `.claude/skills/` and `.github/skills/`, four paths in `linked`, none in `kept` or `conflicts` (SK16, SK19) |
| `link_is_relative` | Unit | The target read back from `.claude/skills/python` is `../../.workbench/skills/python` (SK18) |
| `link_works_after_the_workspace_moves` | Unit | After the temporary folder is renamed, each of the four links resolves to its skill's `SKILL.md` (SK18) |
| `platform_folder_is_created` | Unit | With no `.claude/` before the run, `.claude/skills/` exists after it as a real folder (SK20) |
| `running_twice_keeps_the_links` | Unit | The second run: four paths in `kept`, none in `linked` or `conflicts` (SK21) |
| `existing_folder_is_left_alone_and_reported` | Unit | A team's own `.claude/skills/python/` folder, holding a `SKILL.md`, has the same text after the run, and its path is in `conflicts` (SK22) |
| `link_resolving_to_the_skill_is_kept` | Unit | A link `.claude/skills/workbench` whose target is the absolute path of the skill's folder keeps that target after the run, and its path is in `kept`, not in `conflicts` (SK21) |
| `link_pointing_elsewhere_is_left_alone_and_reported` | Unit | A link `.github/skills/workbench` to another target has that same target after the run, and its path is in `conflicts` (SK22) |
| `file_at_link_path_is_left_alone_and_reported` | Unit | A plain file at `.claude/skills/workbench` has the same content after the run, and its path is in `conflicts` (SK22) |
| `platform_option_limits_the_links` | Unit | With `&[Platform::Claude]`: two paths in `linked`, and no `.github/skills/` exists (SK16) |
| `new_skill_is_linked_on_the_next_run` | Unit | After a first run, a folder `billing-conventions/` with a `SKILL.md` is added under `.workbench/skills/`. The second run lists its two links in `linked` and the other four in `kept` (SK17, SK21) |
| `folder_without_skill_md_is_not_linked` | Unit | A folder `drafts/` holding only `notes.md` gets no link on either platform and is in no list of the report (SK17) |
| `link_to_removed_skill_is_not_removed` | Unit | After a first run, `.workbench/skills/python/` is deleted. After a second run, `.claude/skills/python` is still a link with target `../../.workbench/skills/python` (SK23) |
| `linking_leaves_dot_workbench_unchanged` | Unit | The paths and contents of every file under `.workbench/` are the same before and after a run (SK24) |
| `missing_skills_folder_links_nothing` | Unit | With `.workbench/` holding no `skills/`: an empty `LinkReport`, no error, and neither `.claude/` nor `.github/` exists (SK25) |
| `skills_error_io_text` | Unit | `SkillsError::Io { path: ".claude/skills/python", source: permission denied }.to_string()` is `cannot link ".claude/skills/python": permission denied` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Removing or repairing a link | Later | Linking removes nothing (SK23). No source asks for a command that does |
| Platforms other than Claude Code and GitHub Copilot | Later | The two AI tools the team uses |
| Windows, where a symbolic link needs extra rights | Later | Not supported ([X8](../ground-rules/no-network-supported-platforms.md#rules)) |

## Open questions

| Question | Blocks |
|---|---|
| In what order are the paths of each list, by platform then by name, or sorted? | `LinkReport`; the tests that compare lists |
| When `.claude/skills` or `.claude` exists as a file, not a folder, is that a conflict for each skill, or a `SkillsError`? | SK20, SK22 |
| Does `link_skills` stop at the first file system failure, leaving the links made so far, or try every link and report all failures? | `SkillsError`; SK23 |
| Is a platform given twice, such as `&[Claude, Claude]`, linked once? | SK19 |
