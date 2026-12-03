# Feature: Neighbors

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q3`
Depends on: [node-ref](./node-ref.md), [walk](./walk.md)

## Objective

`neighbors` lists what is related to a node over any kind of edge, to a depth, in or out or both. It covers what the other queries do not, such as the networks a service joins or the links a binary declares. It says when the walk was cut short. When it is done, `neighbors` returns the nodes reached and the edges that reached them, filtered by edge kind and direction.

## Interface

```rust
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct NeighborsResult { pub reached: Vec<Neighbor> }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct Neighbor { pub node: Location, pub depth: u32, pub via: Edge }

pub fn neighbors<S: GraphStore, F: Files>(
    ctx: &QueryContext<S, F>, node: &NodeRef, depth: Option<u32>, direction: Direction, kinds: Vec<EdgeKindName>,
) -> Result<Answer<NeighborsResult>, QueryError>;
```

`depth` is 1 by default, 1 to 10 ([budgets](./budgets.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY29 | `neighbors` walks the edge kinds it is given, or every kind but `Contains` when it is given none, in the direction given, to `depth`. Each node reached is returned with its depth and the edge that reached it, ordered by depth and then by the location order of the node ([QY3](./query-results.md#rules), [QY20](./walk.md#rules)) | Command |

## Behaviour

**A service's network.** Service `api` of stack `billing-api`, outwards, reaches Network `acme-backbone` over `Joins` (QY29).

**One kind.** With `Publishes` only, outwards, Binary `worker` reaches Topic `kafka/invoice.created` and nothing else (QY29).

**Inwards.** The topic, inwards over `Subscribes`, reaches Binary `consumer` (QY29).

**Cut short.** When the walk's node budget is reached, `truncated` says so ([QY20](./walk.md#rules), [QY2](./query-results.md#rules)).

**Nothing related.** A node with no edges of the kinds asked gives empty `reached` and no error.

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| The node is not found or is ambiguous | `QueryError::NotFound`, `QueryError::Ambiguous` ([QY9](./node-ref.md#rules)) | `n/a` |
| Never indexed | `QueryError::Store(StoreError::NotIndexed)` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `neighbors_of_a_service_show_its_network` | Unit | Service `api` of stack `billing-api` reaches Network `acme-backbone` over `Joins` (QY29) |
| `neighbors_filtered_by_kind` | Unit | With `Publishes` only, Binary `worker` reaches the topic and nothing else (QY29) |
| `neighbors_inwards` | Unit | The topic, inwards over `Subscribes`, reaches Binary `consumer` (QY29) |
| `neighbors_are_ordered_by_depth_then_location` | Unit | Service `api` of stack `billing-api`, `Direction::Both`, no kinds, `depth = 1`: Binary `api` of `billing-api`, Binary `admin` of `web-app` (project scopes, by project id), then Network `billing-api_default` (no path) and Network `acme-backbone` (`docker-compose.yml` line 6), both in the Workspace scope, in that order, via `Runs`, `ConnectsTo`, `Joins` and `Joins` (QY29) |
| `neighbors_leave_contains_out_by_default` | Unit | With no kinds, no `via` edge is `Contains` (QY29) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| The command default of `direction` ([budgets](./budgets.md)) | `neighbors` with no `--direction` |
| Q3 names an edge budget besides the node budget ([walk](./walk.md)) | Q3's edge budget |
