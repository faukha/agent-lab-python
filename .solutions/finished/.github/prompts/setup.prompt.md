---
agent: agent
description: Get my development workspace ready
tools: ['execute/runTask', 'execute/runInTerminal', 'read', 'search', 'todo']
---

Goal: set up and run the workspace locally.

## Mandatory Dev Checklist
- [ ] Lint: `uv run ruff check .`
- [ ] Build/sync: `uv sync`
- [ ] Test: `uv run pytest`

## Run Checklist
- [ ] Verify Python 3.13+ and uv
- [ ] Start server: `uv run uvicorn app.main:app --reload --port 8000`
- [ ] Open in external browser: `"$BROWSER" http://localhost:8000` (or direct user to http://localhost:8000)
- [ ] Give a short workspace welcome tour

Do not use VS Code Simple Browser; HTMX needs a full browser.