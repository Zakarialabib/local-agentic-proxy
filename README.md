# Agentic Proxy Bridge

A local-LLM control-space proxy: a FastAPI backend and React dashboard that connect to LM Studio, with RAG, tool orchestration, MCP/A2A, and observability.

**Status:** Active development. The bridge, chat, RAG, tool registry, MCP/A2A, and observability are implemented. Advanced agentic features are documented in [`docs/AGENTIC_FEATURES.md`](docs/AGENTIC_FEATURES.md); multi-model swarm, speculative tooling, and remote SSE MCP are planned/experimental. This is not production-hardened.

## Architecture

```text
Vite React Web (http://localhost:5173)
  -> Vite dev proxy -> Python FastAPI Proxy (http://localhost:3001)
  -> LM Studio (http://localhost:1234)
```

The backend handles model loading, chat/completions, embeddings, presets, retrieval, tool execution, MCP/A2A, and observability. The frontend provides the Control Space chat, prompt/embedding analyzer, knowledge base, tool registry, and dashboards.

## Stack

- **Frontend:** React 19 + Vite + TypeScript, Tailwind CSS v4, shadcn/ui, Zustand, TanStack Query.
- **Backend:** Python 3.11+, FastAPI, httpx async client, SQLModel/SQLite.
- **Local model server:** LM Studio (OpenAI-compatible API).

## What it does

### Control Space / chat
- Streaming chat with model selection, parameter tuning, and agentic scenario presets.
- Sliding context window that evicts oldest messages while preserving the system prompt.
- Tool-call interception: the proxy can pause generation, execute a tool, and re-prompt the model with the result.

### Prompt & embedding analyzer
- Intent routing with confidence scores.
- Matryoshka Representation Learning (MRL) embedding-dimension selection.
- Preset management, including AI-generated presets.
- Hardware profile and model recommendations.

### Knowledge / RAG
- Ingest raw text, Markdown, or code files into a vectorized knowledge base.
- Query and reranking endpoints for retrieval.
- Explore concepts, entities, and relationships in the context base.

### Tool registry
- Built-in tools include `file_list`, `file_read`, `web_search`, and `query_knowledge_graph`.
- Tool health, execution metrics, circuit breakers, and resilience monitoring.

### MCP & A2A
- List connected MCP servers and their tools.
- Monitor agent-to-agent (A2A) agents, sessions, and channels.
- Agent orchestration endpoint for multi-step pipelines.

### Observability
- Tool health, performance metrics, alerts, and circuit-breaker status.
- Prewarming and VRAM management views.
- Resilience mode and fallback orchestration.

### Advanced agentic features (implemented)
These are described in [`docs/AGENTIC_FEATURES.md`](docs/AGENTIC_FEATURES.md):

- Resilient JSON/XML validation and repair with rollback points.
- Cognition sharding / reasoning escalation to a stronger model.
- Formal context compression for long tool results.
- GBNF grammar injection for structured tool calls.
- Breadcrumb reinjection to preserve reasoning without bloating context.
- Hardware-aware adaptive tuning and embedding coalescing.

### Experimental / planned
- Multi-model swarm (planned).
- Speculative tooling / next-tool prediction (experimental).
- Remote SSE MCP servers (planned).

Do not assume these advanced paths are production-ready. Start with the bridge and chat, then enable features incrementally.

## Quick start

### Prerequisites
- Node.js 18+
- Python 3.11+
- LM Studio running locally with at least one model loaded (`http://localhost:1234`).

### 1. Start LM Studio
Open LM Studio, start the local server on port `1234`, and load a model.

### 2. Configure the backend
Copy the example file and adjust the values:

```bash
cd proxy-bridge-python
cp .env.example .env
```

The defaults point to a local LM Studio on port `1234` and a SQLite database. Edit `.env` for your LM Studio/vLLM URL, bridge bind address/port, and database path.

### 3. Start the backend
Recommended interactive mode:

```bash
cd proxy-bridge-python
python -m cli.main proxy
```

Manual mode:

