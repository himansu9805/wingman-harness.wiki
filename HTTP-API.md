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
| `GET /threads/:id/events` | `200` | Persistent SSE subscription |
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
    C->>S: GET /threads/:id/events
    C->>S: POST /threads/:id/messages
    S->>R: Reserve thread and accept turn
    S-->>C: 202 {runId}
    R->>G: startTurn
    G->>P: Await persistence of progress events
    P-->>C: SSE route, tool_call
    G->>G: Save approval interrupt in checkpointer
    R->>P: Persist approval event
    P-->>C: SSE approval
    C->>S: POST /threads/:id/resume with all answers
    S-->>C: 202 {newRunId}
    R->>G: resumeTurn
    G->>G: Execute approved tool
    G->>P: Persist tool_result and done
    P-->>C: SSE tool_result, done
```

The diagram's Postgres-to-client arrows represent the server reading the journal and sending SSE. Disconnecting either the POST caller or an SSE listener leaves the turn running. Multiple clients can watch the same thread independently. A thread permits one active send, resume or delete; other threads can run concurrently.

An approval pauses execution and releases the runner's reservation. Resume requires exactly one boolean answer for every current approval ID. `false` declines. Resume validation finishes before acceptance, so invalid answers remain normal HTTP errors. A new message declines abandoned approvals before starting a new turn; use resume to continue them. Allow-listed commands complete without an approval.

## Event format and reconnects

```text
id: <thread-id>:42
event: done
data: {"type":"done","text":"Task finished","runId":"<run-id>"}

```

Every data object contains `type` and `runId`. Use `runId` to associate events with the accepted message or resume. Approval IDs identify graph interrupts; `toolCallId` identifies a tool invocation. They are different identifiers.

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

Reconnect with `Last-Event-ID: <thread-id>:<sequence>` to receive events strictly after that ID. Without the header, replay starts at the beginning. Sequence values are decimal strings, so preserve their exact text rather than converting them to JavaScript numbers. Cursors for another thread, malformed cursors and cursors ahead of the journal return `400` before stream headers are sent.

A browser client should save its last processed event ID, deduplicate replayed IDs, and reconnect after network errors. Native `EventSource` cannot set the required bearer header; use fetch streaming or an SSE client that supports headers. The server permits `Last-Event-ID` in CORS requests from `WEB_ORIGIN`.

The server reads pages of at most 100 rows and waits for socket backpressure. It sends comment heartbeats every 15 seconds when caught up; heartbeats have no event ID. A stalled socket is closed after 10 seconds waiting for drain. Closing the connection or deleting its thread ends the subscription.

## Curl walkthrough

```bash
curl http://127.0.0.1:3000/threads \
  -H "Authorization: Bearer $WINGMAN_API_TOKEN" \
  -H "Content-Type: application/json" -d '{}'
export THREAD_ID='<returned-id>'

# Leave this running in one terminal.
curl -N "http://127.0.0.1:3000/threads/$THREAD_ID/events" \
  -H "Authorization: Bearer $WINGMAN_API_TOKEN"

# Use another terminal for messages and approval answers.
curl "http://127.0.0.1:3000/threads/$THREAD_ID/messages" \
  -H "Authorization: Bearer $WINGMAN_API_TOKEN" \
  -H "Content-Type: application/json" -d '{"message":"run uptime"}'
curl "http://127.0.0.1:3000/threads/$THREAD_ID/resume" \
  -H "Authorization: Bearer $WINGMAN_API_TOKEN" \
  -H "Content-Type: application/json" -d '{"answers":{"<approval-id>":true}}'

# Reconnect after saving the last received ID.
curl -N "http://127.0.0.1:3000/threads/$THREAD_ID/events" \
  -H "Authorization: Bearer $WINGMAN_API_TOKEN" \
  -H "Last-Event-ID: $THREAD_ID:42"
