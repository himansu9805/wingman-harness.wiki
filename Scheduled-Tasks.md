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
