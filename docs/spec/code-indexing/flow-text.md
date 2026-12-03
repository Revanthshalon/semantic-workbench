# Feature: Flow text

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I20`
Depends on: [flow-types](./flow-types.md)

## Objective

Paths and topic names are often built from names: a constant in another file, a settings default, or a parameter of a helper. Stage 2b works out the text of such values along the same edges it uses for classes. Unlike classes, text is not agreed between callers but copied: a hole that names a parameter is filled at each call site, and each copy belongs to its caller. Route paths, HTTP calls and messages read this text. When it is done, `get(f"/invoices/{invoice_id}")` through a helper gives the HTTP call a copy `{?}/v1/invoices/{?}` owned by the caller, and a prefix given as `settings.API_PREFIX` takes its default, marked as using defaults.

## Interface

```rust
// src/use_cases/index/flow.rs
pub enum TextPart { Text(String), Unknown }
pub struct Text { pub parts: Vec<TextPart>, pub uses_defaults: bool }

/// One copy of a value's text, owned by the caller it was carried to.
pub struct TextCopy {
    pub owner: NodeId,       // the node whose call made this copy, or the node the value is in
    pub site: Site,          // the owner's call to the helper, or the value's own site
    pub text: Text,
}

pub struct CarriedText { /* lookup by the call site that holds the value */ }
impl CarriedText {
    /// Every copy of the text of the argument `slot` of the call site at (`from`, `site`).
    pub fn copies(&self, from: NodeId, site: &Site, slot: &Slot) -> &[TextCopy];
    /// The text of a shape seen from a node, with no copies (for prefixes and names that hold no parameter).
    pub fn text_of(&self, shape: &Shape, seen_from: NodeId) -> Option<Text>;
}
```

`Text` renders unknown parts as `{?}`.

The text of a value:

| Shape | Its text |
|---|---|
| `Text(v)` | `v` |
| `Template(parts)` | The parts joined, each `Hole(name)` filled with the text of `Name(name)`, each `Unknown` as `{?}` |
| `Name(n)`, `n` bound once, at module level in any file (found through imports) or in the function, to a value with text | That text |
| `Name(obj.X)`, `obj` an instance of a class whose field `X` has a text default | The default, with `uses_defaults` |
| `Name(p)`, `p` a parameter of the function the value is in | Filled at each call site (FX3) |
| Anything else | Unknown, written `{?}` |

## Rules

| Id | Rule | Enforced |
|---|---|---|
| FX1 | The text of a value is worked out by the table above. A part that cannot be worked out is `Unknown` | Indexer |
| FX2 | `Name(obj.X)`, where `obj` has a class (declared, bound once or inferred) whose `Field` `X` has a string default, takes the default's text, and the text is marked `uses_defaults`, because the environment may change it at run time | Indexer |
| FX3 | When a value's text has a hole that names a parameter of its function, the hole is filled at each call site of that function with that call site's argument, matched to the parameter by [FT5](./flow-types.md), making one copy per call site, owned by the caller and placed at its call. When the caller's argument is itself a parameter, the copy is carried up again, at most `analysis.flow_rounds` call levels in all. A hole that fills one whole path segment (between `/` and `/`, or between `/` and the end) is the exception: it stays `{?}` in place and is not carried. Any other parameter hole (part of a segment, or the whole path) is carried | Indexer |
| FX4 | A hole that names an attribute of `self` set in `__init__` from a parameter, such as a client class's base URL, is filled from the arguments of the call that created the receiver, matched to `__init__`'s parameters by [FT5](./flow-types.md) and [FT16](./flow-types.md). The caller's receiver must be a name bound once to that call | Indexer |
| FX5 | A copy that is still waiting on a parameter when the level limit is reached is dropped, and `FlowRoundLimit` says so ([FT8](./flow-types.md)) | Indexer |
| FX6 | Text is never stored. It shows only in what it fills: a route path, a `Requests` edge, a `Sends` edge, an unmatched call or message | Indexer |
| FX7 | `analysis.flow_rounds: 0` stops carrying types and text across calls only. Text worked out inside one function, such as constants and `BASE + "/x"`, is still worked out, so route prefixes and URLs given as constants keep their text | Indexer |

## Behaviour

**A helper.**

```python
# ledger/billing_client.py
BASE = "/v1"
def get(path):
    return httpx.get(f"{BILLING_URL}{BASE}{path}")    # the path holds the parameter `path`

