# Troubleshooting

## Startup

### `Missing required environment variables: …`

A required setting is missing from `.env`. See [Configuration](Configuration). Settings are read from `.env` in `WINGMAN_HOME` (the repository root by default), not the folder you run the command from.

### `WINGMAN_API_TOKEN must be set`

The server needs a token. Add one to `.env`:

```bash
node -e 'console.log(require("crypto").randomBytes(32).toString("hex"))'
```

### `POSTGRES_CONNECTION_STRING` is missing

Current startup settings require a Postgres connection string even when scheduling is disabled. The API catalogue and graph checkpoints use it. Set it to the reachable database, for example the Docker-published port.

### `memory.lbug.wal does not match the current database`

The process was killed without shutting down cleanly. Delete `memory.lbug.wal` and restart. Only the last uncommitted write is lost.

### LadybugDB fails to load

The native module may not match your Node version or platform. Rebuild it:

```bash
npm rebuild @ladybugdb/core
```

### `[checkpointer] POSTGRES_CONNECTION_STRING is not set; threads are kept in memory only.`

The checkpointer retains an in-memory fallback, but current application settings require Postgres and the API catalogue is database-backed. Configure `POSTGRES_CONNECTION_STRING`; do not treat the fallback as a supported server mode.

## Development

### `npm run dev:server` exits: `Cannot find module 'chokidar'`

`swc --watch` needs `chokidar`, which `@swc/cli` treats as optional:

```bash
npm install -D chokidar@^5.0.0 -w @wingman/server
```

### The server doesn't pick up changes to core

Run `npm run dev:server` from the repository root. It builds core first, then watches core and server source changes. Core's watcher rebuilds JavaScript; if exported types change, rebuild its declarations before type-checking:

```bash
npm run build -w @wingman/core
```

### Type errors about `@wingman/core` after a fresh clone

The CLI and server type-check against core's built types. Build core first:

```bash
npm run build -w @wingman/core
```

### `error TS5102: Option 'baseUrl' has been removed`

TypeScript 7 removed `baseUrl`. Use `paths` with paths relative to the `tsconfig.json`, or relative imports. Wingman uses relative imports inside core.

### `nest start` or `nest build` fails

Expected: the Nest CLI relies on TypeScript's JavaScript API, which TypeScript 7 no longer ships. Use the npm scripts, which compile with SWC. See [Development](Development#how-the-build-fits-together).

### GitHub rejects a push to `main`

`main` is protected. Push a branch and open a pull request. See [Development](Development#making-a-change).

## API

### `404 Thread not found; create it with POST /threads`

Create a thread with `POST /threads` and use the returned ID. Sending to arbitrary IDs no longer creates them. In Bruno, run **0 Create thread** first. Old checkpoint-only conversations, CLI sessions and scheduled jobs do not appear in the API catalogue.

### `409 Thread deletion is incomplete; retry DELETE`

The server marked the thread as deleting but cleanup failed. It stays hidden from the catalogue and rejects normal requests. Retry `DELETE /threads/:id`; repeating deletion is safe and does not run pending commands.

### Invalid pagination cursor

Use a cursor returned by the matching endpoint, unchanged. History cursors belong to one thread and checkpoint snapshot. Refresh without a cursor if a snapshot is unavailable.

### `401` on every request

The `Authorization: Bearer <token>` header is missing or doesn't match `WINGMAN_API_TOKEN`. Check for stray quotes or whitespace in `.env`.

### `409 A turn is already running on this thread`

Turns run one at a time per thread. Wait for the active run's `done`, `approval` or `error` event, or use another thread ID. The event subscription itself stays open.

### `409 Nothing is waiting for approval`

The thread has no pending approval. It may already have been answered, or declined by a newer message. Check `GET /threads/:id/pending`.

### The stream appears all at once

Connect to `/threads/:id/events/ws` with a WebSocket client, not the POST message endpoint. POST returns `202` JSON. See [HTTP API](HTTP-API) for authentication and a Node client example. Check proxy origin and token settings if the upgrade fails.

## Agent behaviour

### The agent won't re-run a command I declined

Known issue with small models, tracked in [#5](https://github.com/himansu9805/wingman-harness/issues/5). Start a new thread, or ask more explicitly.

### `route` events show `confidence: 0`

Zero is a valid classifier confidence value. Older CLI builds displayed confidence with two decimal places, so `0.0003665` appeared as `0.00`. The CLI now displays candidate probabilities instead; the API preserves raw confidence and probabilities. A probability describes preference between routes, not answer correctness.

The installed routing middleware does not silently fall back. HTTP errors, connection failures, timeouts and invalid classifier responses fail the turn. Check the endpoint and error details separately; do not diagnose a classifier failure from confidence alone. See [Configuration](Configuration#models).

### The agent says it can't run commands or browse

Small models sometimes deny having tools. Make sure the request was routed to the strong model (the 🧭 line or `route` event), or use a stronger model.
