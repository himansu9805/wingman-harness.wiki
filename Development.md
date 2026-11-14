# Development

## Repository layout

```text
packages/core/       @wingman/core: agent, tools, memory, scheduler (ESM)
apps/cli/            @wingman/cli: terminal chat (ESM)
apps/server/         @wingman/server: NestJS API (CommonJS)
  bruno/             Bruno API collection
skills/              skill definitions
.github/workflows/   CI
```

## Scripts

Run from the repository root.

| Command | Description |
| --- | --- |
| `npm run dev:cli` | Run the CLI from source with `tsx`. |
| `npm run dev:server` | Build core first, then watch core and server source files and restart on changes. |
| `npm run build` | Build core, then the CLI and server. |
| `npm run typecheck` | Type-check every workspace. |
| `npm run test:research` | Verify the installed OpenSERP MCP bridge against a local API fixture. |
| `npm test` | Build required packages and run the default service-free suites. |
| `npm run test:postgres` | Run isolated-schema persistence tests against `TEST_POSTGRES_CONNECTION_STRING`. |
| `npm start -w @wingman/cli` | Run the built CLI. |
| `npm start -w @wingman/server` | Run the built server. |

## Dependencies

- Run `npm install` only at the root. It manages every workspace and the single `package-lock.json`.
- Add a dependency to one package with `npm install <pkg> -w @wingman/<name>` (add `-D` for dev dependencies).
- Don't run `npm install` inside a package folder; it creates a stray lockfile.

## How the build fits together

**Core** is built with `tsup` (JavaScript) and `tsc --emitDeclarationOnly` (types). Its `package.json` exports:

| Condition | Points to | Used by |
| --- | --- | --- |
| `development` | `src/index.ts` | The CLI in dev (`tsx --conditions=development`), so no build is needed |
| `types` | `dist/index.d.ts` | Type-checking the CLI and server |
| `default` | `dist/index.js` | The built CLI and the server |

So the CLI and server type-check against core's **built** output. After a fresh clone or a change to core's exported types, run `npm run build -w @wingman/core`. The development watcher updates JavaScript but does not regenerate declarations.

`@wingman/core/turns` exposes turn operations without initializing models or database-backed tools. The server injects an `AGENT_RUNTIME` provider for agent creation and shutdown, allowing HTTP tests to replace external services while retaining the real handlers.

**The server** is compiled with SWC, not the Nest CLI:

- TypeScript 7 no longer ships the JavaScript API (`createProgram` and friends) that the Nest CLI uses to read `tsconfig.json`.
- Nest's dependency injection needs decorator metadata. esbuild-based tools (`tsx`, `tsup`) don't emit it; SWC does (`decoratorMetadata` in `apps/server/.swcrc`).
- `tsc --noEmit` still type-checks the server.

The server is CommonJS and loads ESM core with `require()`, which Node supports from 22.12.

**Settings** load `.env` from `WINGMAN_HOME`, the repository root by default, found relative to core's own files. This works from both `src/` and `dist/`.

## Making a change

`main` is protected. Every change goes through a pull request:

```bash
git switch -c fix/my-change
```

Commit your work, then:

```bash
git push -u origin fix/my-change
```

```bash
gh pr create
```

```bash
gh pr merge --squash --auto
```

The `main` ruleset requires:

- a pull request (no approvals needed while there's a single maintainer)
- the **Build and type-check** CI check to pass, including automated tests
- all review conversations resolved
- squash merging and linear history

Force pushes to `main` and deleting it are blocked, and nobody can bypass these rules. Merged branches are deleted automatically.

## Conventions

- **Commit messages** use [Conventional Commits](https://www.conventionalcommits.org): `feat:`, `fix:`, `chore:`, `ci:`, `docs:`. The squash commit takes the PR title, so give PRs a conventional title.
- **Link issues** with "Closes #N" in the PR description.
- **Match the surrounding code:** JSDoc on exported functions, comments that explain why rather than what.
- **Prompts and tool descriptions** are written for small models: short rules, explicit examples, one idea per line.

## Testing

Run `npm test` from the repository root. The suites cover shell rules, turn events, approvals, history conversion, catalogue behaviour, CLI formatting and the HTTP API. Tests use a scripted model and in-memory checkpointer; no `.env`, model endpoint, database or MCP service is needed. HTTP tests use temporary localhost ports and SWC-compiled NestJS code.

The required CI job runs the build, type-check, default tests and a Postgres integration suite against a disposable Postgres 18 service. For suite descriptions and focused commands, see [Automated tests](Testing).

Use the CLI or the Bruno collection for additional live-model checks (see [HTTP API](HTTP-API)).


The Postgres suite is separate from `npm test`. Set `TEST_POSTGRES_CONNECTION_STRING`, then run `npm run test:postgres`. It creates and removes a unique schema, verifies catalogue and approval persistence across reconnection, resumes the saved turn and checks deletion. It does not read `.env` automatically or require live models/MCP services.

The [thread API guide](HTTP-API) records the breaking explicit-creation contract. Keep the Bruno collection, tests and API documentation together when that contract changes.

## API execution model

`POST /messages` and `/resume` accept work with `202 {runId}`; the `/threads/:id/events/ws` WebSocket owns the long-lived subscription. Use the Bruno collection for HTTP calls and a WebSocket client for events; see [HTTP API](HTTP-API). `THREAD_EVENTS` injects the journal, and `TurnRunner` owns process-local mutation reservations. Runtime injection also supplies scheduler start/stop and task-run recording, so tests replace external services while exercising real HTTP handlers.

For backend development, run one server and one scheduler owner per database. Keep `SCHEDULER_ENABLED=false` in any CLI process sharing that server's database. Detailed API and reconnect contracts live in [HTTP API](HTTP-API).

## Formatting

From the repository root, `npm run format` applies pinned Oxfmt formatting and `npm run format:check` checks it without writing. The root config uses two spaces, semicolons, double quotes and a 100-column width. Generated Astryx files and build output are excluded. CI enforces the same command.


## Core module refactor (PR #38)

[Core Modules](Core-Modules) describes the domain layout and modular agent registration introduced in merged [PR #38](https://github.com/himansu9805/wingman-harness/pull/38). [Research and Analysis](Research-and-Analysis) covers the orchestrator, OpenSERP and research budgets.
