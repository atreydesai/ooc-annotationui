## Requirements

- Python 3.10 or higher
- [uv](https://github.com/astral-sh/uv) for package management

## Installation

```bash
pip install -e ".[dev]"
```

## Development Setup

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd ooc-annotationui
   ```

2. Install dependencies:
   ```bash
   uv pip install -e ".[dev]"
   ```

3. Install pre-commit hooks:
   ```bash
   pre-commit install
   ```

4. Run tests:
   ```bash
   # Using uv (recommended)
   uv run --extra dev pytest

   # Or using the venv Python directly
   python -m pytest
   ```
# Other Stuff

```bash
# Format code
black src tests

# Lint code
ruff check src tests

# Type check
mypy src

# Run tests with coverage
uv run --extra dev pytest
# Coverage options are configured in pyproject.toml
```

## Pre-commit Hooks

Pre-commit hooks are configured to run automatically on commit. To run manually:

```bash
pre-commit run --all-files
```

## Testing

Run tests with:

```bash
uv run --extra dev pytest
```

Or using the venv Python directly:

```bash
python -m pytest
```

Coverage options are automatically configured in `pyproject.toml`. Coverage reports are generated in `htmlcov/` directory and `coverage.xml`.

Coverage reports are generated in `htmlcov/` directory.

## Documentation

Documentation is built using MkDocs. To build and serve locally:

```bash
uv pip install -e ".[docs]"
mkdocs serve
```

To build static documentation:

```bash
mkdocs build
```
