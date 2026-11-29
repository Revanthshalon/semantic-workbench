# Feature: Tests to run for a change

Status: draft
Module: [`queries`](./README.md)
Capabilities: `Q12`
Depends on: [node-ref](./node-ref.md), [walk](./walk.md)

## Objective

`tests_to_run` (the command `workbench impact --tests`, the UTCP tool `tests`) lists the test functions to run when one or more nodes change, as pytest node ids such as `tests/test_api.py::test_get_invoice`. It finds them through the tests that reach the node, the fixtures they use, and the API tests that call a route with `TestClient`. Like reach, the list may include a test that only might run the node, and can miss one that reaches it only through an unresolved call. When it is done, `tests_to_run` returns the sorted test ids for some nodes or for every node of a file.

## Interface

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum TestsFor { Nodes(Vec<NodeRef>), File(FileRef) }

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct TestCase { pub id: String, pub location: Location }   // id: tests/test_api.py::TestInvoices::test_get

#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
pub struct TestList { pub tests: Vec<TestCase> }

pub async fn tests_to_run<S: GraphStore, F: Files>(
    ctx: &QueryContext<S, F>, of: &TestsFor,
) -> Result<Answer<TestList>, QueryError>;
```

What a test file, a test function and a fixture are is [pytest-fixtures](../code-indexing/pytest-fixtures.md)'s: a test function is a `Function` named `test_*`, or a `Method` named `test_*` in a class named `Test*`, in a test file. The edges reach follows are [reach](../code-indexing/reach.md)'s.

## Rules

| Id | Rule | Enforced |
|---|---|---|
| QY39 | Reach narrows the search to the test files whose test root reaches a changed node. Inside those files, a walk backwards from each changed node, over the edges reach follows, stops at each test function it meets | Command |
| QY40 | Each test is a pytest node id: the test file's path in its project, `::`, the class name and `::` for a method, then the function name. Tests are sorted by id, each listed once | Command |
| QY41 | `TestsFor::File` takes every node of the file, and gives the same list as naming each of them | Command |

## Behaviour

**A handler.** `get_invoice` lists `tests/test_api.py::test_get_invoice`, found through the `Requests` edge from `TestClient` (QY39).

**A fixture.** The fixture `repo` lists `test_get_invoice`, through its `Injects` edge (QY39).

**A service function.** A change in `services.py` lists the tests in `tests/test_services.py`, among them `tests/test_services.py::test_process` (QY39).

**A method test.** A test method `test_x` in `class TestInvoices` gives `tests/test_api.py::TestInvoices::test_x` (QY40).

**A file.** `TestsFor::File(billing-api:src/billing/services.py)` gives the same list as naming each of its nodes (QY41).

**No test.** A node no test reaches gives an empty list and no error ([QY4](./query-results.md#rules)).

## Errors

| Condition | Error or code | Exit code |
|---|---|---|
| A node is not found or is ambiguous | `QueryError::NotFound`, `QueryError::Ambiguous` ([QY9](./node-ref.md#rules)) | `n/a` |
| The file has no record | `QueryError::NotFound { asked }` | `n/a` |
| Never indexed | `QueryError::Store(StoreError::NotIndexed)` | `n/a` |

## Success criteria

| Test | Level | Asserts |
|---|---|---|
| `handler_change_lists_test_get_invoice` | Unit | `tests/test_api.py::test_get_invoice`, found through `Requests` from `TestClient` (QY39) |
| `fixture_change_lists_the_tests_that_use_it` | Unit | The fixture `repo` lists `test_get_invoice`, through `Injects` (QY39) |
| `services_change_lists_the_tests_of_test_services` | Unit | The tests in `tests/test_services.py` (QY39) |
| `method_test_id_names_its_class` | Unit | A test method in `class TestInvoices`, added to the fixture, gives `tests/test_api.py::TestInvoices::test_x` (QY40) |
| `tests_are_sorted_and_listed_once` | Unit | Two nodes reached by the same test give it once, and the ids are in sorted order (QY40) |
| `file_option_covers_every_node_of_the_file` | Unit | The same list as giving each node (QY41) |
| `node_no_test_reaches_gives_an_empty_list` | Unit | Empty, and no error (QY4) |

## Out of scope (deferred)

None.

## Open questions

| Question | Blocks |
|---|---|
| Whether the backwards walk has a depth limit, or only the walk's node budget | QY39 on deep call chains |
| Whether a fixture reached by the walk ends it, as a test function does, or the walk continues to the tests that use it | QY39 through fixtures used by fixtures |
| Whether `tests_to_run` returns `truncated` with the ids left out when the walk budget is reached | QY2 for this feature |
