# Scheduled Tasks

With scheduling enabled, the agent can set reminders and recurring jobs: "remind me in 10 minutes to stretch" or "every weekday at 9, remind me to plan my day".

## Enabling

```bash
SCHEDULER_ENABLED=true
POSTGRES_CONNECTION_STRING=postgres://...
```

Jobs are stored in Postgres using [Agenda](https://github.com/agenda/agenda).

Run one scheduler owner per database. The server starts Agenda when `SCHEDULER_ENABLED=true` and delivers results to browser clients. The CLI can still run the scheduler independently; disable it in a CLI running alongside the server so jobs are delivered through the intended application.

## Tools

| Tool | What it does |
| --- | --- |
| `schedule_task` | Runs once, later. `when` accepts a relative time ("in 10 minutes"), a clock time ("11:03 AM") or an ISO date-time. |
| `schedule_recurring_task` | Repeats on a cron expression (`0 9 * * *`) or an interval (`30 minutes`, `2 hours`). |
| `list_scheduled_tasks` | Lists tasks with their id, prompt, next run and schedule. |
| `cancel_scheduled_task` | Cancels a task by id. |
| `show_scheduled_task_runs` | Shows recent runs and their results. |

Each task stores a **prompt**: a full sentence saying what to do when it fires, such as "Tell the user it's time to drink water." API-created jobs retain their originating thread; standalone jobs should contain every detail needed to run independently. Identical recurring prompts are scoped by originating thread, so conversations do not overwrite each other's schedules.

## When a task fires

### Server owner

1. Agenda dispatches the due task through the server's `TurnRunner` and keeps its job lock while execution finishes or pauses.
2. API-created jobs run on their originating thread. The server passes this binding through turn configuration to scheduling tools. CLI-created and older unbound jobs receive a new catalogued thread on each server invocation; find it through `GET /threads`.
3. The server persists a `scheduled` event containing `jobId` and `prompt`, then ordinary progress, tool results and `done` or `approval`. All events carry the run ID and arrive through `GET /threads/:id/events`; offline clients can replay them later.
4. Commands requiring approval remain paused. Read `/pending` and answer through `POST /threads/:id/resume`; the server never approves scheduled commands automatically.
5. A busy thread or existing pending approval defers the job for 30 seconds. Deferral does not count as execution and preserves the approval. A deleted bound thread fails without being recreated; cancel its recurring job separately.

### CLI owner

The CLI retains its terminal queue and prints `⏰ scheduled task <id>: <prompt>`. It uses the per-job thread `scheduled-<jobId>`, prints the result and records it. Unattended commands requiring approval are declined. Interactive CLI turns work with scheduling enabled or disabled.

Server and CLI turns frame the prompt as a task due now, so the model carries it out instead of scheduling it again. For a reminder, the reply is the reminder.

The event journal is persistent, but background execution is process-owned. There is no automatic replay of a partially executed turn after a crash. Agenda jobs and event writes do not provide exactly-once tool execution. Operate one server and one scheduler owner per database, and inspect history before retrying actions.

## Run history

Every run is recorded in the `task_runs` table:

| Column | Contents |
| --- | --- |
| `job_id`, `prompt`, `thread_id` | Which task ran |
| `status` | `success`, `failed`, `interrupted` or `paused` (waiting for an approval; a later resume has its own run ID) |
| `output`, `error` | The reply, or what went wrong |
| `started_at`, `finished_at` | Timing |

Ask the agent "show me recent runs of my reminders", or query the table directly.


## HTTP task management

The endpoints below are available on `main` since [PR #31](https://github.com/himansu9805/wingman-harness/pull/31), implementing the backend portion of [issue #28](https://github.com/himansu9805/wingman-harness/issues/28). The Scheduled web view is being implemented on `feat/8-react-web-app`; it is not yet available on `main`.

All endpoints require the same bearer token as the thread APIs.

| Endpoint | Behavior |
| --- | --- |
| `GET /tasks?limit=20&cursor=…` | Returns `{ schedulerEnabled, tasks, nextCursor }` |
| `DELETE /tasks/:taskId` | Cancels future scheduling; returns `204`, including an already-removed task |
| `GET /tasks/runs?limit=20&jobId=…&cursor=…` | Returns `{ runs, nextCursor }`; omit `jobId` for all scheduled execution results |

Limits accept 1–100. Cursors are opaque and endpoint-specific. A history cursor is also bound to its `jobId` filter; preserve that filter while paging. Task pages use descending UUID order, not chronological creation order. Run pages use descending persisted result ID, showing the most recently recorded results first. These are live listings rather than frozen snapshots.

Task summaries contain `id`, `prompt`, `threadId` (null for standalone tasks), `nextRunAt` (UTC ISO timestamp or null), `repeatInterval` (or null), and `state`. States follow Agenda's current job timestamps, with locked tasks reported as running and disabled tasks as paused. The originating conversation differs from the conversation receiving a standalone job's result; use each history entry's `threadId` to open the delivered result.

`schedulerEnabled: false` means this server is not processing jobs. Listing, cancellation and persisted history remain available; they do not start the dispatcher. A separate scheduler owner could still be processing those jobs. A disconnected database is an operational error, not an empty schedule.

Cancellation deletes only unlocked `agent-task` jobs from Agenda's existing table. Locked/running jobs return `409` without deletion, avoiding a race with the worker saving its next recurrence. Retry after the worker finishes or its lock is recovered. Cancellation does not interrupt an active command, answer a pending approval, or delete stored history. Invalid IDs return `400`; absent schedules are idempotent `204` responses.

History remains readable for cancelled or completed tasks. Entries contain `id`, `jobId`, `prompt`, `threadId`, `status`, `output`, `error`, `truncated`, `startedAt`, and `finishedAt`. Status describes the scheduled dispatch (`success`, `failed`, `interrupted`, or `paused`). A later manual approval/resume is recorded by the conversation/run metadata system; it does not rewrite the original scheduled dispatch result. Refer to [Run Metadata](Run-Metadata).

History output previews are capped at 16,000 characters and errors at 2,000, with `truncated` indicating shortening. Prompts in management responses are capped at 20,000 characters. These response limits do not alter stored results. All returned text must be rendered as text or appropriately sanitized markdown by clients.

The backend uses Agenda's existing `agenda_jobs` table and the existing `task_runs` results table. No duplicate task catalogue is introduced. It initializes an index for per-task history pagination automatically. The management queries are tested against the pinned Agenda Postgres schema; review this integration when upgrading Agenda.

Bruno includes List scheduled tasks, Cancel scheduled task and Scheduled task history. Set `taskId` explicitly before cancellation; the collection does not choose a task to cancel for you. Real Postgres tests use temporary schemas and verify locking, cancellation, pagination, bounded history and reconnection.


## Scheduled web view

The interface is available on `feat/8-react-web-app` pending [PR #35](https://github.com/himansu9805/wingman-harness/pull/35) merging. See [Web Interface](Web-Interface) for setup.

Choose **Scheduled** in the sidebar. This opens the task list without creating a conversation. The `#scheduled` route restores this view after a reload.

Rows show each task's instruction, readable recurrence, next local run time, and running or failure state. The page identifies the browser's time zone. Select a row for its instructions, schedule, next run, and status. Schedule descriptions use server time while next-run timestamps are converted to browser time.

**New task** opens a conversation draft. Ask Wingman to create or change a schedule in chat. The detail dialog's **Open chat** button opens the originating conversation and its execution results and approvals. Standalone tasks without an origin do not offer this link. Execution history is accessed through chat, with no separate scheduler history screen or history requests.

**Delete task** opens confirmation before removing future scheduling. Running tasks have deletion disabled. A backend conflict is displayed if a job becomes locked before deletion completes. Duplicate submissions are blocked, and transport failures prompt a refresh before retrying.

The list refreshes every 15 seconds while visible and supports manual refresh and pagination. Loading, empty, error, and disabled-scheduler states have distinct feedback. Controls support keyboard navigation and narrow screens.

`GET /threads` returns `hasScheduledTasks`, calculated by the backend from task ownership for the current catalogue page and persisted standalone provenance. The sidebar reads this boolean directly. All task states count while a task exists. Deleting the last associated task clears the indicator for an ordinary conversation on the next catalogue refresh.
