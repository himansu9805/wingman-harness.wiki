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
| `npm run dev:server` | Build the server and run it, restarting on changes in `apps/server`. |
| `npm run build` | Build core, then the CLI and server. |
| `npm run typecheck` | Type-check every workspace. |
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

So the CLI and server type-check against core's **built** output. After a fresh clone or a change to core, run `npm run build -w @wingman/core`.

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
- the **Build and type-check** CI check to pass
- all review conversations resolved
- squash merging and linear history

Force pushes to `main` and deleting it are blocked, and nobody can bypass these rules. Merged branches are deleted automatically.

## Conventions

- **Commit messages** use [Conventional Commits](https://www.conventionalcommits.org): `feat:`, `fix:`, `chore:`, `ci:`, `docs:`. The squash commit takes the PR title, so give PRs a conventional title.
- **Link issues** with "Closes #N" in the PR description.
- **Match the surrounding code:** JSDoc on exported functions, comments that explain why rather than what.
- **Prompts and tool descriptions** are written for small models: short rules, explicit examples, one idea per line.

## Testing

There are no automated tests yet; see [#10](https://github.com/himansu9805/wingman-harness/issues/10). Until then, check changes by hand:

- `npm run typecheck` and `npm run build`
- the CLI for agent behaviour
- the Bruno collection or `curl` for the API (see [HTTP API](HTTP-API))
