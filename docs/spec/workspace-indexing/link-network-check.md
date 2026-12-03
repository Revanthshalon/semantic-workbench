# Feature: Link network check

Status: draft
Module: [`workspace-indexing`](./README.md)
Capabilities: `W7`, `W9` (`LinkWithoutSharedNetwork`)
Depends on: [links](./links.md), [networks](./networks.md)

## Objective

Networks say who can talk; links say who does. A declared link between two services that share no network cannot work as written: either the link is wrong, or a network's real name is missing from the configuration. This feature checks every link that runs between two services against the networks they join, and warns when they share none. A binary that runs on the host, outside any compose stack, has no network, and its links are not checked. When it is done, Acme Shop's links raise no warning, and the same workspace without ledger's network entry raises one, about ledger's `consumer`.

## Interface

```rust
// src/use_cases/index/links.rs

/// One `LinkWithoutSharedNetwork` for each link whose two ends share no network.
pub fn check_link_networks(links: &[ResolvedLink], services: &[ResolvedService],
                           networks: &[ResolvedNetwork]) -> Vec<LayerWarning>;
```

## Rules

| Id | Rule | Enforced |
|---|---|---|
| WK6 | A link is checked when its source is a binary that at least one service runs, and its target is a `Service` or an `ExternalService`, or a topic or queue of one. It passes when a service that runs the source binary and the target service join a common network: one with the same known real name, or the same network with no real name in the same stack | Indexer |
| WK7 | A link whose source binary no service runs is not checked: the binary runs on the host. A service with `network_mode: host` or `none` joins no network ([WC7](./compose-files.md#rules)) | Indexer |
| WK8 | A checked link that does not pass gives one `LinkWithoutSharedNetwork` warning whose subject is the binary that makes the link | Indexer |

## Behaviour

**Acme Shop.**

| Link | Source runs in | Target | Common network | Result |
|---|---|---|---|---|
| billing `api` to `postgres` | billing's `api` service | `postgres` | `acme-backbone` | passes |
| billing `worker` to `postgres` | billing's `worker` service | `postgres` | `acme-backbone` | passes |
| billing `worker` publishes to `kafka/invoice.created` | billing's `worker` service | `kafka` | `acme-backbone` | passes |
| ledger `consumer` subscribes to `kafka/invoice.created` | ledger's `consumer` service | `kafka` | `acme-backbone`, from ledger's network entry | passes |
| web-app `admin` to `api` of `billing-api` | no service | | | not checked (WK7) |

No warning.

**Without ledger's network entry.** Ledger's `backbone` has no real name ([WN3](./networks.md#rules)), so ledger's `consumer` joins only `backbone` in stack `ledger`, and `kafka` joins `acme-backbone`. They share nothing, so the consumer's subscribe link gives one `LinkWithoutSharedNetwork` with `Subject::Binary { project: ledger-api, binary: consumer }` (WK8). The `NetworkNameUnknown` of the same index says why.

## Errors

None. A link that cannot work is the warning of WK8.

| Warning | Subject | Message |
|---|---|---|
| `LinkWithoutSharedNetwork` (WK8) | the binary that makes the link | `binary "<binary>" of project "<project>" links to service "<service>" of stack "<stack>", but they share no network: check the networks of both` |

`<service>` and `<stack>` name the service the link leads to; for a topic or queue link, the service that holds it. For example: `binary "consumer" of project "ledger-api" links to service "kafka" of stack "acme-infra", but they share no network: check the networks of both`.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `acme_links_share_networks` | Unit | No warning for Acme Shop |
| `rule_wk6_link_without_shared_network_warns` | Unit | Without ledger's network entry: one `LinkWithoutSharedNetwork` on ledger's `consumer`, with the message `binary "consumer" of project "ledger-api" links to service "kafka" of stack "acme-infra", but they share no network: check the networks of both` |
| `rule_wk6_same_stack_unknown_network_is_shared` | Unit | Two services of one stack on a network with no real name pass |
| `rule_wk7_link_from_the_host_is_not_checked` | Unit | `web-app`'s link gives no warning |
| `rule_wk7_host_network_mode_shares_nothing` | Unit | A source service with `network_mode: host` and a database link to `postgres` gives one warning |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| Is a link from a project, with no `binary`, checked? Against which services: every service built from the project? | WK6 |
| Is a link to a `project` target checked? | WK6 |
| When several services run the source binary, must every one share a network with the target, or is one enough as WK6 says? | WK6 |