```

## Catalogue and history

Catalogue entries contain `id`, `title`, `createdAt` and `updatedAt`. The first message sets the title to its first 80 trimmed Unicode code points. Later messages preserve it. Scheduled standalone runs also receive catalogue entries.

Catalogue pages sort by descending activity timestamp, then ID. History returns the newest page in chronological order; prepend older pages. History cursors pin a checkpoint snapshot. Limits are 1–100, defaulting to 20 threads or 50 messages. `nextCursor: null` means the end. Return cursors unchanged to their corresponding endpoint.

History exposes user and assistant messages and attaches tool results to assistant calls using `toolCallId`. Internal messages are hidden. Tool results use the same bounded preview as events. Read `/pending` after a reload to restore approval cards.

## Errors, deletion and durability

`400` means invalid input or cursor; `401` means invalid authentication; `404` means missing thread; `409` means the thread is busy, deletion is incomplete, or no approval is pending. Shutdown rejects new runner work with `503`. An accepted turn reports execution failure through a persisted `error` event, with details in server logs. Transport failures close SSE so clients can reconnect.

DELETE removes checkpoints, catalogue metadata and events without executing pending tools. A durable deletion marker blocks other operations while partially failed deletion is retried. Global memory and scheduled jobs remain. A job bound to a deleted thread fails instead of recreating it; cancel unwanted recurring jobs separately.

Run a single API server and one scheduler owner per database. Thread reservations are process-local. Event persistence survives restart, but execution is not a durable job queue: an accepted turn can stop on a crash without a terminal event. The server does not automatically replay commands. Check history and pending approvals before retrying. Checkpoint writes and event writes are separate transactions; an event-storage failure cannot undo an executed tool. The journal currently retains events until thread deletion.

## Bruno

Open `apps/server/bruno`, select `local`, and set its secret `token`.

1. Run **0 Create thread**; it saves `threadId`.
2. Open **8 Events** as a long-lived subscription. Run **2 Send message** separately; its response is `202` and saves `runId`.
3. When an approval event arrives, run **1 Pending** to save the first `approvalId`, then choose **3 Approve** or **4 Deny**. Supply all IDs manually if several approvals are pending. Resume returns `202`; watch Events for the result.
4. Stop Events manually. Copy a received ID into `lastEventId`, then use **9 Replay events** to verify reconnects. This connection also stays open.
5. Use **5 History**, **6 List threads**, and **7 Delete thread**. Repeated deletion returns `204`. Error examples cover invalid requests and missing credentials.

Use the collection interactively. Long-lived subscriptions and alternative approval branches are not suited to a blind sequential collection run.

## Run timing and token usage

See [Run Metadata](Run-Metadata) for the backend contract implemented in #26, including `GET /threads/:threadId/runs`, durable SSE metadata snapshots, approval waiting, and provider token counts. Available on `main` since PR #27.

## Scheduled task management

See [Scheduled Tasks](Scheduled-Tasks#http-task-management) for the task listing, cancellation and persisted execution-history contract available on `main` since PR #31. The web view is being implemented on `feat/8-react-web-app` under #28; see the Scheduled Tasks page for its workflow.

## Delegated execution (PR #37)

Specialized agents use the shared runtime and durable task-plan machinery described in [Specialized Agents](Specialized-Agents).

The specialized-agent branch adds `delegation`, `agent_activity` and complete `delegation_plan` snapshots to the existing SSE endpoint. Message/resume acceptance remains `202 {runId}`; human approval still uses GET pending and POST resume. Pending approvals include `execution: {agentId, taskId, toolCallId}`. IDs are opaque and the exact current batch must be answered. A plan pause does not complete the user turn.

Replace snapshots by `planId`; match child tool calls by `(taskId, toolCallId)`. Results and final responses stay in this conversation. Run totals already include workers; child snapshots are a breakdown, not additional usage. Full contracts, fields, limits and examples are in [Specialized Agents](Specialized-Agents).

## Title notifications

The persistent thread event stream can emit `thread_title` with a bounded plain-text `title`. This metadata event may arrive after `done` or during an approval pause; it is not a new turn or a command result. It is replayed with the existing event cursor. GET `/threads` returns the persisted title. See [Chat Titles](Chat-Titles) for lifecycle, limits and availability.
