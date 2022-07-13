# How to: set up pre-commit hooks

## Set up (run once for every environment)

- PR #911 must be merged in (or the files copied manually)

```sh
pip install -r requirements-dev.txt
pre-commit install
```

## Run the pre-commit scripts manually

- Useful to check if they work, etc

```sh
pre-commit run
```

## More information

- [pre-commit homepage](https://pre-commit.com/)