# Feature: No network, supported platforms

Status: approved
Module: [`ground-rules`](./README.md)
Capabilities: `X7`, `X8`
Depends on: none

## Objective

Workbench reads a workspace from local files and never reaches the network or sends telemetry in Release 1. It runs on macOS and Linux. When it is done, no Release 1 command opens a socket, every new crate has been reviewed for network I/O, and `deny.toml` checks the four supported targets.

## Interface

None.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| X7 | No network calls and no telemetry in any Release 1 code path. From Release 3 the `operational-support` mode connects to the virtual machine a context names, and to nothing else. It connects only over SSH, read-only, to that machine. The cluster, the databases and the broker are reached through it. Each new crate is reviewed for network I/O before it is added | Review |
| X8 | macOS and Linux are supported. Windows is not. CI builds on Linux only, and nothing refuses a Windows build; `deny.toml` checks the four supported targets | Review |

## Behaviour

**The network.** No Release 1 command opens a socket. Nothing is fetched, not even by `git`: a project's checkout is read from its own `.git` folder (X7).

## Errors

None.

## Success criteria

None.

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Network access for `operational-support` | R3 | The one part of Workbench that uses the network, over SSH to the context's virtual machine |
| Windows | Later | Not supported (X8) |

## Open questions

None.
