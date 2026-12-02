# Feature: Flow types

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I20`, `C15`
Depends on: [flow-facts](./flow-facts.md), [receiver-resolution](./receiver-resolution.md)

## Objective

A parameter with no annotation leaves every call on it unresolved: `def process(r): r.save()`. Stage 2b gives such a node a class when all of its evidence agrees, across every caller in the workspace, and then resolves the calls on it. It does the same for returns, fields and names bound more than once. It runs in rounds, each carrying types one call level deeper, up to `analysis.flow_rounds`. When it is done, the Acme call `r.save()` is a `Calls` edge to `InvoiceRepo.save` with `resolved_by: Flow`, and any disagreeing caller, such as a test passing a `Mock`, removes it.

## Interface

```rust
// src/use_cases/index/flow.rs
/// 0 to 100; 0 stops carrying types and text across calls (text inside one function is still worked out, FX7). The configuration refuses any other value (CF13), so `new` is
/// only ever given a validated `analysis.flow_rounds`.
pub struct FlowRounds(u8);
impl FlowRounds { pub fn new(n: u8) -> Self; pub fn get(self) -> u8; }

pub struct FlowOutput {
    pub edges: Vec<Edge>,                       // Calls and Instantiates with resolved_by Flow
    pub inferred_types: Vec<InferredType>,
    pub flow_resolved: Vec<ReferenceId>,        // references a Flow edge resolved
    pub text: CarriedText,                      // see flow-text
    pub limit_hit: Option<u32>,                 // nodes still changing when the limit stopped the rounds
}

