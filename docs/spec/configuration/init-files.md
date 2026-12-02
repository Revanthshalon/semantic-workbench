# Feature: Init files

Status: draft
Module: [`configuration`](./README.md)
Capabilities: `C3`
Depends on: [workspace-location](./workspace-location.md), [raw-configuration](./raw-configuration.md), [validated-model](./validated-model.md)

## Objective

`workbench init` sets up a workspace in a folder: a starter configuration to fill in, a `.gitignore` for the graph file, the shared skills, and the ops files that describe each deployed context. It refuses a folder that already has a configuration, and it never overwrites a file that is already there, so a team's edits to a skill or a context are safe. When it is done, `init` writes the eight files below `.workbench/` from templates built into the binary, reports which it wrote and which it kept, and refuses a second run.

## Interface

```rust
// init.rs
/// What `init` did: the workspace root it set up, the files it wrote, and the files it found already there and left alone.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct InitReport {
    pub root: WorkspaceRoot,     // `dir`, now holding `.workbench/`
    pub written: Vec<PathBuf>,
    pub kept: Vec<PathBuf>,
}

/// Writes the workspace files below `<dir>/.workbench/`.
pub fn init(dir: &Path) -> Result<InitReport, InitError>;

#[derive(Debug, thiserror::Error)]
pub enum InitError {
    /// `<dir>/.workbench/config.yml` already exists. Nothing is written.
    #[error("\".workbench/config.yml\" already exists: nothing was written")]
    AlreadyInitialised,
    /// A file or folder `init` cannot write. Files already written stay.
    #[error("cannot write \"{path}\": {reason}")]
    Io { path: PathBuf, reason: String },
}
```

`dir` is the folder `init` runs in: the command line passes the current folder ([command-tree](../command-line/command-tree.md)). `init` returns the root it set up in `InitReport::root`, so that `init --enable-shared-skills` can hand it straight to `link_skills` ([skill-links](../skills/skill-links.md)) without calling `locate`. `init` is the one other place, besides `locate`, that builds a `WorkspaceRoot`. This is decided by the drafter of this spec, not by a source.

**The eight files**, below `<dir>/.workbench/`. `init` embeds every template it writes from `templates/` with `include_str!`, the skills' text included, so the binary needs no file at run time. This feature embeds and writes the files; the `skills` module specifies what the two skill files say. This feature does not depend on that module: it writes whatever text the templates hold.

| File | From | Content specified by |
|---|---|---|
| `config.yml` | `templates/starter.yml` | This feature |
| `.gitignore` | one line, `graph.db*` | [graph-file-ignored](../ground-rules/graph-file-ignored.md) (X6) |
| `skills/workbench/SKILL.md` | `templates/skills/workbench/SKILL.md` | [workbench-skill](../skills/workbench-skill.md) |
| `skills/python/SKILL.md` | `templates/skills/python/SKILL.md` | [python-skill](../skills/python-skill.md) |
| `ops/config.yml` | `templates/ops/config.yml` | This feature |
| `ops/contexts/testing.yml` | `templates/ops/contexts/staging.yml`, `staging` replaced by `testing` | This feature |
| `ops/contexts/staging.yml` | `templates/ops/contexts/staging.yml` | This feature |
| `ops/contexts/production.yml` | `templates/ops/contexts/staging.yml`, `staging` replaced by `production` | This feature |

**The starter configuration**, `templates/starter.yml`: `version: 1`, the `storage` block with its defaults (`backend: sqlite`, `path: .workbench/graph.db`), and one project entry in comments for the user to fill in. It is not `templates/config.yml`: that sample has invented projects, so `check` would fail on it at once.

**The ops files.** `templates/ops/config.yml` names `default_context: staging` and the three contexts `production`, `staging` and `testing`, each with its file under `contexts/`. They are written and not read in Release 1.

The resulting folder:

```
.workbench/
├── config.yml
├── .gitignore
├── skills/
│   ├── workbench/SKILL.md
│   └── python/SKILL.md
└── ops/
    ├── config.yml
    └── contexts/
        ├── production.yml
        ├── staging.yml
        └── testing.yml
```

## Rules

| Id | Rule | Enforced |
|---|---|---|
| IN1 | `init` refuses to run when `<dir>/.workbench/config.yml` exists: it returns `InitError::AlreadyInitialised` and writes nothing | Build |
| IN2 | `init` never overwrites a file that is already there. Each such file is listed in `kept` and its text is unchanged; each file written is listed in `written` | Command |
| IN3 | `init` writes exactly the eight files listed above, below `<dir>/.workbench/`, from templates embedded in the binary, creating the folders they need. It writes nothing outside `<dir>/.workbench/` | Command |
| IN4 | `ops/contexts/testing.yml` and `ops/contexts/production.yml` are `templates/ops/contexts/staging.yml` with every occurrence of the text `staging` replaced by the context's name. `ops/contexts/staging.yml` is the template as it is | Command |

