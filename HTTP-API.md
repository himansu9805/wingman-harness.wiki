# HTTP API

The server is a NestJS app in `apps/server`. Start it with `npm run dev:server`; it listens on `http://127.0.0.1:3000`.

## Authentication

Every request needs:

```http
Authorization: Bearer <WINGMAN_API_TOKEN>
```

A missing or wrong token returns `401 Unauthorized`.

## Threads

A thread is one conversation. Clients choose thread ids: 1–64 characters of letters, digits, `_` or `-`. Sending a message to a new id starts a new conversation. Only one turn can run on a thread at a time.

## Endpoints

### `POST /threads/:threadId/messages`

Starts a turn.

```json
{ "message": "run uptime" }
```

Returns an SSE stream (see [Events](#events)). If an earlier turn on this thread was left waiting for approval, that command is declined first.

### `POST /threads/:threadId/resume`

Answers the pending approvals and continues the turn.

```json
{ "answers": { "3f332c5b18d1cacb8391e4722dd64e54": true } }
```

Every pending approval needs exactly one answer: `true` runs the command, `false` declines it. Returns an SSE stream of the rest of the turn.

### `GET /threads/:threadId/pending`

Returns what the thread is waiting on, read from saved state:

```json
[{ "id": "3f332c5b18d1cacb8391e4722dd64e54", "command": "uptime" }]
```

Use it to show an approval prompt again after a page refresh or a server restart.

## Events

Streams use Server-Sent Events: blocks of `event: <name>` and `data: <json>`.

| Event | Data | Notes |
| --- | --- | --- |
| `route` | `{ type, choice, confidence, probabilities? }` | `choice` is `fast` or `powerful`; optional probabilities retain the classifier's original numbers. |
| `tool_call` | `{ type, name, args }` | A tool call. |
| `skill` | `{ type, name }` | A skill being loaded. |
| `memory` | `{ type, name, args }` | A memory tool call. |
| `approval` | `{ approvals: [{ id, command }] }` | Final event. The turn is paused. |
| `done` | `{ text }` | Final event. The agent's reply. |
| `error` | `{ message }` | Final event. The turn failed after streaming began. |

Every stream ends with exactly one of `approval`, `done` or `error`. Errors before streaming begins are returned as normal JSON responses with a status code.

The `route` event preserves raw confidence and candidate probabilities. A valid zero confidence does not mean classification failed. The CLI displays probabilities as percentages; they express preference between routes, rather than a guarantee of a correct answer. Older saved route state may omit `probabilities`. Classifier failures propagate as errors, without a silent routing fallback.

The browser's `EventSource` only supports GET, so use a fetch-based client such as `@microsoft/fetch-event-source`.

## Status codes

| Code | Meaning |
| --- | --- |
| `400` | Invalid thread id or body, or `resume` answers that don't match the pending approvals |
| `401` | Missing or wrong token |
| `409` | A turn is already running on this thread, or `resume` was called with nothing pending |

## The approval round trip

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant G as Agent graph
    participant P as Postgres
    C->>S: POST /threads/demo/messages
    S->>G: startTurn
    G->>G: model calls exec_bash_command("uptime")
    G->>P: interrupt() saves state
    S-->>C: route, tool_call, approval {id}
    Note over C: The user decides, any time later
    C->>S: POST /threads/demo/resume {id: true}
    S->>G: resumeTurn
    P->>G: load saved state
    G->>G: tool runs uptime, model replies
    S-->>C: done {text}
```

Commands on the allow list run without pausing, so their whole turn arrives on the `messages` stream.

### With curl

```bash
curl -N http://127.0.0.1:3000/threads/demo/messages \
  -H "Authorization: Bearer $WINGMAN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"message": "run uptime"}'
```

```text
event: route
data: {"type":"route","choice":"powerful","confidence":0.54,"probabilities":{"fast":0.1,"powerful":0.9}}

event: tool_call
data: {"type":"tool_call","name":"exec_bash_command","args":{"command":"uptime"}}

event: approval
data: {"approvals":[{"id":"3f332c5b18d1cacb8391e4722dd64e54","command":"uptime"}]}
```

```bash
curl -N http://127.0.0.1:3000/threads/demo/resume \
  -H "Authorization: Bearer $WINGMAN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"answers": {"3f332c5b18d1cacb8391e4722dd64e54": true}}'
```

```text
event: done
data: {"text":"System uptime: 6 hours 38 minutes. Load averages: 1.80, 11.13, 17.32."}
```

## Bruno collection

`apps/server/bruno` contains a [Bruno](https://www.usebruno.com) collection covering every endpoint and the error cases.

1. Open the folder in Bruno and select the `local` environment.
2. Set the `token` secret. Bruno stores it locally, never in the files.
3. Run **Send message**: it saves the approval id for **Approve** and **Deny**.

## Behaviour to know about

- **Closing the connection cancels the turn.** If it was paused, the next message to that thread declines the pending command. [#7](https://github.com/himansu9805/wingman-harness/issues/7) proposes running turns in the background instead.
- **The final reply arrives on whichever stream ends the turn.** After an approval, that's the `resume` stream.
- **Turns run one at a time per thread.** A second request gets `409`.
