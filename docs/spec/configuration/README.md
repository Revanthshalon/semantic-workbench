# Module: Configuration: R1

Status: draft
Module id: `configuration`
Capabilities: `C1` to `C10`, `C14`, `C15` (`C11` and `C12` are deferred to Later, `C13` to Release 3)
Depends on: `graph-model`
Consolidates: [configuration-guide.md](../../configuration-guide.md), [capability map §C](../../capability-map.md#c-configuration), [`templates/config.yml`](../../../templates/config.yml), [`templates/ops/`](../../../templates/ops/), the Acme Shop configuration in [example-workspace.md](../../example-workspace.md#the-configuration), [usage-guide.md](../../usage-guide.md) ("How a command finds the workspace", "`workbench init`", "`workbench check`"), [modes.md](../../modes.md#what-init-creates) ("What `init` creates"), and the parts of ADRs [0004](../../adrs/0004-runtime-links-are-declared-by-hand.md) and [0023](../../adrs/0023-skills-reach-ai-tools-through-links-in-the-workspace-root.md) that touch the configuration or `init`

## Objective

A person describes the workspace once, in `.workbench/config.yml`: which folders are projects, which binaries they run, how services talk to each other at run time, and the facts the compose files cannot state. This module finds the workspace root, reads that file, checks every rule that can be checked without reading other files, and hands the indexer a validated `Config` built from the domain's value types. It also writes the files `workbench init` creates. A misspelled field or a dangling reference is reported before anything is indexed, all at once, each problem naming its rule and its field. When the module is done, `locate`, `load`, `validate` and `init` exist, the Acme Shop configuration and `templates/config.yml` load with no problem, and every rule from `CF1` to `CF13` and `CF20` to `CF25` has a test that breaks only that rule.

## Features

| Feature | Covers | Rules | Depends on |
|---|---|---|---|
| [config-errors](./config-errors.md) | `ConfigError`, `ConfigProblem`, `ConfigRule`, the form of a field path | none | none |
| [workspace-location](./workspace-location.md) | `WorkspaceRoot`, `locate`, `LocateError` | WL1, WL2, WL3 | config-errors |
| [raw-configuration](./raw-configuration.md) | `RawConfig`, `parse`, `SyntaxError`; unknown fields, duplicate keys, an empty file | CF1, CF21 | config-errors |
| [project-list](./project-list.md) | `Project`, `RelOrAbsPath`, project ids, paths, `import_names`, `exclude` | CF3, CF4, CF20 | raw-configuration |
| [binaries-and-frameworks](./binaries-and-frameworks.md) | `Binary`, a binary's `framework` and `app`, `AppRef` | CF5 | project-list |
| [local-dependencies](./local-dependencies.md) | `Dependencies`, `LocalDependency` | none | project-list |
| [runtime-links](./runtime-links.md) | `Link`, `LinkTarget`, `Via`, `Role` | CF9, CF10 | project-list |
| [stacks](./stacks.md) | `SharedStack`, `ProjectStack`, `ServiceMapping`, Compose names, networks | CF11, CF12 | project-list |
| [storage-and-analysis](./storage-and-analysis.md) | `Storage`, `StorageBackend`, `Analysis`, `flow_rounds`, Memgraph refused | CF13 | raw-configuration, project-list |
| [reserved-sections](./reserved-sections.md) | The shape of `lsp`, `semantic` and `projects[].environment`, and their notices | CF22, CF23 | raw-configuration |
| [cross-references](./cross-references.md) | Project ids, binary names and import names that refer to each other | CF6, CF7, CF8 | project-list, binaries-and-frameworks, local-dependencies, runtime-links, stacks |
| [validated-model](./validated-model.md) | `Config`, `validate`, the version, every problem reported | CF2, CF24 | every feature above but workspace-location |
| [loading](./loading.md) | `load`: find the file under `.workbench/`, read, parse, validate | none | workspace-location, validated-model |
| [init-files](./init-files.md) | `init`, `InitReport`, `InitError`, the eight files, the starter configuration, the context files | IN1, IN2, IN3, IN4 | workspace-location, raw-configuration, validated-model |

## Shared decisions

These hold for every feature of the module. A feature repeats none of them.

### Where the code lives

Everything here is in `src/config`, and depends only on `src/domain` ([GR13](../ground-rules/README.md#rust-code-gr)). The command line, the UTCP manual and the use cases use it. Nothing in `src/config` touches the disk except `locate`, which looks for `.workbench/` folders, `load`, which reads `.workbench/config.yml`, and `init`, which writes below `.workbench/`. No rule that needs another file on disk is checked here.

### Two passes

Reading is two passes. [raw-configuration](./raw-configuration.md) turns YAML into a raw model that mirrors the file and refuses unknown fields. [validated-model](./validated-model.md) checks the rules and returns a `Config` that holds the domain's value types (`ProjectId`, `ComposeName`, `RelPath`, `Language`, `DependencyManager`, `FrameworkName`, `DependencyScope`). Each data feature names the raw struct of its YAML section, its YAML fields, and the validated type it becomes. The defaults of each section are applied by `validate`.

### Rule ids

| Group | Ids | What |
|---|---|---|
| `CF` | `CF1` to `CF19` | The rules of the configuration guide, numbered as there: rule *n* is `CFn` |
| `CF` | `CF20` and up | Rules of the configuration that the guide does not number. The next free id is `CF27` |
| `WL` | `WL1` to `WL3` | Finding the workspace root |
| `IN` | `IN1` to `IN4` | What `init` writes |

`C` is not used: graph-model's `C1` to `C3` are rules of call sites. `CF25` and `CF26` are not in the guide: `CF25` is a value outside its list or a malformed path ([validated-model](./validated-model.md#rules)), and `CF26` is owned by `workspace-indexing`. A broken `CF` rule that `validate` reports is a `ConfigProblem` carrying a `ConfigRule` ([config-errors](./config-errors.md)). `CF1` and `CF21` are broken while the file is read, and give a `SyntaxError` instead.

`CF14` to `CF19` and `CF26` need the files on disk: the compose files, and each binary's entry file. They are owned by [`workspace-indexing`](../workspace-indexing/README.md), which reports them as a `ConfigProblem` with the `ConfigRule` defined here, so `check` does not report them and `index` does.

| Id | Summary | Owner |
|---|---|---|
| CF14 | Every key under `services` is a service in that stack's files | `workspace-indexing` |
| CF15 | Every key under `networks` is a network in that stack's files | `workspace-indexing` |
| CF16 | When a shared stack gives `projects`, a service mapped to a project in it has that project in the list | `workspace-indexing` |
| CF17 | No `exclude` pattern matches a binary's `entry` | `workspace-indexing` |
| CF18 | A link's `service` exists, in the named `stack` when one is given; a name in more than one stack needs `stack` | `workspace-indexing` |
| CF19 | Every binary's `entry` file exists | `workspace-indexing` |
| CF26 | A service with no mapping whose build context holds a `${` variable cannot be matched; it needs a mapping under `services` (WV7 of [service-matching](../workspace-indexing/service-matching.md#rules)) | `workspace-indexing` |

### Where rule tests run

Every `CF` rule of a data feature is checked by `validate`, so its tests run through [validated-model](./validated-model.md) and pass once that feature is done. `CF1` and `CF21` run through `parse`. The `WL` tests run `locate` and the `IN` tests run `init`, each in a temporary folder.

Enforced values here: **Build** where a function refuses to build its value (`validate` refuses a `Config`, `locate` a `WorkspaceRoot`, `init` a second workspace). **Command** where the rule is a behaviour of the function a command calls (`init` writing files, `validate` giving notices); its unit tests run that function, the same code the command runs. **Review** where no test can catch a break (`CF23`).

### Where a relative path starts

| Field | Starts from | May be absolute |
|---|---|---|
| `projects[].path` | the workspace root | yes |
| `compose[].files` (shared stacks) | the workspace root | yes |
| `storage.path` | the workspace root | yes |
| `projects[].binaries[].entry` | the project | no |
| `projects[].compose.files` | the project | no |
| `projects[].exclude` | the project | no |
| `projects[].environment.venv` | the project | no |

A project may sit outside the workspace root, such as `../billing-api`. Prefer relative paths: an absolute path only works on one machine.

### Conventions of the format

- **Unknown fields are errors** ([CF1](./raw-configuration.md#rules)), except in a `settings` block under `lsp`.
- **Paths use `/`** ([CF20](./project-list.md#rules), [GR23](../ground-rules/README.md#rust-code-gr)).
- **Secrets are never written here** ([CF23](./reserved-sections.md#rules)).
- **Ids are kebab-case**: a `ProjectId` of [names-and-paths](../graph-model/names-and-paths.md).
- **If a fact can be read from a file, it is not written here.** The configuration holds what only a person knows, and what the files cannot say.

### Errors, warnings and log lines

| Kind | Effect | Where defined |
|---|---|---|
| Error | The command stops, lists every problem on standard error, writes nothing and exits `1` ([exit-codes](../ground-rules/exit-codes.md)) | This module, and `CF14` to `CF19` in `workspace-indexing` |
| Warning | Indexing continues; the warning is shown at the end and by `status` | `workspace-indexing`, as `WarningCode`s of [warnings-and-checkouts](../graph-model/warnings-and-checkouts.md) |
| Log line | Shown with `-v` | A reserved section read and not used ([CF22](./reserved-sections.md#rules)). A network name from the configuration replacing the one in a file (`workspace-indexing`) |

### Decisions this module holds

| Point | Decision |
|---|---|
| Runtime links | Declared by hand in Release 1 (ADR 0004). A wrong edge costs more than a missing one, because an AI tool acts on it |
| Binaries | Always written by hand, never detected |
| A binary's framework | Set on a binary, never on a project. Absent means "read from the files", which `workspace-indexing` decides. `vanilla` means "decided: no framework" |
| Which rules `check` runs | `CF1` to `CF13` and `CF20` to `CF25`, which need only the configuration. The rules that need other files run at the start of `index` |
| `init` once only | `init` refuses a workspace that already has a configuration (ADR 0023). Linking skills later is `workbench skills link`, owned by [`skills`](../skills/link-commands.md) |
| What `init` writes besides the configuration | `init` writes all eight files, skills and ops included ([init-files](./init-files.md)). The text of the skills belongs to [`skills`](../skills/skill-files.md); the `.gitignore` line belongs to [graph-file-ignored](../ground-rules/graph-file-ignored.md) |
| Eight files, not two | `init` writes the eight files of [init-files](./init-files.md). The quick start of [usage-guide.md](../../usage-guide.md) still says `init` writes `config.yml` and `.gitignore` only; that page is out of date, and this module wins |
| The starter configuration | `templates/config.yml` is a complete sample with invented projects, so `check` would fail on it at once. `init` writes `templates/starter.yml` instead |

### Tech stack

| Crate | Why |
|---|---|
| `serde` with `derive` | The raw model. Not yet in `Cargo.toml`; added when first needed ([GR20](../ground-rules/README.md#working-rules-gr)) |
| `serde-saphyr` (`2.2`) | Reading YAML into the raw model: `deny_unknown_fields`, an error on a duplicate key, and the line and column of a syntax error. `serde_yaml`, `serde_yaml_ng` and `serde_yml` are not used |
| `serde_json` | The type of `lsp.settings` (`YamlMapping`) |
| `thiserror` | `ConfigError`, `LocateError`, `SyntaxError`, `InitError`. Already in `Cargo.toml` |
| `tempfile`, as a dev-dependency | Tests of `locate`, `load` and `init` in a temporary folder |

### Commands

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
cargo test --locked config::                 # this module's tests only
```

### Project structure

| Path | Holds |
|---|---|
| `src/config/mod.rs` | `mod` lines and the public surface: `locate`, `load`, `validate`, `init` |
| `src/config/error.rs` | `ConfigError`, `ConfigProblem`, `ConfigRule` |
| `src/config/locate.rs` | `WorkspaceRoot`, `locate`, `LocateError` |
| `src/config/raw.rs` | The raw model, one struct per YAML mapping, `parse`, `SyntaxError` |
| `src/config/model.rs` | The validated model: `Config` and the types of each section |
| `src/config/validate.rs` | `validate` and the `CF` rules |
| `src/config/init.rs` | `init`, `InitReport`, `InitError` |
| `templates/config.yml` | The complete, commented sample of the format |
| `templates/starter.yml` | The configuration `init` writes |
| `templates/ops/config.yml`, `templates/ops/contexts/staging.yml` | The ops files `init` writes |
| `templates/skills/workbench/SKILL.md`, `templates/skills/python/SKILL.md` | The skills `init` writes; their text is owned by `skills` |

`src/config/skills.rs`, which links the skills, is specified by [skill-links](../skills/skill-links.md).

### Code style

A problem names its rule and its field, and a test checks both. From `src/config/validate.rs`:

```rust
#[test]
fn problem_names_its_field() -> Result<(), Box<dyn std::error::Error>> {
    let raw = parse(LINK_TO_UNKNOWN_PROJECT)?;
    let problems = validate(raw).err().unwrap_or_default();
    assert_eq!(problems.len(), 1);
    assert_eq!(problems[0].rule, ConfigRule::Cf6);
    assert_eq!(problems[0].field, "projects[0].links[0].project");
    Ok(())
}
```

### Testing strategy

Every test is a unit test beside the code, except the binary tests named in a feature. A test for a rule is named after it: `rule_cf3_...`, `rule_wl2_...`, `rule_in1_...`. For every `CF` rule: one configuration that breaks only that rule, and a check that `validate` gives exactly one problem, with that rule. The fixtures are text: the smallest configuration of [project-list](./project-list.md#behaviour), the Acme Shop configuration (held as a constant in the tests, copied from [example-workspace.md](../../example-workspace.md#the-configuration)), and `templates/config.yml`, read with `include_str!`. Tests that touch the disk use a `tempfile` folder.

### Boundaries

- **Always:** report every problem, not the first. Name each problem's rule and field. Build every validated value through its domain `parse`. Keep every rule id and its Enforced value as written here.
- **Ask first:** a new field in the format. A new rule id, or a change to a rule's meaning. Changing what `init` writes.
- **Never:** `src/config` importing from `ports`, `use_cases` or `adapters`. Ignoring an unknown field. Overwriting a file in `init`. Reading a compose file, a manifest or a source file in this module. Writing outside `.workbench/` in `init`.

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| `CF14` to `CF19`: the rules that need the compose files and the entry files | `workspace-indexing` | They need files this module never reads |
| `C11`: a runtime scope for local dependencies (`scope: runtime`) | Later | Not designed beyond the field |
| `C12`: external services that no compose file describes | Later | The current assumption is that the compose files describe everything that runs |
| `C13`: reading and checking `ops/config.yml` and the context files | Release 3 | `init` writes them; nothing reads them in Release 1 |
| Using `lsp`, `semantic`, `projects[].environment` and Memgraph | Later | Reserved: checked for shape only ([reserved-sections](./reserved-sections.md)) |
| Finding a project's default compose files, and the compose name, network and service resolution | `workspace-indexing` | They read the compose files |
| Deciding a binary's framework when the configuration does not name it | `workspace-indexing`, `code-indexing` | ADR 0015; reads the compose command, the Dockerfile and the entry file |
| Every warning about the configuration, such as `StackNamedAfterFolder`, `SharedStackUnused` and `NetworkNameUnknown` | `workspace-indexing` | Raised while the files are read |
| The `init`, `check` and `skills link` commands, their flags and their text | `command-line` | This module gives the functions and the reports |
| The text of the skills, and linking them for AI platforms (`K1` to `K3`) | `skills` | `init` writes the files; `skills` owns their content and the links |
| The `.gitignore` line `graph.db*` (`X6`) | `ground-rules` | [graph-file-ignored](../ground-rules/graph-file-ignored.md) |

## Open questions

None.
