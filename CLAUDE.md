# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Environment

- **Python**: 3.13.11 (pinned in `.python-version`)
- **Package manager**: uv 0.10.6
- **Virtual environment**: `.venv/` (managed by uv)

## Common Commands

```bash
# Run a script
uv run main.py

# Add a dependency
uv add <package>

# Add a dev dependency
uv add --dev <package>

# Remove a dependency
uv remove <package>

# Sync dependencies from uv.lock
uv sync

# Run tests (once pytest is added)
uv run pytest

# Run a single test
uv run pytest tests/test_file.py::test_function
```

## Project Structure

This is an early-stage project. The entry point is `main.py`. Dependencies are declared in `pyproject.toml` and locked in `uv.lock`.

## Dependency Management

Always use `uv add` / `uv remove` to manage dependencies — never edit `pyproject.toml` or `uv.lock` by hand. After any dependency change, `uv.lock` is updated automatically and should be committed.