[skill-files](../skills/skill-files.md) relies on IN2 for `K3`: a team's edits to a skill and its own skills are never overwritten.

## Behaviour

**A new workspace.** `cd ~/acme/workspace && workbench init` in a folder with no `.workbench/` writes the eight files; `written` lists all eight and `kept` is empty (IN3).

**The starter is to be filled in.** The starter parses, and `validate` gives one problem: [CF3](./project-list.md#rules), at least one project. `workbench check` right after `init` therefore fails until a project is added; that is the point.

**A second run.** With `.workbench/config.yml` present, `init` returns `InitError::AlreadyInitialised` and writes nothing, not even a missing skill (IN1). Linking skills in an existing workspace is `workbench skills link` ([link-commands](../skills/link-commands.md)).

**A failed write.** When `init` cannot write a file, it returns `InitError::Io` naming the path and the reason, and stops. A failed `init` leaves the files it already wrote. Running it again is safe, because it never overwrites a file (IN2).

**A partial folder.** With `.workbench/` holding only an edited `skills/python/SKILL.md`, and no `config.yml`, `init` writes the other seven files and lists `skills/python/SKILL.md` in `kept`, its text unchanged (IN2).

**The context files.** `ops/contexts/production.yml` holds `host: vm-production.internal` where the template holds `host: vm-staging.internal`, and no occurrence of `staging` (IN4).

**No graph.** `init` writes no `graph.db`; `workbench index` does.

## Errors

| Condition | Error or code | Text | Exit code |
|---|---|---|---|
| `<dir>/.workbench/config.yml` exists | `InitError::AlreadyInitialised` | `".workbench/config.yml" already exists: nothing was written` | `1` |
| A file or folder cannot be written | `InitError::Io { path, reason }` | `cannot write "<path>": <reason>` | `1` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `init_writes_all_eight_files` | Unit | In an empty temporary folder, all eight files exist below `.workbench/`, `.gitignore` among them, `written` lists the eight, `kept` is empty, and `root` is the folder (IN3, [X6](../ground-rules/graph-file-ignored.md#rules)) |
| `rule_in1_init_refuses_an_existing_configuration` | Unit | With `.workbench/config.yml` present: `InitError::AlreadyInitialised`, and no other file is created (IN1) |
| `init_reports_a_file_it_cannot_write` | Unit | With `.workbench/skills` present as a plain file, `init` returns `InitError::Io` whose `path` is below it, and the files written before it are still on disk |
| `init_fills_in_a_partial_folder` | Unit | With only an edited `skills/python/SKILL.md` present: it is in `kept`, its text is unchanged, and the other seven are in `written` (IN2) |
| `starter_parses_and_reports_no_projects` | Unit | The starter parses, and `validate` gives exactly one problem, `Cf3` at `projects` |
| `rule_in4_context_files_name_their_context` | Unit | `production.yml` and `testing.yml` contain no `staging`; `production.yml` contains `vm-production.internal`; `staging.yml` equals the template (IN4) |
| `ops_config_is_the_template` | Unit | `ops/config.yml` equals `templates/ops/config.yml` |
| `skills_are_the_templates` | Unit | Both `SKILL.md` files equal their templates |
| `init_writes_nothing_outside_dot_workbench` | Unit | After `init` in an empty temporary folder, the folder holds only `.workbench/` (IN3) |
| `init_error_texts` | Unit | `InitError::AlreadyInitialised.to_string()` is `".workbench/config.yml" already exists: nothing was written`; `InitError::Io { path: "/w/.workbench/skills", reason: "not a directory" }.to_string()` is `cannot write "/w/.workbench/skills": not a directory` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The `init` command, `--enable-shared-skills` and `--platform`, and the text it prints | `command-line` | [command-tree](../command-line/command-tree.md), [manage-output](../command-line/manage-output.md) |
| The text of the skills, and linking them for AI platforms | `skills` | [skill-files](../skills/skill-files.md), [skill-links](../skills/skill-links.md) |
| The `typescript` skill (`K4`) | Release 2 | |
| Reading and checking `ops/config.yml` and the context files (`C13`) | Release 3 | Written and not read in Release 1 |

## Open questions

| Question | Blocks |
|---|---|
| The exact text of `templates/starter.yml`. The source fixes only its parts: `version: 1`, the `storage` block, and one commented project entry | init-files |
| `init` in a folder inside an existing workspace, such as `~/acme/workspace/notes`: does it set up a second workspace there, or refuse? | init-files |
| The order of the paths in `written` and `kept`, and whether they are relative to `dir` or absolute | init-files, manage-output |
