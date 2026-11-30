---
name: python-project
description: Python project conventions — uv, ruff, pytest, type hints, PEP 8
---

## Python Project Standards

### Package Management
- Use `uv` for all Python package management
- Create venvs with `uv venv`, install deps with `uv pip install` or `uv sync`
- Prefer `pyproject.toml` over `setup.py` or `requirements.txt`

### Code Quality
- Format with `ruff format`, lint with `ruff check --fix`
- Use type hints on all function signatures
- Follow PEP 8 naming conventions (snake_case functions, PascalCase classes)
- Prefer f-strings over `.format()` or `%`

### Testing
- Run tests with `uv run pytest --tb=short -v`
- Use pytest fixtures over unittest setUp/tearDown
- Name test files `test_*.py`, test functions `test_*`
- Use `--cov` for coverage reports

### Project Structure
- `src/` layout for packages, flat layout for small projects
- `__init__.py` only when needed for explicit exports
- Keep modules focused — one responsibility per file

### Error Handling
- Use specific exception types, not bare `except`
- Add context to re-raised exceptions with `from`
- Log errors with structured data (key=value pairs)
