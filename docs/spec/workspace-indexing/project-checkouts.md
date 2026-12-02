# Feature: Project checkouts

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `W13`, `G10` (reading)
Depends on: none

## Objective

Each project is its own repository, checked out on its own branch. The graph records which branch and commit each project was indexed from, so `status` can show it and the `operational-support` mode can later compare it with a release branch. This feature defines the `Git` port and reads a project's checkout from its own `.git` folder, without running `git` and without fetching anything. A project that is not a git repository, or that is on no branch, still indexes. When it is done, `DiskGit` reads a branch and commit from a loose ref, from `packed-refs`, from a detached `HEAD` and through a worktree's `.git` file, and every index writes one checkout per project.

## Interface

```rust
// src/ports/outbound/git.rs

/// Reads which version of a project is checked out.
pub trait Git {
    /// Never fails: what cannot be read is `None`.
    fn checkout(&self, project_root: &Path) -> Checkout;
}

/// What `.git` says, as text.
#[derive(Debug, Clone, PartialEq, Eq, Default)]
pub struct Checkout { pub branch: Option<String>, pub commit: Option<String> }
```

```rust
// src/adapters/driven/fs/git.rs
/// The `Git` port on the real disk.
#[derive(Debug, Clone, Copy, Default)]
pub struct DiskGit;
impl Git for DiskGit { /* ... */ }
```

```rust
// src/use_cases/index/workspace_layer.rs
/// The checkout record of one project.
pub fn project_checkout(project: ProjectId, checkout: Checkout) -> ProjectCheckout;
```

`ProjectCheckout`, `Head` and `CommitId` are defined in [warnings-and-checkouts](../graph-model/warnings-and-checkouts.md) and [names-and-paths](../graph-model/names-and-paths.md).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WG1 | A `.git/HEAD` of the form `ref: refs/heads/<name>` gives the branch `<name>`. Its commit is read from `.git/refs/heads/<name>`, else from the line of `.git/packed-refs` that names `refs/heads/<name>` | Indexer |
| WG2 | A `.git/HEAD` that holds a 40-character commit gives that commit and no branch | Indexer |
| WG3 | A `.git` that is a file, as in a worktree, is followed through its `gitdir:` line, and `HEAD` is read in the folder it names | Indexer |
| WG4 | A project folder with no `.git` gives a `Checkout` with no branch and no commit | Indexer |
| WG5 | `DiskGit` only reads files. It runs no `git` program and fetches nothing | Indexer |
| WG6 | `project_checkout` gives `head: Some(Head { commit, branch })` when the commit parses as a `CommitId`, and `head: None` otherwise | Indexer |

Every index writes the checkout of each project it indexes: rule [P4](../graph-model/warnings-and-checkouts.md#rules), which [index-workspace-layer](./index-workspace-layer.md) keeps.

## Behaviour

**On a branch.** A repository on `release-2.4`, whose `.git/refs/heads/release-2.4` holds a commit, gives `Checkout { branch: Some("release-2.4"), commit: Some(<that commit>) }` (WG1).

**Packed.** The same with no loose ref file, and `packed-refs` holding `<commit> refs/heads/release-2.4`, gives the same (WG1).

**Detached.** `HEAD` holding a commit gives `branch: None` (WG2), and `project_checkout` gives `Head { commit, branch: None }`.

**Worktree.** `.git` holding `gitdir: /repos/billing/.git/worktrees/fix` reads `HEAD` there (WG3).

**Not a repository.** A folder with no `.git` gives `Checkout::default()`, and `project_checkout` gives `head: None` (WG4, WG6). The project still indexes.

**Acme Shop.** `fixtures::acme_checkout()` ([ground-rules](../ground-rules/README.md#testing-strategy)) copies `tests/fixtures/acme/` to a temporary folder and makes `shared-api`, `billing-api`, `ledger-api` and `web-app` each a git repository on `main` with one commit. The `workspace` folder is no project and has no repository. The index writes four checkouts, each with branch `main`. The commit ids are those the helper made. The reference output, `examples/acme-shop/out/workspace.json`, holds made-up ids (the first 40 characters of the hash of the project id) that no real commit can have, so a test compares the branch and the shape of the commit, never the reference ids.

## Errors

None. What cannot be read is `None` in the `Checkout`.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_wg1_branch_and_commit_are_read` | Unit | A temporary repository on `release-2.4` gives both |
| `rule_wg1_commit_is_found_in_packed_refs` | Unit | With no loose ref file |
| `rule_wg2_detached_head_has_a_commit_and_no_branch` | Unit | `branch == None` |
| `rule_wg3_worktree_git_file_is_followed` | Unit | The branch of the worktree |
| `rule_wg4_folder_without_git_gives_an_empty_checkout` | Unit | Both `None` |
| `rule_wg6_checkout_without_a_commit_has_no_head` | Unit | `Checkout { branch: Some("main"), commit: None }` gives `head: None` |
| `acme_checkout_projects_are_on_main` | Unit | On a copy from `fixtures::acme_checkout()`, `DiskGit.checkout` of each of the four project folders gives branch `main` and a commit equal to the output of `git rev-parse HEAD` run by the test in that folder; `checkout` of the `workspace` folder gives `Checkout::default()` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Comparing a checkout with a context's release branch | R3 | The `operational-support` mode does it |
| Showing checkouts | [status](../queries/status.md) | This feature only reads them |

## Open questions

| Question | Blocks |
|---|---|
| In a worktree, branch refs live in the main repository's folder, named by the worktree's `commondir` file. Is the commit read from there? | WG3 |
| Is a relative `gitdir:` path resolved from the project folder? | WG3 |
| A branch with no commit yet (a new repository): `head: None`, as WG6 gives, or a branch with no commit, which `Head` cannot hold? | WG6 |
| A repository using SHA-256 commits (64 characters), which `CommitId` refuses | WG2, WG6 |
