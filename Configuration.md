# Configuration

Wingman reads settings from `.env` in the repository root, or from the process environment. Settings are read once at startup; restart after changing them.

## Models

The fast and strong models use the OpenAI Chat Completions API, so any compatible server works. Include the `/v1` path in their base URLs; for Ollama that's `http://localhost:11434/v1`. Leave `STRONG_MODEL_BASE_URL` empty to use OpenAI's own endpoint, which then uses the Responses API.

The classifier is different. Routing uses [`@langchain/typesafe`](https://www.npmjs.com/package/@langchain/typesafe), which calls a TypeSafe classification API at `<DECISIONS_MODEL_BASE_URL>/v1/systemone`. Give its base URL **without** `/v1`. Compatible Ollama installations can serve this endpoint locally. The issue #9 investigation verified Ollama 0.40.6 with `tev1:0.8b`; do not assume support based on port 11434 alone.

| Variable | Required | Description |
| --- | --- | --- |
| `DECISIONS_MODEL_BASE_URL` | Yes | Base URL of the TypeSafe-compatible classifier, without `/v1`. |
| `DECISIONS_MODEL_NAME` | Yes | Classifier model. |
| `DECISIONS_MODEL_API_KEY` | Yes | API key for the classifier. |
| `FAST_MODEL_BASE_URL` | Yes | Base URL of the fast model, including `/v1`. |
| `FAST_MODEL_NAME` | Yes | Model for simple requests. |
| `FAST_MODEL_API_KEY` | No | API key for the fast model. |
| `STRONG_MODEL_BASE_URL` | No | Base URL of the strong model, including `/v1`. Empty means OpenAI. |
| `STRONG_MODEL_NAME` | Yes | Model for tool use and multi-step work. Must support tool calling. |
| `STRONG_MODEL_API_KEY` | No | API key for the strong model. Required for OpenAI. |

## Storage and scheduling

| Variable | Required | Description |
| --- | --- | --- |
| `POSTGRES_CONNECTION_STRING` | Yes | Required by current settings; stores API catalogue entries, durable conversations and scheduled jobs. |
| `SCHEDULER_ENABLED` | No | `true` enables [scheduled tasks](Scheduled-Tasks). Requires Postgres. |
| `WINGMAN_HOME` | No | Directory holding `.env`, `skills/`, `mcp.config.json` and `memory.lbug`. Defaults to the repository root. |

## Docker sandbox

Docker CLI and a reachable daemon are required for the built-in shell tool. The image is built at runtime from `packages/core/sandbox/Dockerfile`; the repository must remain available under `WINGMAN_HOME`. There is no host-shell mode and `COMMAND_EXECUTION_TARGET` is no longer used.

| Variable | Default | Description |
| --- | --- | --- |
| `SANDBOX_IDLE_TIMEOUT_HOURS` | `24` | Idle retention; minimum `1/60` hour. Expiry removes the container and its temporary files. |
| `SANDBOX_SHUTDOWN_ACTION` | `retain` | `retain` or `stop` for graceful shutdown; stopped containers lose temporary files. |

See [Docker Sandbox](Docker-Sandbox) for networking, limits, recovery and how to save files before removal.

## HTTP server

| Variable | Required | Description |
| --- | --- | --- |
| `WINGMAN_API_TOKEN` | Yes | Bearer token every request must send. The server won't start without it. |
| `PORT` | No | Port to listen on. Default `3000`. The server always binds to `127.0.0.1`. |
| `WEB_ORIGIN` | No | Origin allowed by CORS. Default `http://localhost:5173`. |

## Example setups

### Everything local with Ollama

```bash
DECISIONS_MODEL_BASE_URL=<classifier-url>
DECISIONS_MODEL_NAME=<classifier-model>
DECISIONS_MODEL_API_KEY=<classifier-api-key>
FAST_MODEL_BASE_URL=http://localhost:11434/v1
FAST_MODEL_NAME=<small-ollama-model>
STRONG_MODEL_BASE_URL=http://localhost:11434/v1
STRONG_MODEL_NAME=<tool-calling-ollama-model>
```

### Local fast model, OpenAI for hard tasks

```bash
FAST_MODEL_BASE_URL=http://localhost:11434/v1
FAST_MODEL_NAME=<small-ollama-model>
STRONG_MODEL_BASE_URL=
STRONG_MODEL_NAME=<openai-model>
STRONG_MODEL_API_KEY=sk-...
```

The router can switch models between turns of the same conversation. It uses the returned `choice`, without a confidence threshold. The CLI shows candidate probabilities and the API retains those raw values alongside confidence. Low confidence is a successful but uncertain classification; classifier errors fail the turn.

## Files in `WINGMAN_HOME`

| Path | Purpose |
| --- | --- |
| `.env` | Settings. Never commit it. |
| `skills/` | [Skills](Writing-Skills), one folder per skill. |
| `mcp.config.json` | [MCP servers](MCP-Servers). |
| `memory.lbug` | The [memory](Memory) graph database, created automatically. |

## Research service

The shared `openserp` profile in `mcp.config.json` sets the MCP process environment: `OPENSERP_BACKEND=oss` and `OPENSERP_BASE_URL=http://127.0.0.1:7000`. Update that profile for a different service address. The API container is managed separately; the harness starts only the installed MCP bridge. See [MCP Servers](MCP-Servers) and [Research and Analysis](Research-and-Analysis).
