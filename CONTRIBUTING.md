# Contributing

## Local setup

1. Create a virtual environment with Python 3.12 or newer.
2. Install the project and dev tooling with `python -m pip install -e .[dev]`.
3. Run checks before opening a pull request:
   - `PYTHONPATH=src python -m unittest discover -s tests`
   - `python -m ruff check .`
   - `python -m mypy src tests`

## Pull requests

- Keep changes focused and include tests for behavior changes.
- Update documentation when user-facing behavior or commands change.
- Make sure CI is green before requesting review.