pub fn carry_types(graph: &Graph, rounds: FlowRounds) -> FlowOutput;
```

`InferredType` is graph-model's ([analysis-records](../graph-model/analysis-records.md)). The value of `analysis.flow_rounds`, its range `0` to `100` and its default `10`, is read and checked by `configuration` ([storage-and-analysis](../configuration/storage-and-analysis.md), rule CF13).

The nodes that can take a class:

| Node | Takes a class when | Evidence |
|---|---|---|
| A `Parameter` with no annotation | Every call site in the workspace of its callable passes a value of that class | Call sites |
| A `Function` or `Method` with no return annotation (its return) | Every return in its body, including the `None` of a body that can end ([PF9](./flow-facts.md)), returns a value of that class | Returns |
| A `Field` with no annotation | Every binding of it, `self.x = ...` in any method or `x = ...` in the class body, is a value of that class | Bindings |
| A `Variable` or `Constant` bound more than once, with no annotation | Every binding of it is a value of that class | Bindings |

The class of a value:

| Shape | Its class |
|---|---|
| `Call(C)`, `C` resolving to a class kind of the workspace | `C` |
| `Call(f)`, `f` resolving to a callable | `f`'s return class: its one `Returns` edge, or its inferred type |
| `Call(g)`, `g` bound once to `partial(f, ...)` | As `Call(f)` |
| `Name(n)` | `n`'s class: declared ([RS18](./receiver-resolution.md)), bound once ([RS19](./receiver-resolution.md)) or inferred here. `n` may be a parameter, a local binding, a field (`self.x`), or a module-level name in any file, found through imports |
| `Item(n, accessor)` | The element class of `n`'s type (FT3) |
| `Collection(kind, elements)` | A collection of the elements' class, when every element has the same one |
| Anything else: a literal, `Spread`, `Other`, `Text`, `Template`, a module, a class passed as a value | Unknown |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| FT1 | Only the nodes of the first table can take a class, only when they have no annotation of their own (no resolved `TypeOf`, or for a callable no `return_type`), and only when every piece of their evidence has the same known class. A node with no evidence takes none | Indexer |
| FT2 | The class of a value is worked out by the second table. A subclass and its base are different classes. An inferred class is always a `Class`, `Protocol` or `Enum` node, never a `TypeAlias` ([Y1](../graph-model/analysis-records.md)); a value whose class would be a `TypeAlias` is unknown | Indexer |
| FT3 | An element class is read from the declared or inferred type of `n`, after unwrapping `Optional[...]` and `X | None`: `list[C]`, `List[C]`, `Sequence[C]`, `Iterable[C]`, `Iterator[C]`, `Collection[C]`, `set[C]`, `frozenset[C]` and `tuple[C, ...]` give `C` for `Iter` and `Index`; `dict[K, V]` and `Mapping[K, V]` give `K` for `Iter` and `Keys`, `V` for `Values` and `Index`, and `K` and `V` to the two targets of `for k, v in n.items()`; a `Collection` value gives its elements' class | Indexer |
| FT4 | A parameter takes no class when: any call site passes an argument whose class is unknown; two call sites pass different classes; any call site leaves the argument out and the default is not of the same class; the callable is also used as a value (it is the target of a `References`, `Injects` or `Handles` edge, or of a `Decorates` edge from a node); or the callable has no resolved call site | Indexer |
| FT5 | An argument is matched to a parameter with Python's own rules. Positional argument `i` maps to the `i`-th parameter and a keyword argument to the parameter of that name. `self` or `cls` is skipped for `obj.m(...)`, and for `Class(...)`, which maps to `__init__`; `Class.m(obj, x)` maps position 0 to `self`. A `*args` or `**kwargs` parameter takes no argument, and an argument that matches no parameter, including a starred argument `*xs` or `**kw` at the call site, maps to nothing. The one exception is `*args` and `**kwargs` passed straight on, as `f(*args, **kwargs)` inside a function that has those parameters: they forward each outer caller's arguments by position and keyword to the inner call, so a parameter reached that way is typed from the outer callers | Indexer |
| FT16 | A `@dataclass` with no explicit `__init__` maps positional arguments of `Class(...)` to its fields in declaration order, and keyword arguments by field name. A class that extends pydantic's `BaseModel` maps keyword arguments only, by field name; its positional arguments map to nothing. [FX3](./flow-text.md) and [FX4](./flow-text.md) match arguments by FT5 and FT16 | Indexer |
| FT6 | A node goes from untyped to typed to conflicted, and never back. A typed node that meets disagreeing evidence in a later round becomes conflicted, loses its inferred type, and every `Flow` edge that rested on it is removed | Indexer |
| FT7 | 2b runs in rounds. In each round every inferred type is computed from the edges, inferred types and bindings that exist at the start of the round; then every unresolved reference whose receiver's class changed is resolved again, and text is carried one call level further ([flow-text](./flow-text.md)). The rounds stop when a round changes nothing, or after `analysis.flow_rounds` rounds. `0` turns 2b off: no round runs | Indexer |
| FT8 | Stopping at the limit while a round still changed something raises one `FlowRoundLimit` warning with no subject, whose message is the `FlowRoundLimit` template of [warnings-and-checkouts](../graph-model/warnings-and-checkouts.md#messages), with the rounds run and the number of nodes still changing | Indexer |
| FT9 | The result depends only on the graph, not on the order in which nodes or references are visited | Indexer |
| FT10 | A reference that 2b resolves gives a `Calls` or `Instantiates` edge (by [RS6](./name-lookup.md)) with `resolved_by: Flow`, keeps its reference, and lists its id in `flow_resolved` ([R4](../graph-model/unresolved-references.md), [E12](../graph-model/graph-validation.md), [E13](../graph-model/provenance-and-resolution.md)) | Indexer |
| FT11 | Every call site in the workspace counts, including those in tests and those no root reaches | Indexer |
| FT12 | Each node that took a class gives one `InferredType` with the class and `evidence`, the number of call sites, returns or bindings that agreed | Indexer |
| FT13 | A name bound once is typed by 2a ([RS19](./receiver-resolution.md)), never by 2b. A field is typed by 2b when it has no annotation and RS19 did not type it | Indexer |
| FT14 | Once a node has a class, every reference whose receiver is that node is resolved again: calls on it, calls on its elements and calls on its attributes | Indexer |
| FT15 | A function-local name bound more than once has no node, so it is typed in memory by the same rule as a `Variable` bound more than once (every binding of it in the function is a value of that class): calls on it resolve with `Flow`, and no `InferredType` is stored for it | Indexer |

## Behaviour

**The problem, and its fix.**

```python
# billing/worker.py (entry)
repo = InvoiceRepo()
def relay_once(): process(repo)

# tests/test_services.py
def test_process(): process(InvoiceRepo())

