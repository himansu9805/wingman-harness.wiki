# Architecture

## Packages

Wingman is an npm workspaces monorepo. All agent logic lives in one package; the apps are thin front ends.

```mermaid
flowchart LR
    CLI["@wingman/cli<br/>terminal chat"] --> Core
    Server["@wingman/server<br/>NestJS + SSE"] --> Core
    Web["apps/web<br/>React (planned)"] -.-> Server
    subgraph Core["@wingman/core"]
        Agent["Agent graph<br/>+ model router"]
        Turns["Turn helpers"]
        Tools["Tools"]
    end
    Agent --> Models["Chat models"]
    Core --> PG[("Postgres")]
    Core --> Graph[("LadybugDB")]
```

| Package | Path | Role |
| --- | --- | --- |
| `@wingman/core` | `packages/core` | Agent graph, model router, tools, skills, MCP, memory, scheduler, turn helpers |
| `@wingman/cli` | `apps/cli` | Readline chat loop; prints turn events |
| `@wingman/server` | `apps/server` | NestJS API; streams turn events as SSE |

Core is ESM. The CLI runs it from source in development and from `dist/` when built. The server is CommonJS and loads core's built `dist/` with `require()`.

## The agent loop

Each turn runs a [LangGraph](https://langchain-ai.github.io/langgraphjs/) agent created with LangChain's `createAgent` (`packages/core/src/core/agent.ts`):

1. **Route.** The model-router middleware asks the classifier whether the latest message needs the fast or the strong model.
2. **Prompt.** The system prompt is rebuilt before every model call: base rules, the current date and time, the memory index and the skill index (`core/prompt.ts`).
3. **Think and act.** The model replies or calls tools. Tool results go back to the model, and the loop repeats until it answers.

The tools available are the local ones (shell, memory, scheduler, `load_skill`) plus every tool from the configured MCP servers.

## Turns

`packages/core/src/core/turn.ts` wraps the graph so the CLI and the server share one implementation:

| Function | What it does |
| --- | --- |
| `startTurn` | Runs a turn from a user message. Returns `done` with the reply, or `paused` with approval requests. |
| `resumeTurn` | Continues a paused turn with an answer for each approval id. |
| `runUntilDone` | Starts a turn and keeps answering approvals through a callback until it's done. Used by the CLI. |
| `getPendingApprovals` | Lists what a thread is paused on. |
| `declinePending` | Declines anything left pending by an abandoned turn. |

Progress (route choice, raw confidence and candidate probabilities, tool calls, skills, memory use) is reported through an `onEvent` callback. The CLI prints the events; the server writes them to the SSE stream.

## Pausing and resuming

When a command needs approval, the shell tool calls LangGraph's `interrupt()`. The graph stops and the checkpointer saves its state. Nothing waits in memory, so the answer can arrive minutes later, from another request, or after a restart.

Resuming runs the paused tool again from the top. This time `interrupt()` returns the user's answer instead of pausing. Code before `interrupt()` must therefore be free of side effects.

See [Command Approval and Security](Command-Approval-and-Security) for the rules and [HTTP API](HTTP-API) for the request flow.

## State and storage

| Store | Contents | Scope |
| --- | --- | --- |
| Postgres checkpoint tables (`checkpoints`, `checkpoint_blobs`, `checkpoint_writes`, `checkpoint_migrations`) | Conversation state, including pending approvals | Per thread |
| Postgres `task_runs` and Agenda's tables | Scheduled jobs and their run history | Global |
| `memory.lbug` (LadybugDB) | Long-term facts | Global, shared by every thread |

Without `POSTGRES_CONNECTION_STRING`, conversation state is kept in memory with LangGraph's `MemorySaver` and is lost on restart.

## Shutdown

`shutdown()` in core closes, in order: the scheduler, MCP connections, the checkpointer's connection pool, and the memory graph. The scheduler goes first so a finishing scheduled turn can still save its state.