# ledger/clients.py
def fetch_invoice(invoice_id):
    return get(f"/invoices/{invoice_id}")              # fills `path`: /invoices/{?}
```

`invoice_id` fills the whole segment `/{invoice_id}`, so it stays `{?}` in place (FX3): the text `/invoices/{?}` is not carried to the callers of `fetch_invoice`. `path` in `get` is the whole path, so it is carried.

The HTTP call in `get` gets one copy for the call in `fetch_invoice`: `{?}/v1/invoices/{?}`, owned by `fetch_invoice` at its call to `get`. A second caller `get("/receipts")` gives a second copy `{?}/v1/receipts`, owned by that caller.

**A client class.**

```python
class BillingClient:
    def __init__(self, base_url): self.http = httpx.Client(base_url=base_url)
    def invoice(self, invoice_id): return self.http.get(f"/invoices/{invoice_id}")

billing = BillingClient("http://billing:8000/v1")
billing.invoice(7)          # base URL http://billing:8000/v1, path /invoices/{?}
```

**A settings default.** `class Settings(BaseSettings): API_PREFIX: str = "/api"` and `settings = Settings()`: `prefix=settings.API_PREFIX` has the text `/api` with `uses_defaults`.

**Acme Shop.** `BILLING_URL = "http://api:8000"` in `clients.py`, so `f"{BILLING_URL}/v1/invoices/{invoice_id}"` in `fetch_invoice` has the text `http://api:8000/v1/invoices/{?}`. `"kafka:9092"` and `"invoice.created"` are literals. `fetch_invoice(invoice_id)`'s hole fills one whole segment, so it stays `{?}` and the `Requests` edge starts at `fetch_invoice`, not at its caller `add_entry`.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_fx1_constant_in_another_file_gives_text` | Unit | `from a import BASE` with `BASE = "/v1"` in `a.py`: `Name("BASE")` has text `/v1` |
| `rule_fx1_name_bound_twice_is_unknown` | Unit | `BASE` bound twice: `{?}` |
| `rule_fx2_settings_default` | Unit | `settings.API_PREFIX` gives `/api` with `uses_defaults == true` |
| `rule_fx3_helper_filled_at_two_call_sites` | Unit | `get` called from two functions gives two copies, each owned by its caller, with the caller's call site |
| `rule_fx3_carried_up_two_levels` | Unit | `a(p) → b(q) → httpx.get(q)` with `a("/x")` gives a copy owned by the caller of `a` |
| `rule_fx4_positional_argument_maps_to_base_url` | Unit | `class BillingClient:\n    def __init__(self, base_url): self.base_url = base_url` and `BillingClient("http://billing:8000/v1")`: the argument maps to `base_url`, skipping `self`, and the field's text is `http://billing:8000/v1` |
| `rule_fx4_keyword_argument_maps_to_base_url` | Unit | `BillingClient(base_url="http://billing:8000/v1")` gives the same text |
| `rule_fx4_client_class_base_url` | Unit | `BillingClient("http://billing:8000/v1").invoice(7)` gives base URL `http://billing:8000/v1` |
| `rule_fx5_copy_beyond_the_limit_is_dropped` | Unit | With `flow_rounds: 1`, the two-level chain gives no copy for the outer caller and raises `FlowRoundLimit` |
| `rule_fx3_whole_segment_hole_stays_in_place` | Unit | `get(f"/invoices/{invoice_id}")` in `fetch_invoice`: no copy is made for the caller of `fetch_invoice`; the text is `/invoices/{?}` |
| `rule_fx3_partial_segment_hole_is_carried` | Unit | `get(f"/invoices/inv-{n}")`: the hole is part of a segment and is carried to the callers |
| `rule_fx7_rounds_zero_still_works_out_constants` | Unit | With `flow_rounds: 0`, `BASE + "/x"` with `BASE = "/v1"` has text `/v1/x`, and a helper call gets no copy |
| `acme_fetch_invoice_text` | Unit | The URL argument of `httpx.get` in `fetch_invoice` has text `http://api:8000/v1/invoices/{?}` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| Values read from the environment or a file at run time | Not planned | They exist only at run time; written `{?}` |

## Open questions

| Question | Blocks |
|---|---|
| Does FX2 apply to a field default of any workspace class, or only of a pydantic `BaseSettings` subclass? python-parsing.md says "such as a pydantic `BaseSettings`" | `rule_fx2_settings_default` for plain classes |
| `str.format` keyword fields filled from a dict, and `%` formatting, are not listed | FX1 for those forms |
