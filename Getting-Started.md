# Getting Started

This guide takes you from a fresh clone to a working CLI and API. For a shorter version, see the [README](https://github.com/himansu9805/wingman-harness#quick-start).

## 1. Prerequisites

| Requirement | Notes |
| --- | --- |
| Node.js 22.12 or newer | Developed on Node 25. The server loads the ES-module core with `require()`, which needs a recent Node. |
| An OpenAI-compatible chat endpoint | [Ollama](https://ollama.com) for a fully local setup, or OpenAI. |
| A TypeSafe-compatible classifier endpoint | Used to route each turn. See [Configuration → Models](Configuration#models). |
| PostgreSQL | Required by current startup settings; stores API thread metadata, conversation checkpoints and optional scheduled tasks. |
| Docker CLI and running daemon | Required for sandboxed shell execution. Start Docker Desktop or Docker Engine and verify `docker info` succeeds before starting Wingman. |

## 2. Install

```bash
git clone https://github.com/himansu9805/wingman-harness.git
cd wingman-harness
npm install
```

Always run `npm install` from the repository root. It installs every workspace.

## 3. Choose your models

Wingman uses three models:

- **Fast model:** answers simple requests such as chat, maths and definitions.
- **Strong model:** handles tool use and multi-step work. It must support tool calling.
- **Classifier:** decides which of the two handles each turn.

With Ollama, pull a tool-calling model for the strong role and a smaller one for the fast role:

```bash
ollama pull <strong-model>
ollama pull <fast-model>
```

Small local models work, but they follow instructions more literally. If the agent seems reluctant to use tools, try a larger strong model.

## 4. Start Postgres

Postgres keeps conversations and pending approvals across restarts, and stores scheduled jobs. The quickest way is Docker:

```bash
docker run -d --name wingman-postgres -p 5432:5432 \
  -e POSTGRES_USER=wingman -e POSTGRES_PASSWORD=wingman -e POSTGRES_DB=wingman \
  postgres:18
```

Wingman creates its tables on first start.

## 5. Configure

Create `.env` in the repository root. See [Configuration](Configuration) for every option.

```bash
DECISIONS_MODEL_BASE_URL=<classifier-url>
DECISIONS_MODEL_NAME=<classifier-model>
DECISIONS_MODEL_API_KEY=<classifier-api-key>

FAST_MODEL_BASE_URL=http://localhost:11434/v1
FAST_MODEL_NAME=<fast-model>

STRONG_MODEL_BASE_URL=http://localhost:11434/v1
STRONG_MODEL_NAME=<strong-model>

POSTGRES_CONNECTION_STRING=postgres://wingman:wingman@localhost:5432/wingman

WINGMAN_API_TOKEN=<long-random-string>
```

Generate a token with:

```bash
node -e 'console.log(require("crypto").randomBytes(32).toString("hex"))'
```

## 6. Try the CLI

```bash
npm run dev:cli
```

Try these:

1. `what's 23 * 47?`: a simple question, normally routed to the fast model; the classifier determines the actual route.
2. `run df -h and tell me how full my disk is`: the agent asks to run `df -h`; answer `y`.
3. `write me a haiku about the monsoon`: the agent loads the `haiku-writer` skill.
4. `remember that I work on Wingman Harness`, then `what do you know about me?`

## 7. Try the API

```bash
npm run dev:server
```

In another terminal, create a thread and copy the returned ID. The curl examples assume `WINGMAN_API_TOKEN` is exported in that terminal:

```bash
curl http://127.0.0.1:3000/threads \
  -H "Authorization: Bearer $WINGMAN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'

export THREAD_ID='<returned-id>'

curl -N "http://127.0.0.1:3000/threads/$THREAD_ID/messages" \
  -H "Authorization: Bearer $WINGMAN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"message":"what is the capital of France?"}'
```

You should see a `route` event followed by `done`. Unknown thread IDs return 404; create the thread first. Continue with the [HTTP API](HTTP-API), or open `apps/server/bruno` and run **0 Create thread** before the other requests.

## Next steps

- Add your own [skills](Writing-Skills) and [MCP servers](MCP-Servers).
- Read [Command Approval and Security](Command-Approval-and-Security) before exposing anything beyond your machine.
- If something fails, check [Troubleshooting](Troubleshooting).
