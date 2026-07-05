# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

"Spendly" — a Flask + SQLite expense tracker built as a **step-by-step teaching scaffold**. Most of the app is intentionally unimplemented: routes return placeholder strings (e.g. `"Add expense — coming in Step 7"`) and `database/db.py` is a spec comment, not code. The work is to fill these in step by step. Do not scaffold beyond the step being requested unless asked.

## Commands

```bash
python -m venv venv && venv\Scripts\activate   # Windows (PowerShell/cmd)
pip install -r requirements.txt

python app.py            # runs on http://127.0.0.1:5001 (debug=True), NOT the default 5000

pytest                   # run all tests (none exist yet — students add them)
pytest path/to/test.py::test_name   # run a single test
```

## Architecture

- **`app.py`** — the single Flask entry point holding all routes. Real routes (`/`, `/register`, `/login`) render templates; everything else (`/logout`, `/profile`, `/expenses/add`, `/expenses/<id>/edit`, `/expenses/<id>/delete`) is a placeholder awaiting a specific step.
- **`database/db.py`** — currently a spec. When implemented it must expose exactly three functions: `get_db()` (SQLite connection with `row_factory` set and foreign keys enabled), `init_db()` (all tables via `CREATE TABLE IF NOT EXISTS`), and `seed_db()` (sample dev data). The DB file is `expense_tracker.db` (gitignored).
- **`templates/`** — Jinja2. `base.html` defines the shared shell (navbar, footer, `{% block %}` slots for `title`/`head`/`content`/`scripts`); all pages extend it. Link internally with `url_for('<route_fn>')`, never hardcoded paths.
- **`static/`** — `css/style.css` (uses DM Serif Display / DM Sans from Google Fonts) and `js/main.js` (empty placeholder, filled in as features are built).

## Stack

Flask 3.1 + Werkzeug 3.1, stdlib `sqlite3` (no ORM), pytest + pytest-flask. Python only, no build step.

## Notes

- `__MACOSX/` and `.DS_Store` are macOS archive cruft — ignore them.
