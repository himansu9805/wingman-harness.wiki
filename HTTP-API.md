# HTTP API

Start the NestJS server with `npm run dev:server`. It listens on `http://127.0.0.1:3000` and requires `Authorization: Bearer <WINGMAN_API_TOKEN>` on every endpoint.

## Endpoints

| Request | Success | Response |
| --- | --- | --- |
| `POST /threads` | `201` | `{ id }` |
| `GET /threads?limit=20&cursor=...` | `200` | `{ threads, nextCursor }` |
| `GET /threads/:id/messages?limit=50&cursor=...` | `200` | `{ messages, nextCursor }` |
| `POST /threads/:id/messages` | `202` | `{ runId }`; body `{ message }` |
| `POST /threads/:id/resume` | `202` | `{ runId }`; body `{ answers: { "<approval-id>": true } }` |
| `GET /threads/:id/events/ws` | `101` | Authenticated, read-only WebSocket subscription |
| `GET /sandboxes` | `200` | Sandbox list and monitoring availability |
| `POST /sandboxes/:threadId/stop` | `201` | Stop a sandbox container |
| `DELETE /sandboxes/:threadId` | `200` | Remove a sandbox container |
| `GET /sandboxes/:threadId/output/ws` | `101` | Read-only terminal WebSocket; resize messages only |
| `GET /threads/:id/pending` | `200` | `[{ id, command }]` |
| `DELETE /threads/:id` | `204` | Idempotent deletion |

Create a thread before using it. IDs contain 1–64 letters, digits, `_` or `-`. Unknown or deleted IDs return `404`, except DELETE. This pre-release API replaces the previous POST-based event streams.

## Background execution and approvals

```mermaid
sequenceDiagram
    participant C as Client
    participant S as NestJS
    participant R as Turn runner
    participant G as Harness
    participant P as Postgres journal
    C->>S: WebSocket /threads/:id/events/ws
    C->>S: POST /threads/:id/messages
    S->>R: Reserve thread and accept turn
    S-->>C: 202 {runId}
    R->>G: startTurn
    G->>P: Await persistence of progress events
    P-->>C: WebSocket route, tool_call
    G->>G: Save approval interrupt in checkpointer
    R->>P: Persist approval event
    P-->>C: WebSocket approval
    C->>S: POST /threads/:id/resume with all answers
    S-->>C: 202 {newRunId}
    R->>G: resumeTurn
    G->>G: Execute approved tool
    G->>P: Persist tool_result and done
    P-->>C: WebSocket tool_result, done
```

The diagram's Postgres-to-client arrows represent the server reading the journal and sending WebSocket events. Disconnecting either the POST caller or a WebSocket listener leaves the turn running. Multiple clients can watch the same thread independently. A thread permits one active send, resume or delete; other threads can run concurrently.

An approval pauses execution and releases the runner's reservation. Resume requires exactly one boolean answer for every current approval ID. `false` declines. Resume validation finishes before acceptance, so invalid answers remain normal HTTP errors. A new message declines abandoned approvals before starting a new turn; use resume to continue them. Allow-listed commands complete without an approval.

## Event format and reconnects

A durable event is sent as a JSON WebSocket frame:

```json
{"type":"event","id":"<thread-id>:42","event":{"type":"done","text":"Task finished","runId":"<run-id>","createdAt":"<timestamp>"}}
```

Every event payload includes `type`, `runId` and its persisted `createdAt`. Use `runId` to associate events with the accepted message or resume. Approval IDs identify graph interrupts; `toolCallId` identifies a tool invocation.

| Event | Additional fields | Meaning |
| --- | --- | --- |
| `route` | `choice`, `confidence`, `probabilities?` | Raw routing diagnostics; zero confidence is valid |
| `tool_call` | `name`, `args`, `toolCallId?` | Requested tool invocation |
| `tool_result` | `name`, `toolCallId`, `output`, `truncated` | Result preview, limited to 10,000 UTF-16 code units |
| `skill` | `name`, `toolCallId?` | Skill loading |
| `memory` | `name`, `args`, `toolCallId?` | Memory operation |
| `scheduled` | `jobId`, `prompt` | Start of a scheduled turn |
| `approval` | `approvals: [{ id, command }]` | Run paused for a decision |
| `done` | `text` | Run finished |
| `error` | `message` | Run failed or was stopped during shutdown |

The subscription stays open after terminal events. Track terminal state per run, rather than treating connection closure as completion. A scheduled turn uses the same progress and approval events as a user turn.

### Reconnect and authentication

Connect to `ws://127.0.0.1:3000/threads/<thread-id>/events/ws` with `Authorization: Bearer <WINGMAN_API_TOKEN>`. Reconnect with `?after=<thread-id>:<sequence>` to receive events strictly after that ID. URL-encode the cursor when constructing the URL. Without `after`, replay starts at the beginning. Keep sequence values as decimal strings; do not convert them to JavaScript numbers.

The server captures a replay boundary at subscription time and emits `{"type":"replay_complete","cursor":"<thread-id>:<sequence>"}` before live events. The client should save the last processed event ID, ignore duplicates and reconnect after transient failures. The stream remains open across turns. The server polls the journal in pages of up to 100 events, sends WebSocket ping frames, and closes slow or disconnected clients. Missing or deleting threads close with `4404`; invalid cursors close with `4400`; invalid tokens close with `4401`. A `stream_error` JSON frame can precede the close. If an `Origin` header is present it must match `WEB_ORIGIN`.

The browser cannot set an authorization header on its WebSocket directly. The Wingman web app connects through its same-origin `/api` proxy, which validates the origin and adds the server-side token. Never put the token in a browser URL.

