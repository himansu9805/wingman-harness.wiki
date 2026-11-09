# Architecture

## Packages

Wingman is an npm workspaces monorepo. All agent logic lives in one package; the apps are thin front ends.

```mermaid
flowchart LR
    CLI["@wingman/cli<br/>terminal chat"] --> Core
    Server["@wingman/server<br/>NestJS + SSE"] --> Core
    Web["apps/web<br/>React web app"] -.-> Server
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
| `@wingman/server` | `apps/server` | NestJS API; owns background turns and replayable SSE |

Core is ESM. The CLI runs it from source in development and from `dist/` when built. The server is CommonJS and loads core's built `dist/` with `require()`.

## The agent loop

Each turn runs a [LangGraph](https://langchain-ai.github.io/langgraphjs/) agent created with LangChain's `createAgent` (`packages/core/src/agents/agent.ts`):

1. **Route.** The model-router middleware asks the classifier whether the latest message needs the fast or the strong model.
2. **Prompt.** The system prompt is rebuilt before every model call: base rules, the current date and time, the memory index and the skill index (`core/prompt.ts`).
3. **Think and act.** The model replies or calls tools. Tool results go back to the model, and the loop repeats until it answers.

In the specialized-agent branch, graphs receive only the local tools, skills, memory and MCP tools explicitly selected by their registered definitions. Shared catalogues are available for opt-in selection, rather than inherited grants. See [Specialized Agents](Specialized-Agents) for the pre-release availability and configuration contract.

## Turns

`packages/core/src/conversations/turn.ts` wraps the graph so the CLI and the server share one implementation:

| Function | What it does |
| --- | --- |
| `startTurn` | Runs a turn from a user message. Returns `done` with the reply, or `paused` with approval requests. |
| `resumeTurn` | Continues a paused turn with an answer for each approval id. |
| `runUntilDone` | Starts a turn and keeps answering approvals through a callback until it's done. Used by the CLI. |
| `getPendingApprovals` | Lists what a thread is paused on. |
| `declinePending` | Declines anything left pending by an abandoned turn. |
| `getThreadMessages` | Reads user-visible history and matches results to assistant tool calls. |
| `deleteThreadState` | Removes saved thread state through the public checkpointer API. |

Progress (route choice, raw confidence and candidate probabilities, tool calls and results, skills, memory use) is reported through an `onEvent` callback. Every handler is asynchronous and awaited. The CLI prints events; the server persists them to a Postgres journal before SSE subscribers receive them.

## Pausing and resuming

When a command needs approval, the shell tool calls LangGraph's `interrupt()`. The graph stops and the checkpointer saves its state. Nothing waits in memory, so the answer can arrive minutes later, from another request, or after a restart.

Resuming runs the paused tool again from the top. This time `interrupt()` returns the user's answer instead of pausing. Code before `interrupt()` must therefore be free of side effects.

See [Command Approval and Security](Command-Approval-and-Security) for the rules and [HTTP API](HTTP-API) for the request flow.

## State and storage

| Store | Contents | Scope |
| --- | --- | --- |
| Postgres `threads` | Titles, timestamps, event sequence counters and retryable deletion markers | Per catalogue thread |
| Postgres `thread_events` | Ordered progress, approval, result and error events with run IDs | Per catalogue thread; deleted with the thread |
| Postgres checkpoint tables (`checkpoints`, `checkpoint_blobs`, `checkpoint_writes`, `checkpoint_migrations`) | Conversation state, including pending approvals | Per thread |
| Postgres `task_runs` and Agenda's tables | Scheduled jobs and their run history | Global |
| `memory.lbug` (LadybugDB) | Long-term facts | Global, shared by every thread |

Current startup settings require `POSTGRES_CONNECTION_STRING`. The checkpointer implementation retains an in-memory fallback, but it is not a supported substitute for the API catalogue. Tests inject in-memory stores explicitly.

## Shutdown

`shutdown()` in core closes, in order: the scheduler, MCP connections, the checkpointer's connection pool, and the memory graph. The scheduler goes first so a finishing scheduled turn can still save its state.


## API catalogue and conversation state

The server creates an API catalogue entry before any message can be sent. The first user message supplies its title. The catalogue holds no duplicated conversation messages: history is read from graph checkpoints and normalized by core. CLI and scheduled threads are outside the API catalogue; experimental checkpoint-only histories are not imported.

Send, resume and delete share a per-thread mutation lock within one server process. DELETE marks metadata as deleting, removes checkpoint state, then removes the catalogue entry. If either cleanup step fails, retrying DELETE can finish it; marked threads are hidden from lists and reject normal use. This does not delete global graph memory or scheduled tasks.

The server owns and closes the catalogue connection pool. See [HTTP API](HTTP-API) for the public lifecycle, pagination and response formats.

## Background runner and event subscriptions

`TurnRunner` reserves thread mutations before validation and owns abort controllers independently of HTTP requests. Message and resume requests return `202 {runId}`. A run persists its progress and terminal event; GET subscriptions replay and poll the same journal, avoiding a replay/live handoff gap. Each subscriber has bounded page reads, socket backpressure and a disconnect signal that never cancels execution.

The thread counter is incremented and the event inserted in one SQL statement. Row locking serializes concurrent writers for that thread. SSE IDs combine the thread ID and decimal sequence; reconnects use `Last-Event-ID`.

The server starts the scheduler after repositories and agent initialization. Jobs share the runner, preserve approvals and publish scheduled results. API scheduling tools receive an explicit originating-thread binding; CLI turns do not set it. Run one scheduler owner per database.

Before HTTP shutdown, the runner rejects new work, signals event listeners to close, aborts active turns and drains mutations. Agenda drains its handlers before database connections close. Repositories remain available while terminal errors and task-run records are persisted.

Event history is durable; active execution and process-local locks are not. A process crash can leave an accepted turn without a terminal event. Checkpoints and journal writes are separate transactions. The server does not automatically rerun tools on restart, and events are retained until thread deletion.

## Specialized execution

[Specialized Agents](Specialized-Agents) describes PR #37: `CoreRuntime` owns shared infrastructure; the agent registry builds scoped graphs; a durable plan coordinator validates task dependencies and dispatches through one bounded worker queue. Plans and child task records live in Postgres, while child graphs use internal checkpoint IDs linked to the existing conversation. Plan snapshots and child activity are journaled on the originating thread. Potentially mutating workers take an exclusive runtime permit. Detailed limits, lifecycle, failure policy and accounting are maintained on that page.


## Core module refactor (PR #38)

[Core Modules](Core-Modules) describes the domain layout and modular agent registration introduced in merged [PR #38](https://github.com/himansu9805/wingman-harness/pull/38). [Research and Analysis](Research-and-Analysis) covers the orchestrator, OpenSERP and research budgets.
