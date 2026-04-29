# Copilot Workspace Instructions

## Mandatory Development Checklist

- [ ] **Lint**: `uv run ruff check .`
- [ ] **Build**: `uv sync` (run if dependencies changed)
- [ ] **Test**: `uv run pytest`

## Project Overview

**Soc Ops** is a Social Bingo game built with Python (FastAPI + Jinja2 + HTMX). Players find people who match questions to mark squares and get 5 in a row.

## Architecture

```
app/
├── templates/       # Jinja2 HTML templates & components
├── static/          # CSS & JS assets
├── models.py        # Pydantic models
├── game_logic.py    # Board generation & bingo detection
├── game_service.py  # Session management
├── data.py          # Question bank
└── main.py          # FastAPI routes & HTMX endpoints
tests/               # API & game logic tests
```

## Key Commands

```bash
uv run uvicorn app.main:app --reload --port 8000  # Dev server
uv run pytest                                       # Tests
uv run ruff check .                                 # Lint
```

## Styling & Design

- Custom CSS utilities in `app/static/css/app.css` ([utilities guide](.github/instructions/css-utilities.instructions.md))
- Frontend design guidelines ([design guide](.github/instructions/frontend-design.instructions.md))

## State Management

- Server-side `GameSession` with cookie persistence
- HTMX for partial page updates

## General Instructions

See [.github/instructions/general.instructions.md](.github/instructions/general.instructions.md) for workspace conventions.