```bash
cd proxy-bridge-python
uvicorn app.main:app --host 0.0.0.0 --port 3001 --reload
```

### 4. Start the frontend
Open a new terminal:

```bash
cd frontend-vite
npm install
npm run dev
```

Open `http://localhost:5173`.

## CLI testing tool

The backend includes a CLI for testing LM Studio, the proxy, and the full stack.

```bash
cd proxy-bridge-python
pip install -e .
```

Examples:

```bash
lmstudio-test simple -i
lmstudio-test simple
lmstudio-test medium --model qwen3.5-4b
lmstudio-test complex --model qwen3.5-4b
lmstudio-test preset
lmstudio-test run-tests --target proxy
lmstudio-test run-tests --target frontend
lmstudio-test run-tests --target full
lmstudio-test compare <run-id>
lmstudio-test export --format csv -o results.csv
lmstudio-test history
```

See [`proxy-bridge-python/cli/README.md`](proxy-bridge-python/cli/README.md) and [`proxy-bridge-python/cli/TESTING.md`](proxy-bridge-python/cli/TESTING.md) for full command reference.

## Configuration

| Variable | Description | Default |
|---|---|---|
| `LMSTUDIO_BASE_URL` | LM Studio API URL | `http://localhost:1234` |
| `BRIDGE_HOST` | Proxy bind address | `0.0.0.0` |
| `BRIDGE_PORT` | Proxy port | `3001` |
| `DATABASE_URL` | SQLAlchemy database URL | SQLite path under the backend |

Frontend settings (LM Studio host, port, theme, polling) are persisted in `localStorage` through the settings dialog.

## API

The full reference is in [`docs/api_reference.md`](docs/api_reference.md). Key endpoints:

- `GET /health`, `/status`, `/api/status` — connectivity and system status.
- `GET /v1/models`, `POST /api/v1/models/load` — model listing/loading.
- `POST /v1/chat/completions`, `/v1/completions` — OpenAI-compatible chat/completions.
- `POST /v1/embeddings` — embeddings with coalescing.
- `/api/presets/*` — preset management and AI generation.
- `/api/retrieve/*` — retrieval and reranking.
- `/api/observability/*` — tool health, metrics, circuit breakers, prewarming, VRAM.
- `/api/mcp/*` — MCP server/tool listing.
- `/api/ace/*` — agent communication engine agents/sessions/channels.
- `POST /v1/agent/orchestrate` — agentic pipeline orchestration.
- `/api/worklog/*` — worklog entries.

## Documentation

- [`docs/AGENTIC_FEATURES.md`](docs/AGENTIC_FEATURES.md) — implementation status and advanced architecture.
- [`docs/api_reference.md`](docs/api_reference.md) — endpoint reference.
- [`docs/user_guide.md`](docs/user_guide.md) — step-by-step workflows.
- [`docs/model_configuration_guide.md`](docs/model_configuration_guide.md) — model-specific recommendations.
- [`docs/scenario_presets.md`](docs/scenario_presets.md) — scenario templates.
- [`docs/performance_tuning.md`](docs/performance_tuning.md) — optimization notes.
- [`docs/testing_guide.md`](docs/testing_guide.md) — testing suite.
- [`docs/vllm_orchestration_guide.md`](docs/vllm_orchestration_guide.md) — advanced vLLM serving and swarm setup.

## Project structure

```text
Agentic-Proxy-Bridge/
├── frontend-vite/          # React + Vite dashboard
├── proxy-bridge-python/    # FastAPI backend, CLI, tests
├── docs/                   # Architecture, API, models, testing
├── public/                 # Static assets
└── README.md
```

## Troubleshooting

- **Backend won’t start:** check port `3001`, install backend dependencies, and verify `LMSTUDIO_BASE_URL`.
- **Frontend import errors:** clear `frontend-vite/node_modules/.vite` and restart `npm run dev`.
- **LM Studio connection failed:** ensure LM Studio is running and a model is loaded.
- **CLI tests fail:** start the backend first, then run the target test.

## License

No license file is currently included. Add a `LICENSE` before public distribution.