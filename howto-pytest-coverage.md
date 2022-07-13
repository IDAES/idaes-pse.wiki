# How to: run pytest and generate test coverage reports locally

## Example A

### Assumptions

- You're working on a test file named `test_multiperiod.py`

### Steps

Run the following command:

```sh
pytest --cov --cov-report html:.cov-report/ --cov-report term -k test_multiperiod
```

A coverage report will be generated:

- In text format, displayed directly in the terminal
- In HTML format (interactive): open the `.cov-report/index.html` file with a web browser

## Further reading

- The [Reporting section](https://pytest-cov.readthedocs.io/en/latest/reporting.html) of the [documentation for the pytest-cov](https://pytest-cov.readthedocs.io/en/latest) plugin