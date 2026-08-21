# Contributing & Development

## Local dev setup

Start from [[Installation]] to get a working `uv sync` environment and a server that runs. Beyond that baseline, day-to-day development typically runs backend and frontend as two separate processes so the frontend gets hot-reload:

```bash
# Terminal 1 - backend, bound to a dev port with verbose debug logging
uv run python main.py --host 0.0.0.0 --port 8001 --debug-all

# Terminal 2 - frontend dev server (proxies API calls to the backend above)
cd frontend
npm install
npm run dev   # http://localhost:5173
```

In normal (non-dev) use there's no separate frontend process - `frontend/dist` is built and served directly by the FastAPI process. For dev work you rebuild it into that same `dist/` when you want to see changes reflected through the single-process path (`npm run build`).

## Where the project's own instructions live

`CLAUDE.md` at the repo root is the single source of truth for backend architecture, SDK integration details, and hard development requirements (e.g. "server-side code is managed via `uv`", "frontend is Vue 3 + Pinia + Vite, `static/` is sunset", "all Python must pass Ruff before committing"). `frontend/CLAUDE.md` covers frontend architecture specifically (store layout, component directory map, routing). `TOOL_HANDLERS.md` documents how to add a new tool-call visualization handler. Read the relevant one before making a non-trivial change - these are the project's real conventions, not just docs.

## Running tests

**Backend** (pytest, configured in `pyproject.toml` under `[tool.pytest.ini_options]`, tests live in `src/tests/`):

```bash
uv run pytest src/tests/ -v                        # full suite
uv run pytest src/tests/test_session_manager.py -v # one file
uv run pytest src/tests/ --cov=src --cov-report=html
```

Tests marked `slow` are deselected by default (`addopts = "--tb=short -v -m 'not slow'"` in `pyproject.toml`); include them explicitly with `-m slow` if you need to.

**Frontend** (Vitest + Vue Test Utils + Testing Library, config in `frontend/vitest.config.js`):

```bash
cd frontend
npm test              # single run (CI-style)
npm run test:watch    # watch mode
npm run test:coverage # with coverage report
```

There's also an end-to-end suite on Playwright (`frontend/playwright.config.ts`):

```bash
cd frontend
npm run test:e2e
```

## Linting and formatting

Ruff is required on the backend - `pyproject.toml` configures `[tool.ruff]` (line length 100, `E`/`W`/`F`/`I`/`N`/`UP`/`B` rule sets). Run `uv run ruff check --fix src/` on anything you touch before committing; `CLAUDE.md` calls this out as a hard requirement, not a suggestion. `black` and `isort` are also present as optional dev dependencies for formatting.

## Branch and PR conventions

There's no separate `CONTRIBUTING.md` in the repo - the README's contributing section is short and direct:

1. Fork the repository.
2. Create a feature branch.
3. Submit a pull request with a clear description.

Looking at the actual commit history, the project consistently uses a `type: short description (#issue)` commit style (`feat:`, `fix:`, `perf:`, `chore:`, etc.), and releases are tagged `vX.Y.Z` with a matching `CHANGELOG.md` entry and GitHub Release - see [[What's New]]. Following that convention (small, typed commits referencing an issue where one exists) will make a PR easiest to review.

## License

The project is licensed **CC BY-NC-SA 4.0** (`LICENSE.md`) - free for personal, educational, and research use; commercial use requires permission; adaptations must be shared under the same license. Keep that in mind for anything you contribute.

## See also

- [[Installation]]
- [[What's New]]
- [[API Reference]]
