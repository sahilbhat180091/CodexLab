# Repository Guidelines

## Project Structure & Module Organization

This repository is a FastAPI task tracker and a hands-on training lab. `app/main.py` defines HTTP routes, `app/schemas.py` defines Pydantic models, `app/service.py` contains task operations, and `app/store.py` handles JSON persistence. Sample records live in `data/tasks.json`; setup and lab exercises are in `README.md`. There is currently no test directory or separate assets directory.

## Development Commands

Use Python 3.11 or later. From the repository root:

```bash
python -m venv .venv
```

Activate the environment with `source .venv/bin/activate` on macOS/Linux or `.venv\Scripts\Activate.ps1` in PowerShell. Then run:

```bash
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

These commands install dependencies and start the development server. Visit `http://127.0.0.1:8000/docs` for interactive API documentation and `http://127.0.0.1:8000/health` for a health check. No separate build step is configured.

## Coding Style & Naming

Follow the existing Python style: four-space indentation, `snake_case` for functions and variables, and `PascalCase` for models and enums. Use type hints and concise docstrings where they clarify behavior. Keep routes, validation, business logic, and storage in their respective modules. No formatter or linter is configured in the repository.

## Testing Guidelines

No automated test framework or coverage threshold is currently configured. Verify changes using the interactive docs or HTTP requests, and check the relevant examples in the README. For API behavior changes, exercise successful and invalid inputs and confirm persisted results with a subsequent GET. If adding automated tests, place them in `tests/` and use descriptive `test_*.py` filenames. Review changes to `data/tasks.json` after manual testing and avoid committing incidental test data.

## Commits & Pull Requests

Recent commit subjects are short and imperative, sometimes using a prefix such as `docs:`. Describe the change clearly, for example `Fix task status filtering`. Pull requests should explain the behavior changed, describe how it was verified, and link relevant issues when available. Include screenshots only when they help explain a visible change.

## Lab Context

The README describes intentional bugs and an incomplete search exercise. Preserve or change that training behavior according to the task being worked on; update the lab instructions if the exercise itself changes.
