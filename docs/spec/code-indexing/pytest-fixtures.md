# Feature: pytest fixtures

Status: draft
Module: [`code-indexing`](./README.md)
Capabilities: `I22`
Depends on: [name-lookup](./name-lookup.md)

## Objective

pytest calls test functions and passes fixtures in by name, so no code in the workspace calls them. This feature says which files are test files, which functions are tests, which functions are fixtures, and how a test or fixture is linked to the fixtures it names, as `Injects` edges. Reach uses test files as roots ([reach](./reach.md)), and `impact --tests` lists the tests to run from these facts ([tests-to-run](../queries/tests-to-run.md)). When it is done, billing's `test_get_invoice` has an `Injects` edge to the fixture `repo` in `conftest.py`.

## Interface

`FrameworkRole::Fixture` is graph-model's ([node-data](../graph-model/node-data.md)). `Injects` from a test or fixture has `resolved_by: Framework` ([E13](../graph-model/provenance-and-resolution.md)).

```rust
// src/use_cases/index/resolve.rs
pub fn is_test_file(path: &RelPath) -> bool;
pub fn is_test_function(node: &Node, parent: Option<&Node>) -> bool;
pub fn fixture_lookup(name: &str, from: &Node, graph: &Graph) -> Option<NodeId>;
```

## Rules

| Id | Rule | Enforced |
|---|---|---|
| PT1 | A test file is a Python file named `test_*.py` or `*_test.py`, a file under a folder named `tests`, or a file named `conftest.py` | Indexer |
| PT2 | A test function is a `Function` named `test_*` in a test file, or a `Method` named `test_*` of a class named `Test*` in a test file | Indexer |
| PT3 | A function decorated `@pytest.fixture` or `@pytest.fixture(...)`, the decorator resolving through the file's imports to `pytest.fixture`, has role `Fixture` | Indexer |
| PT4 | Each parameter of a test function or fixture, other than `self`, `cls` and `request`, gives an `Injects` reference from the function, named the parameter's name, at the parameter's site | Indexer |
| PT5 | Such a reference resolves to the nearest fixture of that name, as pytest looks it up: a fixture in the same file, then in `conftest.py` of the same folder, then in `conftest.py` of each parent folder up to the project root. The edge has `resolved_by: Framework` | Indexer |
| PT6 | `@pytest.mark.usefixtures("name", ...)` on a test function or class gives an `Injects` reference to each named fixture, resolved by PT5 | Indexer |
| PT7 | A fixture with `autouse=True` gives an `Injects` edge from every test function in a test file at or below its file's folder | Indexer |
| PT8 | A fixture name with no fixture in the workspace, such as one from a pytest plugin, stays unresolved | Indexer |

## Behaviour

**Acme Shop.**

```python
# billing-api/tests/conftest.py
@pytest.fixture
def repo():
    return InvoiceRepo()

# billing-api/tests/test_api.py
def test_get_invoice(repo):
    assert TestClient(app).get("/v1/invoices/1").status_code == 200
```

`repo` has role `Fixture`. `test_get_invoice`'s parameter `repo` gives an `Injects` edge from `tests.test_api.test_get_invoice` to `tests.conftest.repo`, `Framework`. `test_get_invoice` is also matched by [http-call-matching](./http-call-matching.md), so it reaches the handler `get_invoice`. `test_process` in `test_services.py` takes no fixture.

**Nearest wins.** A fixture `db` in `tests/conftest.py` and another in `tests/api/conftest.py`: a test in `tests/api/test_x.py` naming `db` injects the one in `tests/api/conftest.py`.

## Errors

None.

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `rule_pt1_test_file_names` | Unit | `test_a.py`, `a_test.py`, `tests/helpers.py` and `conftest.py` are test files; `src/a.py` is not |
| `rule_pt2_test_class_method` | Unit | `TestInvoices.test_get` is a test function; `Helper.test_x` is not |
| `rule_pt3_fixture_role` | Unit | `@pytest.fixture` gives role `Fixture`; `@pytest.fixture(scope="module")` too |
| `rule_pt4_fixture_parameter_gives_injects` | Unit | `test_get_invoice(repo)` gives `Injects` to `repo` |
| `rule_pt4_request_is_not_a_fixture_reference` | Unit | `def test_x(request)` gives no reference |
| `rule_pt5_fixture_in_a_parent_conftest_is_found` | Unit | A fixture in `tests/conftest.py` serves a test in `tests/api/test_x.py` |
| `rule_pt5_nearer_fixture_wins` | Unit | The `tests/api/conftest.py` fixture wins over `tests/conftest.py` |
| `rule_pt6_usefixtures` | Unit | `@pytest.mark.usefixtures("db")` gives `Injects` to `db` |
| `rule_pt7_autouse_reaches_every_test_below` | Unit | An `autouse=True` fixture in `tests/conftest.py` has `Injects` from every test function below `tests/` |
| `rule_pt8_plugin_fixture_stays_unresolved` | Unit | `def test_x(tmp_path)` leaves the reference unresolved |
| `acme_fixture_injects` | Unit | The `Injects` edge from `test_get_invoice` to `repo` |

## Out of scope (deferred)

| What | Deferred to | Why |
|---|---|---|
| `pytest.mark.parametrize` | Later | Not read |
| `impact --tests` | `queries` ([tests-to-run](../queries/tests-to-run.md)) | A query over these facts |

## Open questions

| Question | Blocks |
|---|---|
| Excluding `request` (and which other built-in fixture names) comes from the reference output, not python-parsing.md | `rule_pt4_request_is_not_a_fixture_reference` |
| Does `usefixtures` on a class give `Injects` from the class (not allowed by [E11](../graph-model/edge-kinds.md)) or from each of its test methods? | PT6 on classes |
| Is a fixture in a test class (a `Method` with `@pytest.fixture`) found by PT5? | PT5 for class fixtures |
