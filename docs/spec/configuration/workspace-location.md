# Feature: Workspace location

Status: draft
Module: [`configuration`](./README.md)
Capabilities: `C1`
Depends on: [config-errors](./config-errors.md)

## Objective

Every command needs to know which workspace it works on. This feature finds the workspace root, the folder that holds `.workbench/`, from the `--workspace` flag, the `WORKBENCH_WORKSPACE` environment variable, or the current folder and its parents. Projects may sit outside the workspace root, and AI tools often run a command inside one, so the error when nothing is found says how to name the workspace. When it is done, `locate` returns the root by that order, and refuses with an error that names the flag and the variable when none of them gives one.

## Interface

```rust
// locate.rs
/// The folder that holds `.workbench/`.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct WorkspaceRoot(PathBuf);
impl WorkspaceRoot {
    pub fn path(&self) -> &Path;
    pub fn config_file(&self) -> PathBuf;   // <root>/.workbench/config.yml
}

/// Finds the workspace root. `env` is the value of `WORKBENCH_WORKSPACE`, passed in
/// so that tests need not set it. `cwd` is the current folder.
pub fn locate(flag: Option<&Path>, env: Option<&OsStr>, cwd: &Path) -> Result<WorkspaceRoot, LocateError>;

#[derive(Debug, thiserror::Error)]
pub enum LocateError {
    /// None of the flag, the variable, the current folder or its parents gives a workspace.
    #[error("no workspace found: use \"--workspace\", set \"WORKBENCH_WORKSPACE\", or run inside a folder that holds \".workbench\"")]
    NotFound,
    /// `--workspace` names a folder with no `.workbench/` folder in it.
    #[error("\"{path}\" is not a workspace: it has no \".workbench\" folder")]
    NotAWorkspace { path: PathBuf },
}
```

`WorkspaceRoot` is built only by `locate`, and by `init`, which returns the root it set up ([init-files](./init-files.md)). It checks that `.workbench/` is a folder; it does not check that `config.yml` is in it, which [loading](./loading.md) does.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WL1 | The workspace root is taken from the first of these that is given: the `--workspace` flag; the `WORKBENCH_WORKSPACE` variable; the current folder, when it holds a `.workbench/` folder; each parent of the current folder, nearest first, that holds a `.workbench/` folder | Build |
| WL2 | When `--workspace` names a folder with no `.workbench/` folder, `locate` refuses with `LocateError::NotAWorkspace` naming that folder. It does not go on to the variable or the current folder | Build |
| WL3 | When none of the sources of WL1 gives a workspace, `locate` refuses with `LocateError::NotFound`, whose text says `no workspace found` and names `--workspace` and `WORKBENCH_WORKSPACE` | Build |

## Behaviour

**From the workspace root.** In Acme Shop, `cd ~/acme/workspace && workbench status` finds `~/acme/workspace`, which holds `.workbench/` (WL1).

**From below it.** From `~/acme/workspace/notes/2024`, the nearest parent holding `.workbench/` is `~/acme/workspace`. With `.workbench/` in both `a` and `a/b`, a command run in `a/b/c` finds `a/b` (WL1).

**From a project outside the root.** Acme's projects sit beside the workspace folder. From `~/acme/billing-api` no parent holds `.workbench/`, so the command needs `--workspace ~/acme/workspace` or `WORKBENCH_WORKSPACE=~/acme/workspace`. Without either it stops with `LocateError::NotFound`, whose text names both (WL3).

**The flag wins.** With the flag, the variable and the current folder each pointing at a different workspace, the flag's is returned. With no flag, the variable's is returned (WL1).

**A flag that names no workspace.** `--workspace ~/acme/billing-api` gives `LocateError::NotAWorkspace` naming `~/acme/billing-api`, even when the current folder is a workspace (WL2).

## Errors

| Condition | Error or code | Text | Exit code |
|---|---|---|---|
| No workspace from the flag, the variable, the current folder or its parents | `LocateError::NotFound` | `no workspace found: use "--workspace", set "WORKBENCH_WORKSPACE", or run inside a folder that holds ".workbench"` | `1` |
| `--workspace` names a folder with no `.workbench/` | `LocateError::NotAWorkspace { path }` | `"<path>" is not a workspace: it has no ".workbench" folder` | `1` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `flag_wins_over_env_and_cwd` | Unit | With the flag, the variable and the current folder each at a different workspace, the flag's is returned (WL1) |
| `env_wins_over_cwd` | Unit | With no flag, the variable's workspace is returned, not the current folder's (WL1) |
| `cwd_is_used_when_it_holds_dot_workbench` | Unit | With no flag and no variable, a current folder holding `.workbench/` is returned (WL1) |
| `nearest_parent_wins` | Unit | From `a/b/c`, with `.workbench/` in `a` and in `a/b`, `a/b` is returned (WL1) |
| `config_file_is_under_dot_workbench` | Unit | `config_file()` of root `r` is `r/.workbench/config.yml` |
| `flag_without_dot_workbench_is_an_error` | Unit | `--workspace` at a folder with no `.workbench/` gives `LocateError::NotAWorkspace`, whose text for the folder `/tmp/x` is `"/tmp/x" is not a workspace: it has no ".workbench" folder`, while the current folder is a workspace (WL2) |
| `nothing_found_names_the_flag_and_the_variable` | Unit | With no flag, no variable and no `.workbench/` above the current folder, the `LocateError::NotFound` text is `no workspace found: use "--workspace", set "WORKBENCH_WORKSPACE", or run inside a folder that holds ".workbench"` (WL3) |
| `no_workspace_exits_1_and_names_the_flag` | Binary | Running a query in a temporary folder with no workspace above it exits `1`, and standard error holds `--workspace` (WL3, [X3](../ground-rules/exit-codes.md#rules)) |

The binary test runs through the command line's [wiring](../command-line/wiring.md).

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| The `--workspace` flag and reading `WORKBENCH_WORKSPACE` | `command-line` | [command-tree](../command-line/command-tree.md) defines the flag; `main` reads the variable and passes it in |

## Open questions

| Question | Blocks |
|---|---|
| `WORKBENCH_WORKSPACE` naming a folder with no `.workbench/`: is it `NotAWorkspace`, as for the flag, or does `locate` go on to the current folder? | workspace-location |
| Is an empty `WORKBENCH_WORKSPACE` treated as unset? | workspace-location |
| Is a relative `--workspace` or `WORKBENCH_WORKSPACE` resolved against `cwd`, and is the root returned as written or made absolute? | workspace-location |
