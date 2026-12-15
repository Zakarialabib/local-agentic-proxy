# Agent Coding Guidelines

## Project Architecture

This is a Python FastAPI proxy plus a React/Vite dashboard, with an interactive CLI for testing and benchmarking. It proxies requests to LM Studio (or vLLM) and adds retrieval, tools, MCP/A2A, and observability.

- **Frontend** (`frontend-vite/`, port 5173): React 19 + Vite + TypeScript, Tailwind CSS v4, shadcn/ui, Zustand, TanStack Query.
- **Backend** (`proxy-bridge-python/app/`, port 3001): Python 3.11+, FastAPI, httpx, SQLModel/SQLite.
- **CLI** (`proxy-bridge-python/cli/`): Click/Rich TUI and benchmark runners.
- **Model server:** LM Studio on port 1234 (OpenAI-compatible), or vLLM on port 8000.

Flow: browser -> Vite dev proxy -> FastAPI bridge -> LM Studio/vLLM.

## Setup

Backend:

```bash
cd proxy-bridge-python
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
python -m cli.main proxy
```

`python -m cli.main proxy` starts the bridge on `0.0.0.0:3001` and writes `ACTIVE_BACKEND` to `.env`. Manual mode:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 3001 --reload
```

Frontend:

```bash
cd frontend-vite
npm install
npm run dev
```

Open `http://localhost:5173`. The Vite dev server proxies `/api`, `/v1`, `/status`, `/models`, and the other dashboard prefixes to `http://127.0.0.1:3001` (see `vite.config.ts`).

CLI:

```bash
cd proxy-bridge-python
pip install -e .
lmstudio-test --help
lmstudio-test simple -i
lmstudio-test run-tests --target proxy
lmstudio-test run-tests --target frontend
lmstudio-test run-tests --target full
```

Integration targets need the backend and LM Studio running. The live tests in `proxy-bridge-python/tests` are HTTP tests against the running bridge; use `pytest` for those (install `pytest` if needed).

## Code Style

### Python

- Python 3.11+; use type hints on public functions and Pydantic models for request/response payloads.
- Prefer `async` I/O in the backend; do not block the event loop with synchronous LM Studio calls.
- Keep routers thin: validation and response shaping in the router, logic in `app/services`.
- Use SQLModel models in `app/models`; initialize schema in `app/core/database.py`.
- Add tests under `proxy-bridge-python/tests`; keep CLI test runners under `cli/tests`.
- Do not commit `.env`, `*.db`, `build/`, `__pycache__`, or `.venv`.

### TypeScript / React

- TypeScript strict; avoid `any` in new code.
- Function components and hooks; keep components focused and extract logic into hooks/stores.
- Use the existing shadcn/ui primitives and Tailwind design tokens; do not hard-code one-off color values.
- Validate external data with Zod where it crosses a boundary.
- Keep API calls in a small module/hook layer; do not scatter fetch logic across components.

## Key Patterns

- Route handlers return JSON and use the existing response models; add tests for new endpoints.
- Tool execution goes through the tool registry/health path; never trust raw model output.
- Retrieval/agent features are incremental; preserve baseline chat/completions behavior when changing shared code.
- Frontend settings are persisted in `localStorage`; backend configuration is environment-based.
- Advanced agentic features are documented in `docs/AGENTIC_FEATURES.md`; they are not production-hardened.

## File Structure

```text
frontend-vite/
  src/                 # React app, components, stores
proxy-bridge-python/
  app/                 # FastAPI app, routers, services, models
  cli/                 # CLI commands, test runners, TUI
  tests/               # pytest live/integration tests
docs/                  # architecture, API, guides, operational notes
```

## Before Committing

- Run `python -m compileall` on the backend/CLI.
- Run the relevant `lmstudio-test run-tests --target ...` when LM Studio is available.
- Run `npm run build` or `npm run lint` in `frontend-vite` for frontend changes.
- Keep the commit focused; do not mix generated files or scratch scripts into the diff.
- Do not commit `.env`, databases, build output, or IDE/tool state.