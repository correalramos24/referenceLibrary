# uv

This document contains the main features of uv to manage virtual environments,
project development and dependencies in Python.

Official webpage: https://docs.astral.sh/uv/

## Introduction

uv is 10-100x faster than `pip`.

Installation: `curl -LsSf https://astral.sh/uv/install.sh | sh`.

Overview:

* Install Python versions
* Execute Python scripts with dependencies
* Manage projects
* Install and use Python packages

Conda is still the best option for complex scientific dependencies like NumPy, SciPy and TensorFlow. Poetry is a good option but still slower than uv.

## Capabilities

### Execute Python scripts

Scripts can be executed without a project; uv installs the script's dependencies on the fly.

````bash
# Run simple script (may add any parameters)
uv run script-name.py

# Run with specific dependencies:
uv run --with <package_name> script.py

# Run with specific python version:
uv run --python 3.12 script.py
````

uv also supports inline script metadata (PEP 723). Add a header to the script and `uv run script.py` will use it:

````python
# /// script
# requires-python = ">=3.12"
# dependencies = ["requests"]
# ///
````

> `uv add --script script.py requests` adds dependencies to the header.

### Manage projects, dependencies and Python versions

A project can be initiated using `uv init project_name` or use `uv init` in an already created folder.

#### Lock file and behind the scenes workflow

uv replaces pip, pip-tools and virtualenv with a single tool written in Rust.

uv uses the lock file as an essential part of uv. It locks the dependency versions across different environments and provides reproducibility.

The uv.lock file is more complete than a requirements.txt file: it resolves versions for all platforms at once and stores hashes, while requirements.txt only holds pins.

> To generate a requirements.txt file from a uv project use: `uv export -o requirements.txt`

Using `uv sync` command ensures that the working environment will follow the lock file. It can be used to refresh the dependencies (in fact it is triggered every time the dependencies are updated via `uv add`, and before `uv run`).

#### Project dependencies

Dependencies can be added/removed to the project using uv CLI: `uv {add|remove} <package_name>`

````bash
uv init project_name

# First uv add creates .venv and uv.lock, updates pyproject.toml
# and installs the dependencies (equivalent to uv sync).
uv add scikit-learn xgboost

# Specific version
uv add "requests==2.32.3"

# Platform-specific dependency
uv add "uvloop ; sys_platform == 'linux'"
````

#### Dependency groups

Dependencies only needed for development (tests, linters...) can be kept out of the main dependencies:

````bash
uv add --dev pytest            # adds to the "dev" group
uv add --group lint ruff       # adds to a custom group
uv sync --no-dev               # install without dev dependencies
````

### Manage py testing

pytest is the standard testing framework. Add it as a dev dependency (with `pytest-cov` for coverage) so it is not shipped with the package:

````bash
uv add --dev pytest pytest-cov
````

**Project layout.** Use the `src/` layout (`uv init --package` or `uv init --lib` creates it) and keep tests in a separate `tests/` folder. pytest discovers files named `test_*.py` and functions named `test_*`:

````
project_name/
├── pyproject.toml
├── src/
│   └── project_name/
│       ├── __init__.py
│       └── calc.py
└── tests/
    ├── conftest.py      # shared fixtures, loaded automatically
    └── test_calc.py
````

**Configuration** in `pyproject.toml`:

````toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-ra --strict-markers"
markers = ["slow: long running tests"]
````

**Writing tests.** Plain `assert` statements, fixtures for shared setup, `parametrize` to run one test with several inputs and `pytest.raises` for exceptions:

````python
# tests/conftest.py
import pytest

@pytest.fixture
def numbers():
    return [1, 2, 3]
````

````python
# tests/test_calc.py
import pytest
from project_name.calc import add, divide

def test_add():
    assert add(2, 3) == 5

def test_sum(numbers):               # fixture injected by name
    assert sum(numbers) == 6

@pytest.mark.parametrize("a, b, expected", [(1, 1, 2), (-1, 1, 0), (0, 0, 0)])
def test_add_many(a, b, expected):
    assert add(a, b) == expected

def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):
        divide(1, 0)

@pytest.mark.slow
def test_big_input():
    assert add(10**12, 1) == 10**12 + 1
````

> Built-in fixtures: `tmp_path` (temporary folder), `monkeypatch` (patch env vars/attributes), `capsys` (capture output). For mocking use `unittest.mock` or the `pytest-mock` plugin.

**Running tests** (`uv run` syncs the environment first, so the project and dev dependencies are always installed):

````bash
uv run pytest                          # all tests
uv run pytest tests/test_calc.py       # one file
uv run pytest -k "divide"              # tests whose name matches
uv run pytest -m "not slow"            # skip tests marked as slow
uv run pytest -x                       # stop at the first failure
uv run pytest --cov=project_name --cov-report=term-missing   # coverage
````

#### Python versions

Python versions can also be managed via the uv CLI; they must satisfy `requires-python` in pyproject.toml.

```bash
uv python install 3.11 3.13 # install multiple versions
uv python pin 3.12          # writes .python-version in the current folder
uv python list --only-installed
```

## Manage tools

Tools are Python packages that provide a command line interface (e.g. ruff, black, httpie). They are not project dependencies: each tool gets its own isolated virtual environment, so it never conflicts with your projects or other tools (same idea as `pipx`).

There are two ways to use a tool:

* **Run it once** with `uvx` (alias of `uv tool run`): uv creates a temporary, cached environment, runs the command and leaves nothing installed. Useful for occasional commands or trying a tool.
* **Install it** with `uv tool install`: the tool's executables are added to `~/.local/bin`, so the command is available everywhere in PATH. Useful for tools used every day.

````bash
# Run without installing
uvx ruff check .
uvx ruff@0.6.0 check .            # specific version
uvx --from httpie http example.com # package name differs from command name
uvx --with mkdocs-material mkdocs serve  # add extra packages to the tool env

# Install permanently
uv tool install ruff
uv tool list                      # installed tools and their commands
uv tool upgrade ruff              # or --all
uv tool uninstall ruff
uv tool update-shell              # add ~/.local/bin to PATH if missing
````

> If the tool must use the project's dependencies (e.g. pytest, mypy), add it to the project with `uv add --dev` and run it with `uv run pytest` instead.

## From virutalenv to uv

```bash
pip freeze > requirements.txt
uv init .
uv pip install -r requirements.txt
```

## uv in Docker

```bash
FROM python:3.12-slim

# Install uv
COPY --from=ghcr.io/astra-sh/uv:lastest /uv /uvx /bin

# Move to workdir for some stuff
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN uv sync --froze --no-dev --no-editable

COPY . .
CMD ["uv", "run", "python", "app.py"]

```
