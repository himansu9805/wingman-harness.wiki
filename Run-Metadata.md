# Run metadata

Implemented in [PR #27](https://github.com/himansu9805/wingman-harness/pull/27) for [issue #26](https://github.com/himansu9805/wingman-harness/issues/26). Available on `main`.

The server persists execution timing and provider-reported token usage in the thread event journal. Clients consume authoritative backend values; they should not infer processing time or tokens from a browser timer or response length.

## Read and stream

`GET /threads/:threadId/runs?limit=20&cursor=…` requires the same bearer token as other thread endpoints. `limit` accepts 1–100. The response is `{ runs: RunMetadata[], nextCursor: string | null }`, newest metadata update first. Each run appears once with its latest persisted snapshot. Use `nextCursor` to continue; it belongs to one thread. This is a live listing, so updates to active runs can move them between pages.

The `/threads/:threadId/events/ws` WebSocket emits JSON event frames whose `event` payload includes `{ type: "run", runId, createdAt, metadata }`. Every event includes its persisted `createdAt` timestamp. Keep the last event ID for replay. Repeated metadata snapshots replace the previous snapshot for the same `runId`; never add their token totals together. The existing `done`, `approval`, and `error` events remain terminal signals for an execution segment; the WebSocket stays open.

The database initializes a partial index over run snapshots. No separate run table or manual SQL migration is required. Deleting a thread deletes its metadata with the journal. Events from before this feature have no reconstructed metadata.

## Identity and state

- `runId`: the execution segment accepted by POST messages or resume.
- `turnId`: the first run's ID. Approval resume runs retain this ID.
- `parentRunId`: the immediately preceding paused segment, or null for a new turn.
- `origin`: `message`, `resume`, or `scheduled`.
- `status`: `running`, `paused`, `completed`, `failed`, or `interrupted`.

A paused segment has stopped executing, but its turn has not completed. Resume creates a new run with its own usage and duration. Turn totals include each segment once. Sending a new message while an earlier turn awaits approval marks the abandoned turn interrupted; the existing approval cleanup executes as part of the new message's run.

Scheduled runs use the same metadata pipeline. Graceful shutdown finalizes active runs as interrupted. A hard process crash can leave the last persisted snapshot marked running with no completion timestamp; that is not evidence of completion. Model-usage snapshots are persisted as calls finish, but providers cannot always report usage for interrupted or failed calls.

## Timing fields

| Field | Meaning |
| --- | --- |
| `startedAt` | Segment execution start, ISO 8601 UTC; excludes request validation/preparation |
| `finishedAt` | Segment stop timestamp, null while running; a pause is a stop, not turn completion |
| `elapsedMs` / `processingMs` | Active segment duration measured with a monotonic clock |
| `approvalWaitMs` | Time between the preceding pause and this resume starting; zero for a new turn |
| `turn.startedAt` | Original segment's start |
| `turn.completedAt` | Final completion, failure, or interruption time; null while running or paused |
| `turn.elapsedMs` | Wall-clock time from original start to this snapshot |
| `turn.processingMs` | Sum of active segment durations |
| `turn.approvalWaitMs` | Sum of approval waits across resumes |

Processing time includes model/network latency, tools, graph execution and server event persistence. It is not model-only latency. Approval waiting includes the interval from recording a pause until resumed execution starts. Wall-clock adjustments can affect elapsed/wait timestamps; active segment measurements remain monotonic. Snapshots describe the time they were recorded, not a continuously advancing timer.

## Token usage

Each segment's `usage` and cumulative `turn.usage` contain:

- `scope: "agent"`: counts agent generations, including tool-request and final-answer calls. The separate routing classifier is excluded because its middleware does not expose usage here. These totals are not a billing estimate for the entire application.
- `modelCalls`, `reportedCalls`, `missingCalls`: completed/generated calls observed plus failed model calls reported through callbacks. Missing calls lack at least one main count. Calls with some data can count as both reported and missing.
- `inputTokens`, `outputTokens`, `totalTokens`: sums of available provider-reported counts. A field is null if no observed call reported that field. Partial sums are lower bounds, not full totals.
- `availability`: `complete` when every observed call reports all three main counts; `partial` when some usage is known but at least one call lacks counts; `unavailable` when no main counts are reported (including no calls yet).
- `cachedInputTokens`, `reasoningOutputTokens`: optional reported subsets, not additional tokens to add to `totalTokens`. Null means unavailable. When only some calls report a subset, its sum covers those reports only.

A real zero is `0`, never null. Unknown usage is not estimated from text. Failed provider calls retain unknown counts unless a generation with usage was already observed. Multiple tool calls from one model generation count as one model call. Duplicate stream updates of the same identified AI message are counted once within an execution segment.

## Testing

Bruno includes **Run metadata**; use a WebSocket client or the web app for events. Unit and HTTP tests cover aggregation, missing/zero usage, approval/resume correlation, scheduled and interrupted runs, pagination, timestamps and replay. Postgres integration tests verify that the latest snapshot survives repository reconnection without duplicating earlier snapshots in pagination.

## Delegated work (PR #37)

Specialized agents use the shared runtime and durable task-plan machinery described in [Specialized Agents](Specialized-Agents).

With specialized agents, `usage` and `turn.usage` include coordinator and delegated worker calls once. `delegation_plan` WebSocket snapshots provide per-task provider counts, attempted/missing call counts, processing/approval waiting and bounded results. Replace each plan snapshot rather than summing updates. Unknown token counts remain unavailable or partial; token subsets remain subsets. Parallel task durations overlap, so use parent turn timing or plan elapsed time for wall-clock duration. Snapshots describe their recorded `asOf` time. See [Specialized Agents](Specialized-Agents).