# billing/services.py
def process(r): r.save()
```

Both call sites pass `InvoiceRepo`: the module-level `repo` is bound once to `InvoiceRepo()`, and the test passes `InvoiceRepo()`. So `r` takes `InvoiceRepo` with evidence 2, and `r.save()` becomes a `Calls` edge to `InvoiceRepo.save`, `Flow`. A third caller passing `Mock()` makes the argument's class unknown, so `r` takes nothing and the edge is gone.

**Rounds.**

```python
process(InvoiceRepo())           # the caller passes a known class
def process(r):    save_all(r)   # round 1: r → InvoiceRepo
def save_all(s):   persist(s)    # round 2: s → InvoiceRepo
def persist(p):    p.save()      # round 3: p → InvoiceRepo, and p.save() resolves
```

With `flow_rounds: 1`, only `r` is typed, `p.save()` stays unresolved, and `FlowRoundLimit` is raised. Most code settles in 2 to 4 rounds. Because a conflicted node never takes a type again, the rounds always end.

**Returns.** `def make(): return Invoice()` takes the inferred return `Invoice`, and `x = make(); x.total()` then resolves with `Flow`. `def make(x):\n    if x:\n        return Invoice()` can fall through to `None`, so it takes none.

**Elements.** `for r in repos: r.save()` with `repos: list[InvoiceRepo]` resolves `r.save()`. `for k, v in by_id.items(): v.save()` with `by_id: dict[str, InvoiceRepo]` resolves `v.save()`.

**Acme Shop.** Two inferred types: `billing.services.process.r` is `billing.repo.InvoiceRepo` with evidence 2, and `tests.conftest.repo`, the fixture, has the inferred return `InvoiceRepo` with evidence 1. One `Flow` edge: `billing.services.process` → `billing.repo.InvoiceRepo.save`. The reference `r.save` is kept with `flow_resolved`. No warning.

## Errors

None. Hitting the limit is the `FlowRoundLimit` warning, not an error.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_ft1_process_repo_gives_a_flow_edge` | Unit | The example gives `InferredType { r, InvoiceRepo, 2 }` and a `Calls` edge to `InvoiceRepo.save` with `Flow` |
| `rule_ft1_annotated_parameter_takes_no_inferred_type` | Unit | `def process(r: Repo)` gives no `InferredType` for `r` |
| `rule_ft2_subclass_and_base_disagree` | Unit | One caller passes `Base()`, one `Sub()`: no type |
| `rule_ft2_type_alias_is_never_inferred` | Unit | Callers passing values whose class resolves to a `TypeAlias` give no `InferredType` |
| `rule_ft3_iteration_over_a_list` | Unit | `for r in repos` with `repos: list[InvoiceRepo]` resolves `r.save()` |
| `rule_ft3_items_on_a_dict` | Unit | `.items()` on `dict[str, InvoiceRepo]` types `v` |
| `rule_ft3_optional_is_unwrapped` | Unit | `repos: Optional[list[InvoiceRepo]]` types `r` |
| `rule_ft4_second_caller_with_another_class_removes_it` | Unit | A caller passing `Other()` leaves no type and no `Flow` edge |
| `rule_ft4_mock_in_a_test_stops_the_type` | Unit | A test passing `Mock()` leaves no type |
| `rule_ft4_callback_stops_it` | Unit | `Thread(target=process)` anywhere leaves `r` untyped |
| `rule_ft4_missing_argument_with_another_default` | Unit | `def f(r=None)` and a caller `f()`: no type |
| `rule_ft5_positional_maps_by_position` | Unit | `def f(a, b)` and `f(X(), Y())`: `a` is typed `X`, `b` typed `Y` |
| `rule_ft5_keyword_maps_by_name` | Unit | `f(b=Y(), a=X())` types `a` as `X` and `b` as `Y` |
| `rule_ft5_method_call_skips_self` | Unit | `def m(self, x)` and `obj.m(X())`: `x` is typed `X` |
| `rule_ft5_constructor_call_skips_self` | Unit | `def __init__(self, r)` and `Class(InvoiceRepo())`: `r` is typed `InvoiceRepo` |
| `rule_ft5_class_qualified_call_maps_self` | Unit | `Class.m(obj, X())` maps `obj` to `self` and `X()` to the next parameter |
| `rule_ft5_extra_argument_maps_to_nothing` | Unit | `def f(a)` and `f(X(), Y())`: `a` is typed `X`, and `Y()` types nothing |
| `rule_ft5_starred_argument_maps_to_nothing` | Unit | `f(*xs)` and `f(**kw)` in a function with no such parameters give `a` no evidence from that call, so `a` takes no class |
| `rule_ft5_args_forwarding` | Unit | `def wrap(*args, **kwargs): process(*args, **kwargs)` and `wrap(InvoiceRepo())` type `r` |
| `rule_ft16_dataclass_positional_fields` | Unit | `@dataclass class Line: item: Item; qty: int` and `Line(Item(), 2)` maps `Item()` to the field `item` and `2` to `qty` |
| `rule_ft16_dataclass_keyword_fields` | Unit | `Line(qty=2, item=Item())` maps by name |
| `rule_ft16_dataclass_with_init_uses_it` | Unit | A `@dataclass` with its own `__init__(self, a)` maps by that `__init__`, not by its fields |
| `rule_ft16_pydantic_keywords_only` | Unit | `class Invoice(BaseModel): customer: Customer` with `Invoice(customer=Customer())` maps `customer`, and `Invoice(Customer())` maps nothing |
| `rule_ft6_conflicted_node_loses_its_edges` | Unit | A type reached in round 1 and contradicted in round 2: no type, no `Flow` edge on it |
| `rule_ft7_returns_type_their_callers` | Unit | A function whose every return is `Invoice()` types its callers' bindings |
| `rule_ft7_fall_through_gets_no_return_type` | Unit | A body that can fall through gets no inferred return |
| `rule_ft7_three_rounds_reach_persist` | Unit | The rounds example resolves `p.save()` with the default limit |
| `rule_ft7_zero_rounds_turns_it_off` | Unit | `FlowRounds::new(0)`: no inferred type, no `Flow` edge, no warning |
| `rule_ft8_flow_rounds_one_stops_and_warns` | Unit | `flow_rounds: 1` on the rounds example: `p.save()` unresolved and one `FlowRoundLimit` warning with no subject, whose message is `flow analysis stopped after 1 rounds with <n> nodes still changing: raise "analysis.flow_rounds"`, `<n>` being the count the run measured |
| `rule_ft9_two_runs_give_the_same_edges` | Unit | Running twice, and with nodes in reverse order, gives equal output |
| `rule_ft10_flow_reference_is_kept` | Unit | `flow_resolved` holds the id of the `r.save` reference |
| `rule_ft11_unreached_caller_counts` | Unit | A caller in a file no root reaches still stops the type when it disagrees |
| `rule_ft12_evidence_counts_agreeing_sites` | Unit | Three agreeing call sites give `evidence == 3` |
| `rule_ft13_bound_once_is_not_inferred` | Unit | `x = Invoice(); x.total()` gives no `InferredType` and a `LocalInference` edge |
| `rule_ft14_attribute_of_a_typed_node_resolves` | Unit | `r.repo.save()` with `r` inferred as `Holder` whose field `repo: Repo` resolves to `Repo.save` |
| `rule_ft15_local_name_bound_twice` | Unit | `def f(c):\n    x = Invoice()\n    if c:\n        x = Invoice()\n    x.total()` gives a `Calls` edge to `Invoice.total` with `Flow` and no `InferredType` |
| `acme_flow_results` | Unit | On the Acme graph after 2a: the two inferred types and the one `Flow` edge above, and no warning |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Callers outside the workspace | Not planned | 2b counts only the callers it sees, which is why its edges say `Flow` |
| Running 2b only from the changed nodes outward | Later | Same graph, faster index |

## Open questions

| Question | Blocks |
|---|---|
| What counts as a "node still changing": a node whose type changed in the last round, or one whose references were resolved again? | `limit_hit`'s value |
| Is the inferred class of a `Collection` value ("a collection of the elements' class") stored as an `InferredType`, whose `class` must be a class node? `InferredType` cannot say "list of C" | FT2 for collections |
