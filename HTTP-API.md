# HTTP API

The server runs in `apps/server`. Start it with `npm run dev:server`; the default address is `http://127.0.0.1:3000`.

## Authentication

Every endpoint requires `Authorization: Bearer <WINGMAN_API_TOKEN>`. Missing or invalid credentials return `401`.

## Thread lifecycle

Create a thread with `POST /threads`, then use its returned UUID for all thread-specific requests. Sending to an arbitrary ID no longer creates a conversation. This breaking change landed in [PR #17](https://github.com/himansu9805/wingman-harness/pull/17).

```mermaid
flowchart LR
    Create["POST /threads"] --> Send["POST /threads/:id/messages"]
    Send --> History["GET /threads/:id/messages"]
    History --> Delete["DELETE /threads/:id"]
```

The catalogue contains API-created conversations only. Existing checkpoint-only conversations, CLI sessions and scheduled jobs are not imported. There is no migration requirement for experimental history.

## Endpoints

| Request | Success | Response |
| --- | --- | --- |
| `POST /threads` with `{}` | `201` | `{ "id": "<generated-id>" }` |
| `GET /threads?limit=20&cursor=...` | `200` | `{ "threads": [...], "nextCursor": "..." }` |
| `GET /threads/:id/messages?limit=50&cursor=...` | `200` | `{ "messages": [...], "nextCursor": "..." }` |
| `POST /threads/:id/messages` with `{ "message": "run uptime" }` | `200` | SSE stream ending in `approval`, `done` or `error` |
| `GET /threads/:id/pending` | `200` | `[{ "id": "<approval-id>", "command": "uptime" }]` |
| `POST /threads/:id/resume` with `{ "answers": { "<approval-id>": true } }` | `200` | SSE stream continuing the turn |
| `DELETE /threads/:id` | `204` | Empty body, including when the ID is already absent |

All thread-specific operations except DELETE return `404` for unknown or deleted IDs. IDs must be 1–64 letters, digits, `_` or `-`. Every pending approval needs one boolean answer keyed by approval ID; `false` declines it.

## Catalogue and pagination

Each catalogue entry contains `id`, `title`, `createdAt` and `updatedAt`. Titles start as `New conversation`; the first user message assigns the first 80 Unicode code points of its trimmed text. Later messages do not replace the title. Timestamps are ISO strings.

Catalogue pages sort by `updatedAt` descending, then ID descending. History returns the newest page first, in chronological order within that page. Prepend subsequent history pages to display older messages. History cursors pin a checkpoint snapshot, so newer messages do not shift the earlier pages. Refresh without a cursor for the latest state.

Limits accept 1–100 and default to 20 catalogue entries or 50 messages. `nextCursor: null` means the end. Return cursors unchanged to their corresponding endpoint; history cursors belong to one thread. Catalogue ordering can change as threads become active; refresh the first page to see current activity.

## Message history

```json
{
  "messages": [
    { "id": "user-message", "role": "user", "text": "run uptime" },
    {
      "id": "assistant-message",
      "role": "assistant",
      "text": "",
      "toolCalls": [{
        "id": "call-1",
        "name": "exec_bash_command",
        "args": { "command": "uptime" },
        "result": { "output": "...", "truncated": false }
      }]
    }
  ],
  "nextCursor": null
}
```

System/internal messages and raw tool messages are hidden. Tool results attach to the assistant call by its tool-call ID. An unanswered call has no `result`; use `/pending` to restore its approval card. Empty assistant messages with tool calls are retained.

Both streamed results and history use a maximum 10,000 UTF-16-code-unit output preview, with a `truncated` flag. The full result remains in the checkpoint and model context.

## Events

Streams use Server-Sent Events: `event: <name>` followed by `data: <json>` and a blank line.

| Event | Data | Meaning |
| --- | --- | --- |
| `route` | `{ type, choice, confidence, probabilities? }` | Selected model and unrounded classifier values |
| `tool_call` | `{ type, name, args, toolCallId? }` | Tool invocation |
| `skill` | `{ type, name, toolCallId? }` | Skill loading |
| `memory` | `{ type, name, args, toolCallId? }` | Memory tool invocation |
| `tool_result` | `{ type, name, toolCallId, output, truncated }` | Bounded result preview |
| `approval` | `{ approvals: [{ id, command }] }` | Turn paused; stream ends |
| `done` | `{ text }` | Final answer; stream ends |
| `error` | `{ message }` | Failure after streaming started; stream ends |

Use `toolCallId` to match tool calls and results, including across separate message/resume requests. Approval IDs identify graph interrupts and are different from tool-call IDs. No result is emitted while a call is still waiting for approval. A declined or blocked tool call returns a rejection result.

The `route` event preserves probabilities and raw confidence. Zero confidence is valid and does not establish classifier failure. The CLI displays candidate probabilities as percentages. The routing middleware does not silently fall back on errors.

Failures before streaming starts use a normal HTTP error response. Client disconnects can interrupt a stream without a terminal event. Use a fetch-based streaming client for POST requests; native `EventSource` supports GET only.

## Approval round trip

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant G as Harness
    participant P as Postgres
    C->>S: POST /threads
    S-->>C: 201 {id}
    C->>S: POST /threads/:id/messages
    S->>G: startTurn
    G->>P: Save paused tool call
    S-->>C: route, tool_call, approval
    C->>S: POST /threads/:id/resume
    S->>G: resumeTurn with approval answers
    G->>G: Run approved tool and continue model
    S-->>C: tool_result, done
```

A new message on a paused thread declines its outstanding approvals before starting the new turn. Use `/resume` to continue the waiting turn. Commands on the allow list complete within the original message stream.

## Curl walkthrough

Create a thread, then copy the ID from the response:

```bash
curl http://127.0.0.1:3000/threads \
  -H "Authorization: Bearer $WINGMAN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'

export THREAD_ID='<returned-id>'

curl -N "http://127.0.0.1:3000/threads/$THREAD_ID/messages" \
  -H "Authorization: Bearer $WINGMAN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"message":"run uptime"}'
```

Resume using the actual approval ID from the stream:

```bash
curl -N "http://127.0.0.1:3000/threads/$THREAD_ID/resume" \
  -H "Authorization: Bearer $WINGMAN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"answers":{"<approval-id>":true}}'

curl "http://127.0.0.1:3000/threads/$THREAD_ID/messages" \
  -H "Authorization: Bearer $WINGMAN_API_TOKEN"

curl -X DELETE "http://127.0.0.1:3000/threads/$THREAD_ID" \
  -H "Authorization: Bearer $WINGMAN_API_TOKEN"
```

## Status codes and deletion

| Code | Meaning |
| --- | --- |
| `400` | Invalid ID, body, limit, cursor or approval answers |
| `401` | Missing or invalid bearer token |
| `404` | Unknown or deleted thread, except idempotent DELETE |
| `409` | Active send/resume/delete on the same thread, incomplete deletion, or resume with nothing pending |

Deletion removes catalogue and checkpoint state without executing pending commands. It does not erase global graph memory or scheduled tasks. If cleanup partially fails, a durable deletion marker hides the entry from the catalogue and blocks ordinary use; retry DELETE to complete it.

Mutation locking currently applies within one server process. Multiple API workers need shared locking. Closing the client cancels the running turn; background turns and per-thread event subscriptions are tracked in [#7](https://github.com/himansu9805/wingman-harness/issues/7).

## Bruno collection


Open `apps/server/bruno`, select `local`, and set its secret `token` to
`WINGMAN_API_TOKEN`. `threadId` starts empty: run **0 Create thread** first.
Its post-response script saves `res.getBody().id` with `bru.setEnvVar`.

1. Run **0 Create thread**, then **1 Pending** (initially `[]`).
2. Run **2 Send message**. If it pauses, run Pending again, then choose
   **3 Approve** or **4 Deny**. These are alternatives, not consecutive steps
   for the same approval. Send again to obtain another approval to test the
   other branch. The send script captures the first approval ID; for multiple
   approvals, supply all IDs from Pending in the resume body.
3. Run **5 History**, then **6 List threads**. Check the title and message/tool
   result shapes. To check pagination, lower the limit and append the returned
   `cursor` query parameter manually. Write a new message between history
   page requests and confirm older pages still use the original snapshot.
4. Run **7 Delete thread** twice; both should return `204`. History and Pending
   for that ID should now return `404`, and List should omit it.
5. Run **errors/Unknown thread** independently for `404`, and
   **errors/No token** for `401`. For **errors/Empty message**, create a thread
   first and expect `400`.
6. For **errors/Resume with nothing pending**, run **0 Create thread**
   immediately beforehand, before sending or requesting approvals. Expect
   `409` on this fresh, existing thread. No pre-request creation is needed.

Run these requests interactively; a blind collection run would execute both
approval branches and the error cases on the same evolving thread. The
[automated testing guide](Testing) covers the existing test commands and
isolation strategy. Live Bruno checks require the configured server and its
external services.

Per-thread mutation locking currently applies within one server process. Running
multiple API workers against the same database requires shared locking.