### Example with Node.js

From the repository root, after `npm install`, export `THREAD_ID` and `WINGMAN_API_TOKEN`, then use the installed `ws` package:

```bash
node --input-type=module -e '
  import WebSocket from "ws";
  const url = new URL(`ws://127.0.0.1:3000/threads/${encodeURIComponent(process.env.THREAD_ID)}/events/ws`);
  if (process.env.AFTER) url.searchParams.set("after", process.env.AFTER);
  const socket = new WebSocket(url, { headers: { Authorization: `Bearer ${process.env.WINGMAN_API_TOKEN}` } });
  socket.on("message", (data) => console.log(data.toString()));
  socket.on("error", (error) => console.error(error.message));
  socket.on("close", (code, reason) => console.log("closed", code, reason.toString()));
'
```

In another terminal, send a message using `POST /threads/<thread-id>/messages` with JSON `{"message":"run uptime"}` and the bearer token. It returns `202 {"runId":"..."}`; progress, approvals and completion arrive over the WebSocket. Use `POST /threads/<thread-id>/resume` with every pending approval ID to continue.

### Sandbox terminal stream

Connect to `ws://127.0.0.1:3000/sandboxes/<thread-id>/output/ws` using the bearer header. The first frame is `{"type":"ready","cursor":{"generation":"<uuid>","sequence":0},"gap":false}`; retained and live output frames have `type: "output"`, `generation`, `sequence`, `text`, and a `kind` such as `command.started`, `output` or `command.completed`. Reconnect using `?after=<generation>:<sequence>`. A `gap: true` ready frame means retained output is incomplete. Terminal output is bounded and process-local, unlike the durable conversation journal.

Clients may send only `{"type":"resize","cols":100,"rows":40}` (20–500 columns, 5–200 rows). The server responds with `resize.accepted`; other input closes the stream. This is a read-only viewer, not an interactive shell. See [Docker Sandbox](Docker-Sandbox).

## Catalogue and history

Catalogue entries contain `id`, `title`, `createdAt` and `updatedAt`. The first message sets a fallback title from its first 80 trimmed Unicode code points. An asynchronous title generator can replace it; later messages do not reset it. Scheduled standalone runs also receive catalogue entries.

Catalogue pages sort by descending activity timestamp, then ID. History returns the newest page in chronological order; prepend older pages. History cursors pin a checkpoint snapshot. Limits are 1–100, defaulting to 20 threads or 50 messages. `nextCursor: null` means the end. Return cursors unchanged to their corresponding endpoint.

History exposes user and assistant messages and attaches tool results to assistant calls using `toolCallId`. Internal messages are hidden. Tool results use the same bounded preview as events. Read `/pending` after a reload to restore approval cards.

## Errors, deletion and durability

`400` means invalid input or cursor; `401` means invalid authentication; `404` means missing thread; `409` means the thread is busy, deletion is incomplete, or no approval is pending. Shutdown rejects new runner work with `503`. An accepted turn reports execution failure through a persisted `error` event, with details in server logs. Transport failures close the WebSocket so clients can reconnect.

DELETE removes checkpoints, catalogue metadata and events without executing pending tools. A durable deletion marker blocks other operations while partially failed deletion is retried. Global memory and scheduled jobs remain. A job bound to a deleted thread fails instead of recreating it; cancel unwanted recurring jobs separately.

Run a single API server and one scheduler owner per database. Thread reservations are process-local. Event persistence survives restart, but execution is not a durable job queue: an accepted turn can stop on a crash without a terminal event. The server does not automatically replay commands. Check history and pending approvals before retrying. Checkpoint writes and event writes are separate transactions; an event-storage failure cannot undo an executed tool. The journal currently retains events until thread deletion.

## Bruno

Open `apps/server/bruno`, select `local` and set its secret `token`. Use the collection for thread creation, message submission, pending approvals, resume, history and task APIs. Message and resume requests return `202`; use the WebSocket client above or the web app to observe events. The former SSE event and replay requests have been removed.

## Run timing and token usage

See [Run Metadata](Run-Metadata) for the backend contract implemented in #26, including `GET /threads/:threadId/runs`, durable WebSocket metadata snapshots, approval waiting, and provider token counts. Available on `main` since PR #27.

## Scheduled task management

See [Scheduled Tasks](Scheduled-Tasks#http-task-management) for the task listing, cancellation and persisted execution-history contract available on `main` since PR #31. See the Scheduled Tasks page for the web workflow.

## Delegated execution (PR #37)

Specialized agents use the shared runtime and durable task-plan machinery described in [Specialized Agents](Specialized-Agents).

Specialized agents emit `delegation`, `agent_activity` and complete `delegation_plan` snapshots to the existing WebSocket stream. Message/resume acceptance remains `202 {runId}`; human approval still uses GET pending and POST resume. Pending approvals include `execution: {agentId, taskId, toolCallId}`. IDs are opaque and the exact current batch must be answered. A plan pause does not complete the user turn.

Replace snapshots by `planId`; match child tool calls by `(taskId, toolCallId)`. Results and final responses stay in this conversation. Run totals already include workers; child snapshots are a breakdown, not additional usage. Full contracts, fields, limits and examples are in [Specialized Agents](Specialized-Agents).

## Title notifications

The persistent thread event stream can emit `thread_title` with a bounded plain-text `title`. This metadata event may arrive after `done` or during an approval pause; it is not a new turn or a command result. It is replayed with the existing event cursor. GET `/threads` returns the persisted title. See [Chat Titles](Chat-Titles) for lifecycle, limits and availability.
