# Feature: Receiver resolution

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I15`
Depends on: [name-lookup](./name-lookup.md)

## Objective

A call such as `invoice.total()` or `self.repo.save()` names a member of a value, not a definition. It resolves only when the value's class is known. This feature resolves such receivers within stage 2a, from what the code declares or binds once: an annotation, a name bound once to a call, `functools.partial`, and members inherited from resolved bases. It also fixes the order of 2a's passes, so that annotations and bases are in place before calls lean on them. Anything 2a cannot type is left to [flow-types](./flow-types.md). When it is done, these calls resolve, each marked `Annotation`, `LocalInference` or `Inherited`.

## Interface

No public items of its own. These rules plug into the lookup of [name-lookup](./name-lookup.md) wherever a name's head is a value (a `Parameter`, `Field`, `Variable`, `Constant` or a name bound in a function) rather than a definition with members.

The class of a value, for this feature:

| Value | Its class |
|---|---|
| A node with exactly one resolved `TypeOf` edge whose annotation is a bare dotted name, `Optional[X]` or `X \| None` (RS18) | That class: `Annotation` |
| A name bound once to `Call(C)`, `C` resolving to a class kind | `C`: `LocalInference` |
| A name bound once to `Call(f)`, `f` resolving to a callable with exactly one resolved `Returns` edge | That class: `LocalInference` |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| RS18 | A reference whose receiver is a `Parameter`, `Field`, `Variable` or `Constant` with exactly one resolved `TypeOf` edge resolves to the member of that class, with `resolved_by: Annotation`, when its annotation is a bare dotted name (`Invoice`, `models.Invoice`), `Optional[X]`, or `X \| None` (also `None \| X`). Any other annotation, such as `list[X]`, `dict[K, V]`, or a string annotation that is not a bare name, leaves the receiver untyped for 2a: the reference stays unresolved for 2b, where [flow typing](./flow-types.md) (FT3) handles element types. This covers `def pay(invoice: Invoice): invoice.total()` and `self.repo.save()` when the class annotates `repo: Repo` | Indexer |
| RS19 | A name bound once (exactly one binding with that `in` and name) to `Call(name)` takes the class that `name` resolves to, or, when `name` resolves to a callable with exactly one resolved `Returns` edge, that class. A reference on it resolves to the member, with `resolved_by: LocalInference`. This holds in a function, at module level, and for a field set once (`self.repo = InvoiceRepo()`) | Indexer |
| RS20 | A name bound once to `partial(f, ...)` or `functools.partial(f, ...)`, with `partial` imported from `functools`, calls `f` when it is called: the call resolves to `f`, with `resolved_by: LocalInference`. The call's arguments follow the ones given to `partial` for 2b | Indexer |
| RS21 | A member not found in a class is looked up in its resolved bases, in Python's method resolution order. A member found that way gives `resolved_by: Inherited`, in place of the rule that found the class | Indexer |
| RS22 | A dotted name walks member by member: `self.repo.save` is the field `repo` of the class around the reference, then `save` on that field's class. A member of a module is its definition. Each step that needs a class uses RS18 or RS19; the first rule that typed a step names the edge, unless RS21 applies | Indexer |
| RS23 | 2a runs its passes in this order: `Imports`; then `Extends`; then `TypeOf` and `Returns`; then every other kind. Within a pass, references are tried in their stored order | Indexer |
| RS24 | A receiver that none of these rules types leaves the reference unresolved for 2b: `obj.method()` with no annotation, a name bound more than once, a parameter, `getattr`, a call through a dict | Indexer |

## Behaviour

- `def pay(invoice: Invoice): invoice.total()` gives `Calls` to `Invoice.total`, `Annotation`.
- `x = Invoice(...)` then `x.total()` in one function gives `Calls` to `Invoice.total`, `LocalInference`. With a second `x = ...` in the function, the call stays unresolved for 2b.
- `client = httpx.Client(...)` at module level: `httpx.Client` is outside the workspace, so `client` has no workspace class; calls on it stay unresolved. HTTP matching reads such clients from their bindings ([http-call-matching](./http-call-matching.md)).
- `class B(A)` with `A.save` and `self.save()` in a method of `B` gives `Calls` to `A.save`, `Inherited`.
- `send = partial(post, url)` then `send(body)` gives `Calls` to `post`.

**Acme Shop.** `engine = create_engine(settings.database_url)` in `db.py`: `settings` is imported from `billing.settings`, where it is bound once to `Settings()`. So the `References` named `settings.database_url` resolves to the field `billing.settings.Settings.database_url`, with `LocalInference`. It is the one `LocalInference` edge of the reference graph.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_rs18_call_through_an_annotation` | Unit | `invoice.total()` with `invoice: Invoice` ends at `Invoice.total`, `Annotation` |
| `rule_rs18_field_annotation` | Unit | `repo: Repo` in the class, `self.repo.save()` ends at `Repo.save`, `Annotation` |
| `rs18_ignores_list_annotation` | Unit | `repos: list[InvoiceRepo]` as a parameter, then `repos.save()`: no edge with `resolved_by: Annotation` exists, and the reference stays unresolved after 2a |
| `rule_rs19_name_bound_once` | Unit | `x = Invoice(); x.total()` ends at `Invoice.total`, `LocalInference` |
| `rule_rs19_name_bound_twice_stays_unresolved` | Unit | `x = Invoice(); x = Other(); x.total()` stays unresolved after 2a |
| `rule_rs19_field_set_once` | Unit | `self.repo = InvoiceRepo()` then `self.repo.save()` ends at `InvoiceRepo.save`, `LocalInference` |
| `rule_rs19_call_of_a_function_with_a_return_annotation` | Unit | `x = make()` with `def make() -> Invoice` then `x.total()` ends at `Invoice.total` |
| `rule_rs20_call_through_partial` | Unit | `send = partial(post, url); send(b)` ends at `post` |
| `rule_rs21_inherited_member` | Unit | `self.save()` in `B(A)` ends at `A.save`, `Inherited` |
| `rule_rs21_method_resolution_order` | Unit | `class D(B, C)` with `save` on both `B` and `C`: ends at `B.save` |
| `rule_rs23_annotation_before_call` | Unit | A `TypeOf` stored after the call it serves still lets the call resolve |
| `rule_rs24_unannotated_receiver_stays_unresolved` | Unit | `def f(obj): obj.m()` stays unresolved after 2a |
| `acme_settings_field_reference` | Unit | The `References` from `src/billing/db.py` ends at `billing.settings.Settings.database_url`, `LocalInference` |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| RS19's "exactly one resolved `Returns` edge" comes from the reference output. python-parsing.md says "a function with a `Returns` edge". Is `-> Invoice | Receipt`, with two edges, untyped? | `rule_rs19_call_of_a_function_with_a_return_annotation` for unions |
| RS23's pass order comes from the reference output; python-parsing.md is silent. The owner should confirm it | `rule_rs23_annotation_before_call` |
| Which arguments of the `partial` call are carried to `f` for 2b is not given beyond "its arguments follow the ones given to `partial`" | RS20's arguments in [flow-types](./flow-types.md) |
