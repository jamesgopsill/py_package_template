# Python Package Template

A template repo that has some sensible defaults in setting up a python package for others to use.

## I just want to use the package

To install the package within your environment call:

```
pip install git+https://github.com/jamesgopsill/py_package_template.git#egg=gtr
```

## Development

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements_dev.txt
pip install -e .
```

`ty` is the LSP used and `ruff` is the linting and formatter.

## Type Checking

`mypy` provides type checking across the package to ensure all types are defined across the package. You can check the package conforms be calling:

```bash
mypy my_package
```

## Testing

All tests can be found in the `tests` folder. To run them all call:

```bash
python -m unittest -v
```

Or individually

```bash
python -m unittest tests/test_add.py
```

## Github Actions

The repo features two GitHub actions (`.github/workflows`) that run automatically on a pull request to main. One performs the type checking and the other runs the unit tests.

## Documentation

Documentation is generated using `pdoc`. To serve them on a local server use:

```bash
pdoc my_package
```

To generate them, use:

```bash
pdoc my_package -o ./docs
```

