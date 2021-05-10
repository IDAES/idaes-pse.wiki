# Code Testing

## Testing Tools

All IDAES tests are written using `pytest` ([pytest documentation](https://readthedocs.org/projects/pytest/)).

# Types of Tests

## When to Run Tests

# Testing Standards

# How to Write Good Tests

## Things to Include

* All tests should include a `pytest.mark` to indicate the type of test.
* Tests should be written that execute all branches in conditional statements, and should check to make sure the correct branch was taken.
* Any `Exceptions` raised by the code should be tested. You can use `pytest.raises(ExceptionType, matches=str)` to check that the correct type of `Exception` was raised and that the message matches the expected string.

## Things to Avoid

* Tests should always contain an `assert` statement (or equivalent). It is easy to write a test that executes the code, but unless you add checks for specific behaviors all the test will tell you is if there are any `Exceptions` during execution.