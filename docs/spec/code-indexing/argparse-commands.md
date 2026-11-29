# Feature: argparse commands

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I23`
Depends on: [python-definitions](./python-definitions.md), [flow-types](./flow-types.md)

## Objective

A plain binary is often a command-line program with subcommands, and a compose service usually runs one of them. When a file imports `argparse`, each parser and subparser becomes a `Command` node, with its options and a `Handles` edge to the function it runs (ADR 0020). [command-matching](./command-matching.md) then links each service to the command it runs. When it is done, ledger's `consumer.py` gives three commands, `ledger-consumer`, `ledger-consumer run` and `ledger-consumer replay`, each subcommand with a `Handles` edge to its handler.

## Interface

`NodeKind::Command(CommandData { program, path, help, options })` is graph-model's ([node-data](../graph-model/node-data.md)); a command's qualified name is `<module>@<program> <path>` and its name `<program> <path>` ([node-data](../graph-model/node-data.md)). `Handles` may start at a `Command` ([E11](../graph-model/edge-kinds.md)) and has `resolved_by: Framework`.

| Construct | Nodes | References | Node data |
|---|---|---|---|
| `parser = argparse.ArgumentParser(prog="ledger-consumer", description=...)` | A `Command` with an empty path, child of the `File` | | `program`, `help` from `description`, `options` |
| `sub = parser.add_subparsers(dest="cmd")`, then `replay = sub.add_parser("replay", help=...)` | A `Command` with path `["replay"]`, child of the program's command | | `help` |
| `replay.add_argument("--from", ...)`, `add_argument("source")` | | | Each string argument, as written, in `options` |
| `replay.set_defaults(func=run_replay)` | | `Handles` from the command to `run_replay`; `References` from the node the call is in to `run_replay` ([PR10](./python-references.md)) | |
| `if args.cmd == "replay": run_replay(args)`, or `match args.cmd: case "replay": ...` | | `Handles` from the command to each function the branch calls | |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| AP1 | The profile runs on every file that imports `argparse` | Indexer |
| AP2 | A call `argparse.ArgumentParser(...)`, or `ArgumentParser(...)` imported from `argparse`, gives a `Command` with an empty path, child of the `File`, spanning the call. Its `help` is the `description=` literal | Indexer |
| AP3 | The program's name is `prog=` when it is a string literal; otherwise the binary's name when the file is a binary's entry; otherwise the module's last name | Indexer |
| AP4 | `<p>.add_subparsers(...)` bound to a name `s` makes `s` a subparser set of `p`'s command. `s.add_parser("<word>", help=...)` gives a `Command` whose path is the parent's path plus `<word>`, child of the parent command, spanning the call, with `help` from `help=`. A subparser of a subparser nests further: `["db", "migrate"]` | Indexer |
| AP5 | `<c>.add_argument(...)`, where `<c>` is a name bound to a command's parser or the parser call itself, appends each string-literal positional argument to the command's `options`, in source order | Indexer |
| AP6 | `<c>.set_defaults(func=f)` gives a `Handles` reference from the command to `f`, at `f`'s site. The core also gives `References` to `f` ([PR10](./python-references.md)); both edges are intended: `Handles` says which command runs `f`, `References` makes `f` reachable from the binary's entry, because reach does not follow a command's `Handles` ([RC4](./reach.md)) | Indexer |
| AP7 | A branch `if args.<dest> == "<word>":` or `match args.<dest>: case "<word>":`, where `<dest>` is the `dest=` of the subparser set that holds `<word>`, gives a `Handles` reference from that command to each function the branch calls | Indexer |
| AP8 | Parsers are tracked within one scope, the module or one function, in source order. A parser built across files, such as `register(sub)` in another module adding a subparser to `sub`, is followed when 2b gives the parameter the subparser set's type | Indexer |
| AP9 | `<c>.add_parser(...)` chained, as in `sub.add_parser("run").set_defaults(func=f)`, applies the outer call to the command the inner call made | Indexer |

## Behaviour

**Acme Shop.**

```python
def main() -> None:
    parser = argparse.ArgumentParser(prog="ledger-consumer")
    sub = parser.add_subparsers(dest="cmd")
    sub.add_parser("run").set_defaults(func=run_consume)
    replay = sub.add_parser("replay")
    replay.add_argument("--from")
    replay.set_defaults(func=run_replay)
```

| Command | Qualified name | Options | Handles |
|---|---|---|---|
| `ledger-consumer` | `ledger.consumer@ledger-consumer` | none | none |
| `ledger-consumer run` | `ledger.consumer@ledger-consumer run` | none | `ledger.consumer.run_consume` |
| `ledger-consumer replay` | `ledger.consumer@ledger-consumer replay` | `--from` | `ledger.consumer.run_replay` |

`main` also has `References` to `run_consume` and `run_replay`.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_ap1_profile_needs_the_import` | Unit | `ArgumentParser()` with no argparse import gives no `Command` |
| `rule_ap2_program_command` | Unit | `argparse.ArgumentParser(prog="x", description="d")` gives `Command` `m@x`, path `[]`, `help == Some("d")` |
| `rule_ap3_program_name_falls_back` | Unit | No `prog` in a binary's entry gives the binary's name; elsewhere the module's last name |
| `rule_ap4_subcommand` | Unit | `sub.add_parser("replay")` gives path `["replay"]`, child of the program's command |
| `rule_ap4_nested_subparser` | Unit | `db` then `migrate` gives `["db", "migrate"]` |
| `rule_ap5_options_in_order` | Unit | `add_argument("--from")` then `add_argument("source")` give `["--from", "source"]` |
| `rule_ap6_set_defaults_gives_handles_and_references` | Unit | `Handles` from the command to `run_replay`, and `References` from `main` to it |
| `rule_ap7_dest_branch_gives_handles` | Unit | `if args.cmd == "replay": run_replay(args)` gives `Handles` from `replay` to `run_replay` |
| `rule_ap7_match_branch_gives_handles` | Unit | `match args.cmd: case "replay": run_replay(args)` gives the same |
| `rule_ap8_parser_built_across_files` | Unit | `register(sub)` in another module adding `add_parser("x")` gives `["x"]` once 2b types `sub` |
| `rule_ap9_chained_set_defaults` | Unit | `sub.add_parser("run").set_defaults(func=f)` gives `Handles` from `run` to `f` |
| `acme_ledger_commands` | Unit | The three commands and two `Handles` edges above, with the ids of `graph.json` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Click and Typer commands | Later | Their profiles |
| Parsers whose structure is computed at run time | Not planned | No static form |

## Open questions

| Question | Blocks |
|---|---|
| A parser built across files gives its `Command` nodes in which file? Principle 1 keeps a node to its own file's facts, but AP8 needs 2b, which runs after stage 1 | `rule_ap8_parser_built_across_files` |
| Are `add_argument` keyword options such as `dest=` or `help=` kept in `options`? This spec keeps only positional strings, as the reference output does | AP5 |
