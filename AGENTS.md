# AGENTS

Purpose: Help coding agents become productive quickly in this FastAPI + Jinja2 workshop project.

## Quick Start Commands

- Install/sync dependencies: `uv sync`
- Run app (dev): `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`
- Run tests: `uv run pytest`
- Run lint: `uv run ruff check .`

Python requirement: 3.13+

## Architecture Map

- API and app wiring: [app/main.py](app/main.py)
- Session orchestration and game state transitions: [app/game_service.py](app/game_service.py)
- Pure game logic (board generation, toggles, win detection): [app/game_logic.py](app/game_logic.py)
- Data models and enums: [app/models.py](app/models.py)
- Question data/constants: [app/data.py](app/data.py)
- Templates and UI composition: [app/templates](app/templates)
- Static assets: [app/static](app/static)
- Tests: [tests](tests)

Boundary guidance:
- Keep rule logic in app/game_logic.py (pure, deterministic functions).
- Keep request/session orchestration in app/game_service.py and app/main.py.
- Avoid embedding business logic in templates.

## Project Conventions

- Formatting/linting: Ruff with line-length 88 and rules E/F/I/N/W (see [pyproject.toml](pyproject.toml)).
- Prefer type annotations on new/changed Python code.
- Follow test patterns in [tests/test_game_logic.py](tests/test_game_logic.py) and [tests/test_api.py](tests/test_api.py).
- Use existing CSS utility classes in [app/static/css/app.css](app/static/css/app.css).

## Environment Pitfalls

- Do not use VS Code Simple Browser for app preview; use an external browser.
- On Windows, if `uv` is not on PATH after user-level install, use `python -m uv`.
- Session storage is in-memory (game sessions reset on process restart).

## Existing Guidance (Link, Do Not Duplicate)

- Setup and workshop flow: [workshop/GUIDE.md](workshop/GUIDE.md)
- Project overview: [README.md](README.md)
- Contribution process: [CONTRIBUTING.md](CONTRIBUTING.md)
- Repo instruction files:
  - [.github/instructions/general.instructions.md](.github/instructions/general.instructions.md)
  - [.github/instructions/css-utilities.instructions.md](.github/instructions/css-utilities.instructions.md)
  - [.github/instructions/frontend-design.instructions.md](.github/instructions/frontend-design.instructions.md)

## Safe Defaults For Agents

- Before large edits, run tests first to establish baseline.
- After edits to Python logic or routes, run `uv run pytest`.
- After style-heavy UI edits, verify templates render and static paths resolve.
- Keep changes scoped; do not refactor unrelated modules.