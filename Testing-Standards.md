# Code Testing

All models and tools within the IDAES code base are expected to have accompanying tests, which check for both coding errors and final results.

## Testing Tools

All IDAES tests are written using `pytest` ([pytest documentation](https://readthedocs.org/projects/pytest/)). `pytest` automatically identifies test modules, classes and methods, thus the following guidelines should be followed when creating tests:

* Test modules should be contained in a folder named `tests`, generally as a sub-folder of the code being tested.
* Test files must start with `test_`, and conversely non-test files should avoid having `test` in their names.
* Test files must contain one or more methods which start with `test_`
* Tests can also be organized into `classes`, which must start with `Test`.

## Types of Tests

IDAES test are divided into three categories, which are used for organizing tests into different levels of rigor and complexity (and thus execution time). Lower level tests are are expected to run frequently, and thus need to keep execution time to a minimum to avoid delays, whilst higher level tests are run less frequently and can thus take longer to complete. The three categories used by IDAES are: 

* `unit`: Unit tests are used to test basic functionality and execution of individual parts of the code. Within IDAES, these tests are generally used to test model construction, but not model solutions. These tests should be fast to run (less than 2 seconds), and should not require the use of a solver.
 Unit tests should ideally cover all lines of code within a model with the exception of those requiring a solver to complete (initialization and final solves).
* `component`: Component tests are used to test model solutions for single example cases in order to check that a model can be solved. These test obviously require the use of a solver, but should still be relatively quick to execute (ideally less than 10 seconds).
* `integration`: The final level of tests are integration tests, which are used for longer duration verification and validation tests. These tests are used to confirm model accuracy and robustness over a wide range of conditions, and as such can take longer to execute. `integration` tests are also used to execute all examples in the IDAES Examples to ensure that any changes to the core codebase do not break the examples.

As a general rule, any tool or module should have a set of `unit` and `component` tests that exercise and solve all possible options/combinations for a single (generally simple) test case to confirm that the code works as expected and can be solved. Each model or tool should also have a more extensive suite of `integration` tests which test and verify the accuracy and robustness of the model/tool over as wide a range of conditions as possible.

## When and How to Run Tests

Developers should run the `unit ` and `component` tests at a minimum before creating a Pull Request in order to avoid test failures on the PR. A PR must pass all tests (including `integration` tests) before it will be merged, thus it is best to identify these early. It is also a good idea to run the `integration` tests unless you are certain your changes will not affect the examples. The IDAES tests can be run from the command line using the following command:

```
>>> pytest
```

### Running Specific Tests

Pytest can be used to run tests in a specific path or file using:

```
>>> pytest PATH
```

Pytest can also be directed to run tests with specific marks:

```
>>> pytest -m unit  # Only run tests with the "unit" mark
>>> pytest -m "not integration"  # Run all tests in PATH that do not have the "integration" mark
```

## Automated Testing

IDAES Also used automated testing via GitHub Actions to run the test suite on all Pull Requests to the main repository, as well as to run regularly scheduled tests of the current code.

# Testing Standards

# How to Write Good Tests

Writing tests is something of an art form, and it takes a while to learn what should be tested and how best to acheive this. Below are some suggestions compiled from the experience of the IDAES developers.

## Things to Include

* All tests should include a `pytest.mark` to indicate the type of test.
* Tests should be written that execute all branches in conditional statements, and should check to make sure the correct branch was taken.
* Any `Exceptions` raised by the code should be tested. You can use `pytest.raises(ExceptionType, matches=str)` to check that the correct type of `Exception` was raised and that the message matches the expected string.
* When testing model solution, always begin by checking that the solver returned an optimal solution.

```
results = solver.solve(model)
assert results.solver.termination_condition == TerminationCondition.optimal
assert results.solver.status == SolverStatus.ok
```

* When testing model solutions, check for as many key variables as possible. Include intermediate variables as well to help narrow down any failures.
* Also keep in mind solver tolerances when testing results. The default solver tolerance is `1e-6`, so you should you should try to test to a slightly looser tolerance (we often use `1e-5`). Be aware that IPOPTs tolerance is both absolute and relative.

## Things to Avoid

* Tests should always contain an `assert` statement (or equivalent). It is easy to write a test that executes the code, but unless you add checks for specific behaviors all the test will tell you is if there are any `Exceptions` during execution.