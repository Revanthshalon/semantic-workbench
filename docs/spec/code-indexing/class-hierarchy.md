# Feature: Class hierarchy

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I15`
Depends on: [receiver-resolution](./receiver-resolution.md)

## Objective

A class's bases say what it extends and what it implements, and a method with the same name as a method of a base overrides it. This feature decides when a base gives `Extends` and when `Implements`, when a method gives an `Overrides` edge, and what happens to a base that is not a class. Reach and `impact` use `Overrides` to go from a call on a base method to every override. When it is done, every base that resolves to a class gives one edge of the right kind, and every method that overrides a resolved base method gives an `Overrides` edge.

## Interface

No public items of its own. It decides the kind of the edge an `Extends` or `Overrides` reference becomes ([python-references](./python-references.md)).

## Rules

| Id | Rule | Enforced |
|---|---|---|
| RS25 | An `Extends` reference that resolves to a `Protocol`, or to a class that has a method with `is_abstract`, gives an `Implements` edge in place of `Extends`. Any other class kind gives `Extends` | Indexer |
| RS26 | An `Extends` reference that resolves to a node that is not a class kind, such as SQLAlchemy's `Base = declarative_base()`, stays unresolved. So the models of one `Base` share no `Extends` edge. SQLAlchemy 2's `class Base(DeclarativeBase)` is a class, and resolves | Indexer |
| RS27 | An `Overrides` reference from a method resolves to the method of the same name in the nearest resolved base, searched up the chain in method resolution order, with `resolved_by: Inherited` (python-parsing.md: `inherited`, "a member found in a resolved base class"). When every base resolved and none has the name, the reference is dropped: it gets no edge, and `drop_reference` marks its row resolved ([SP5](./analysis-pipeline.md)). The next index tries it again, so a method later added to a base gives the edge. When a base is unresolved and none of the resolved bases has the name, the reference stays | Indexer |

## Behaviour

- `class InvoiceRepo(Repo)` where `Repo` is a `Protocol` gives `Implements`.
- `class Store(Base)` where `Base` has `@abstractmethod def save` gives `Implements`.
- `class B(A)` with `def save` on both gives `Overrides` from `B.save` to `A.save`.
- `class B(A)` with `def extra` and no `extra` on `A`: the `Overrides` reference of `extra` is dropped, and tried again at the next index.
- **Acme Shop.** `class InvoiceRow(Base)` and `class OutboxEvent(Base)` with `Base = declarative_base()` in `db.py`: both `Extends` references stay unresolved. `class Invoice(BaseModel)` names a class outside the workspace and stays unresolved. Acme has no `Implements` and no `Overrides` edge; its 6 `Extends` references all stay unresolved.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_rs25_protocol_base_gives_implements` | Unit | A base that is a `Protocol` gives `Implements` and no `Extends` |
| `rule_rs25_abstract_base_gives_implements` | Unit | A base with an abstract method gives `Implements` |
| `rule_rs25_plain_base_gives_extends` | Unit | Kind `Extends` |
| `rule_rs26_variable_base_stays_unresolved` | Unit | `Base = declarative_base(); class M(Base)` leaves the reference unresolved |
| `rule_rs27_override_found_up_the_chain` | Unit | `C(B)`, `B(A)`, `save` on `A` and `C`: `Overrides` from `C.save` to `A.save`, `Inherited` |
| `rule_rs27_no_override_is_dropped` | Unit | All bases resolved, none has the name: no edge, and the reference is not in `unresolved()` |
| `rule_rs27_unresolved_base_keeps_the_reference` | Unit | One base outside the workspace: the reference stays |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Metaclasses and class decorators that change the hierarchy | Not planned | Dynamic code |

## Open questions

| Question | Blocks |
|---|---|
| Is an abstract method found only on the base itself, or anywhere up its chain, for RS25? | RS25 for deep chains |
