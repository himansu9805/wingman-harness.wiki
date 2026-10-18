# Scheduled Tasks

With scheduling enabled, the agent can set reminders and recurring jobs: "remind me in 10 minutes to stretch" or "every weekday at 9, remind me to plan my day".

## Enabling

```bash
SCHEDULER_ENABLED=true
POSTGRES_CONNECTION_STRING=postgres://...
```

Jobs are stored in Postgres using [Agenda](https://github.com/agenda/agenda).

> **Run the scheduler in one process only.** Today only the CLI runs scheduled jobs. If several processes share the same database with the scheduler running, each due job goes to whichever picks it up first. Moving the scheduler into the server is tracked in [#7](https://github.com/himansu9805/wingman-harness/issues/7).
>
> The scheduling tools are offered to the agent wherever `SCHEDULER_ENABLED=true`, including the server. Jobs created through the API are stored, but they only run while a CLI with the scheduler is running.

## Tools

| Tool | What it does |
| --- | --- |
| `schedule_task` | Runs once, later. `when` accepts a relative time ("in 10 minutes"), a clock time ("11:03 AM") or an ISO date-time. |
| `schedule_recurring_task` | Repeats on a cron expression (`0 9 * * *`) or an interval (`30 minutes`, `2 hours`). |
| `list_scheduled_tasks` | Lists tasks with their id, prompt, next run and schedule. |
| `cancel_scheduled_task` | Cancels a task by id. |
| `show_scheduled_task_runs` | Shows recent runs and their results. |

Each task stores a **prompt**: a full sentence saying what to do when it fires, such as "Tell the user it's time to drink water." The prompt runs in a new conversation with no memory of the one that created it, so it must contain every detail needed.

## When a task fires

1. The CLI shows `⏰ scheduled task <id>: <prompt>`.
2. The agent runs the prompt in the task's own thread (`scheduled-<jobId>`), framed so it carries out the task rather than scheduling it again. For a reminder, the agent's reply is the reminder.
3. Commands that need approval are declined, because nobody may be at the keyboard.
4. The result is printed and recorded.

## Run history

Every run is recorded in the `task_runs` table:

| Column | Contents |
| --- | --- |
| `job_id`, `prompt`, `thread_id` | Which task ran |
| `status` | `success`, `failed` or `interrupted` |
| `output`, `error` | The reply, or what went wrong |
| `started_at`, `finished_at` | Timing |

Ask the agent "show me recent runs of my reminders", or query the table directly.
