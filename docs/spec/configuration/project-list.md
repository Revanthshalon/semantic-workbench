# Feature: Project list

Status: draft
Module: [`configuration`](./README.md)
Capabilities: `C4`
Depends on: [raw-configuration](./raw-configuration.md)

## Objective

A project is one unit of source code with its own root folder and dependency manager. This feature defines the `projects` list: each project's id, path, language, dependency manager, import names and exclude patterns, and the type of a path that may be relative or absolute. Projects may sit outside the workspace root, but no project may sit inside another. When it is done, `Project` and `RelOrAbsPath` exist, and `validate` refuses a missing project list, a bad or repeated id, nested project paths and a path with `\`.

## Interface

**YAML fields** of each entry of `projects`. `projects` is required, with at least one entry.

| Field | Required | Default | Meaning |
|---|---|---|---|
| `id` | yes | | A stable, unique, kebab-case name. Changing it gives every node of the project a new id ([node-identity](../graph-model/node-identity.md)), so it is chosen once |
| `path` | yes | | The project's root folder, relative to the workspace root or absolute |
| `language` | yes | | The main language: `python` or `typescript`. Release 1 reads the source code of Python projects only; a TypeScript project still appears with its binaries, dependencies and links |
| `dependency_manager` | yes | | For `python`: `poetry` or `uv`. For `typescript`: `npm`, `pnpm`, `yarn` or `bun` ([CF5](./binaries-and-frameworks.md#rules)) |
| `import_names` | no | read from the project's manifest | The names other projects import this one by, such as `shared_api` for the package `acme-shared-api`. Unique across the workspace ([CF8](./cross-references.md#rules)) |
| `exclude` | no | none | Glob patterns, relative to the project, of committed files to leave out of the graph. `**` matches any number of folders |
| `dependencies` | no | discovery on, nothing declared | [local-dependencies](./local-dependencies.md) |
| `binaries` | no | none | [binaries-and-frameworks](./binaries-and-frameworks.md) |
| `links` | no | none | [runtime-links](./runtime-links.md) |
| `compose` | no | the project's compose files, if any are found | [stacks](./stacks.md) |
| `environment` | no | none | Reserved: [reserved-sections](./reserved-sections.md) |
| `lsp` | no | none | Reserved: [reserved-sections](./reserved-sections.md) |

```rust
// raw.rs
#[derive(Debug, Clone, PartialEq, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct RawProject {
    pub id: String,
    pub path: String,
    pub language: String,
    pub dependency_manager: String,
    pub import_names: Option<Vec<String>>,
    #[serde(default)] pub exclude: Vec<String>,
    pub dependencies: Option<RawDependencies>,
    #[serde(default)] pub binaries: Vec<RawBinary>,
    #[serde(default)] pub links: Vec<RawLink>,
    pub compose: Option<RawProjectStack>,
    pub environment: Option<RawEnvironment>,
    pub lsp: Option<RawLsp>,
}

// model.rs
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Project {
    pub id: ProjectId,
    pub path: RelOrAbsPath,
    pub language: Language,
    pub dependency_manager: DependencyManager,
    pub import_names: Option<Vec<String>>,   // None: read from the manifest
    pub exclude: Vec<String>,                // glob patterns, relative to the project
    pub dependencies: Dependencies,
    pub binaries: Vec<Binary>,
    pub links: Vec<Link>,
    pub compose: Option<ProjectStack>,
}

/// A path in the configuration that starts at the workspace root, or is absolute.
/// Held normalised: no `.` segment, no empty segment, no trailing `/`. `..` is kept.
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct RelOrAbsPath(String);
impl RelOrAbsPath {
    pub fn parse(input: &str) -> Result<Self, &'static str>;  // the reason; CF20 refuses `\`
    pub fn as_str(&self) -> &str;
    pub fn is_absolute(&self) -> bool;           // starts with `/`
    pub fn resolve(&self, root: &Path) -> PathBuf; // absolute as is; relative joined to root
}
impl fmt::Display for RelOrAbsPath { /* as_str */ }
```

`ProjectId`, `RelPath`, `Language` and `DependencyManager` are the domain types of [names-and-paths](../graph-model/names-and-paths.md) and [shared-enums](../graph-model/shared-enums.md). `ProjectId` is kebab-case: lowercase letters and digits, in groups joined by single hyphens. `environment` and `lsp` are read and checked for shape, and not carried into `Project`.

`RelOrAbsPath::parse` returns the reason a path is refused; `validate` turns it into a `ConfigProblem` at the field it read, with rule `Cf20` for a `\`.

### Normalising a path

Before rule CF4 compares paths, and wherever a `RelOrAbsPath` is held:

- `.` segments are dropped: `./billing/` is `billing`.
- Empty segments are dropped: `billing//api` is `billing/api`.
- A trailing `/` is dropped.
- `..` segments are kept: `../billing-api` stays `../billing-api`.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| CF3 | There is at least one project. Each project `id` is kebab-case and unique | Build |
| CF4 | No project path is the same as, or inside, another's. Paths are compared after normalising. On macOS, two paths that differ only in letter case are the same | Build |
| CF20 | Paths use `/`. A path field holding `\` is a problem. The path fields are `projects[].path`, `projects[].exclude[]`, `projects[].binaries[].entry`, `projects[].compose.files[]`, `projects[].environment.venv`, `compose[].files[]` and `storage.path` | Build |

## Behaviour

**Acme Shop.** Four projects, each beside the workspace folder: `shared-api` at `../shared-api` (python, uv), `billing-api` at `../billing-api` (python, uv), `ledger-api` at `../ledger-api` (python, poetry), `web-app` at `../web-app` (typescript, pnpm). None is inside another, and every path is relative, so the configuration works on any machine that clones the four repositories side by side.

**`import_names`.** Acme writes none: each is read from the project's `pyproject.toml` by [`workspace-indexing`](../workspace-indexing/pyproject-manifest.md). The sample writes `import_names: [shared_api]` for `shared-api`.

**`exclude`.** The sample excludes `src/billing/generated/**` and `**/*_pb2.py` from `billing-api`. An excluded file gets no node, and an import that points into it stays unresolved; the indexer applies the patterns ([file-walk](../code-indexing/file-walk.md)). That no pattern matches a binary's entry is [CF17](./README.md#rule-ids), checked by `workspace-indexing`.

**No projects.** `version: 1` alone gives one problem: CF3 at `projects`.

**A bad id.** `id: Billing` gives CF3 at `projects[0].id`. So do `-a`, `a-` and `a--b`.

**A repeated id.** Two projects with `id: billing-api` give CF3 at the second one's `id`.

**Nested paths.** `services` and `services/billing` give CF4. So do `./billing/` and `billing`, which are the same path once normalised, and `Billing` and `billing`, which are the same folder on macOS.

**A Windows path.** `path: services\billing` gives CF20 at `projects[0].path`.

## Errors

Messages are exact templates ([config-errors](./config-errors.md#messages)). `<i>` and `<j>` are list indexes.

| Condition | Error or code | Field and message | Exit code |
|---|---|---|---|
| No project | `ConfigProblem { rule: Cf3, .. }` | `projects`: `no project is listed: add at least one` | `1` |
| An id that is not kebab-case | `ConfigProblem { rule: Cf3, .. }` | `projects[<i>].id`: `"<id>" is not kebab-case: use lowercase letters and digits, joined by single "-"` | `1` |
| An id that repeats | `ConfigProblem { rule: Cf3, .. }` | `projects[<i>].id`: `"<id>" is already the id of projects[<j>]`, `<j>` being the first one | `1` |
| Two project paths the same | `ConfigProblem { rule: Cf4, .. }` | `projects[<i>].path`: `"<path>" is the same folder as projects[<j>].path ("<other>")`, at the later project | `1` |
| A path inside another | `ConfigProblem { rule: Cf4, .. }` | `projects[<i>].path`: `"<path>" is inside projects[<j>].path ("<other>")`, or `"<path>" holds projects[<j>].path ("<other>")` when the later project's path is the outer one | `1` |
| A path field holding `\` | `ConfigProblem { rule: Cf20, .. }` | The path field: `"<path>" has "\": write paths with "/"` | `1` |

## Success criteria

The rule tests run through `validate` ([validated-model](./validated-model.md)).

| Test | Level | Asserts |
|---|---|---|
| `rule_cf3_no_project_is_a_problem` | Unit | `version: 1` alone gives exactly one problem, `Cf3` at `projects` |
| `rule_cf3_id_must_be_kebab_case` | Unit | `id: Billing` gives exactly one problem, `Cf3` at `projects[0].id` |
| `rule_cf3_id_must_be_unique` | Unit | Two projects `billing-api` give exactly one problem, `Cf3` at `projects[1].id` |
| `rule_cf4_nested_paths_are_a_problem` | Unit | Paths `services` and `services/billing` give exactly one problem, `Cf4` |
| `rule_cf4_same_path_is_a_problem` | Unit | Two projects at `../billing-api` give exactly one problem, `Cf4` |
| `paths_are_normalised_before_rule_4` | Unit | `./billing/` and `billing` give `Cf4` |
| `paths_differing_only_in_case_are_a_problem` | Unit | On macOS (`#[cfg(target_os = "macos")]`), `Billing` and `billing` give `Cf4` |
| `sibling_paths_are_not_nested` | Unit | `billing` and `billing-api` give no problem |
| `project_outside_the_root_is_allowed` | Unit | `../billing-api` gives no problem, and `as_str` is `../billing-api` |
| `absolute_project_path_is_allowed` | Unit | `/srv/acme/billing-api` gives no problem, and `is_absolute` is true |
| `rule_cf20_backslash_in_a_path_is_a_problem` | Unit | `path: services\billing` gives exactly one problem, `Cf20` at `projects[0].path` |
| `rule_cf20_backslash_in_an_entry_is_a_problem` | Unit | `entry: src\billing\api.py` gives exactly one problem, `Cf20` at `projects[0].binaries[0].entry` |
| `normalising_drops_dots_and_empty_segments` | Unit | `./billing/`, `billing//api` and `billing/` normalise to `billing`, `billing/api` and `billing` |
| `rule_cf3_message_text` | Unit | `version: 1` alone prints `projects: no project is listed: add at least one (CF3)`; `id: Billing` prints `projects[0].id: "Billing" is not kebab-case: use lowercase letters and digits, joined by single "-" (CF3)`; two `billing-api` print `projects[1].id: "billing-api" is already the id of projects[0] (CF3)` |
| `rule_cf4_message_text` | Unit | Paths `services` and `services/billing` print `projects[1].path: "services/billing" is inside projects[0].path ("services") (CF4)`; the same two in the other order print `projects[1].path: "services" holds projects[0].path ("services/billing") (CF4)`; two at `../billing-api` print `projects[1].path: "../billing-api" is the same folder as projects[0].path ("../billing-api") (CF4)` |
| `rule_cf20_message_text` | Unit | `path: services\billing` prints `projects[0].path: "services\billing" has "\": write paths with "/" (CF20)` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Reading `import_names` from the manifest | `workspace-indexing` | [pyproject-manifest](../workspace-indexing/pyproject-manifest.md) reads the files |
| Applying `exclude` patterns when files are walked | `code-indexing` | [file-walk](../code-indexing/file-walk.md) |
| `go` as a language | Later | On the roadmap only |

## Open questions

| Question | Blocks |
|---|---|
| CF4 between a relative and an absolute path, such as `../billing-api` and `/srv/acme/billing-api`: `validate` has no workspace root, so it cannot tell whether they are the same folder | project-list |
| Does CF4's letter-case comparison hold on Linux too, where `Billing` and `billing` are two folders? The source decides macOS only, and CF4 follows it | project-list |
| Is an `exclude` pattern that is not a valid glob a problem when the configuration is read, and under which rule? | project-list |
| Has an `import_names` entry a required form, such as a Python dotted name? Does a name repeated within one project break CF8? | project-list, cross-references |
