# Web Interface

The React interface is available on `main` since [PR #35](https://github.com/himansu9805/wingman-harness/pull/35).

Start the backend and web server from the repository root in separate terminals.

```bash
npm run dev:server
npm run dev:web
```

Open [Wingman](http://127.0.0.1:5173) and send your first message. “New conversation”
opens a local draft; the thread is created when you submit its first message. The web server
reads the repository's root `.env` automatically; there is no connection form.
Set these server-side values there, or override them in `apps/web/.env`:

```bash
WINGMAN_API_URL=http://127.0.0.1:3000
WINGMAN_API_TOKEN=<same-token-as-the-backend>
```

`WINGMAN_API_URL` defaults to the local backend (`PORT`, or 3000). The browser
calls the same-origin `/api/threads` proxy; the web server adds the API token.
The token is never stored in the browser or embedded in its JavaScript. An
[environment template](https://github.com/himansu9805/wingman-harness/blob/main/apps/web/.env.example) is included. Restart the web server
after changing environment values. Do not prefix the token with `VITE_`, which
would expose it in browser assets.

Refreshing restores the selected conversation and pending approval cards. Each
assistant turn groups model selection, tool activity, memory recall, and the
reply into one aligned block. Tool outputs expand in place. Event subscriptions
reconnect without resending messages.

The web app uses React, Vite, and Astryx's neutral theme. `npm run build`,
`npm run typecheck`, and `npm test` include the web workspace. `npm run preview
-w @wingman/web` serves a local build with the same private API proxy. For a
production deployment, serve the built assets behind a same-origin server proxy
that injects the token; a plain static file host cannot do that. The bundled web
servers bind to loopback for local use.

## Scheduled tasks

Choose **Scheduled** to view tasks and select a row to open its detail dialog. **New task** opens a conversation draft. Create or change schedules by asking Wingman in chat. **Open chat** returns to the originating conversation, which contains execution results and tool approvals. The scheduler has no separate run-history view or history polling. Refer to [Scheduled Tasks](Scheduled-Tasks).

The conversation sidebar reads the backend `hasScheduledTasks` flag to display a clock indicator. The thread catalogue refreshes periodically and through its Refresh control.

## Sandbox terminal

Choose **Sandbox** to see conversation sandboxes, their aerospace names, conversations and container statuses. Select **View output** for a read-only terminal. The dialog shows the current container ID and connection state; it streams the actual PTY output and resizes with the dialog. Command input remains controlled by the agent tool and approvals.

The actions menu can stop or remove a container. Both actions discard its temporary files after active work settles. Save anything needed before doing so. A later command can restart or replace the container. See [Docker Sandbox](Docker-Sandbox) for lifecycle, networking and recovery details.

## Delegated work (PR #37)

Specialized agents use the shared runtime and durable task-plan machinery described in [Specialized Agents](Specialized-Agents).

The web app shows a compact list of delegated tasks in the originating assistant turn. Expand a task to inspect its objective, dependencies, result, recent tool activity and usage/timing. Pending and blocked tasks remain visible. Approval prompts identify the responsible task and agent; multiple commands receive independent decisions before Submit decisions. Persisted user declines are labelled explicitly.

Reconnecting replays the durable event journal over WebSocket and replaces complete plan snapshots. It never resubmits messages or approvals. Child token totals are already included in the turn footer; parallel durations are not additive. Keyboard-accessible disclosure buttons preserve independent task expansion. See [Specialized Agents](Specialized-Agents) for state and failure semantics.

## Tool and delegation order

Orchestrator tool calls appear in execution order: earlier calls, the delegated-work card at its parent `delegate_task` call, later calls, then the final answer. Saved history and live events are reconciled by call IDs. New plan snapshots update the existing card without moving it or duplicating calls, including during partial history refreshes. Child activity remains inside its task card.

## Generated chat titles

[Chat Titles](Chat-Titles) describes asynchronous backend title generation from the first user query, including implementation availability. The selected chat applies `thread_title` notifications without resetting completed or approval-paused turns; later refreshes read the persisted title.
