# Docker Sandbox

> This page describes the Docker sandbox integration under development; it is not yet available on `main`.

Wingman can execute approved command-tool calls on the host (the default) or inside a per-conversation Docker container. In the root `.env` file set:

```dotenv
COMMAND_EXECUTION_TARGET=sandbox
```

Install and start Docker Desktop or Docker Engine, and start Wingman as usual. On startup Wingman builds the pinned lightweight Alpine image from `packages/core/sandbox/Dockerfile`; the first build may need network access to download the image. Wingman creates a container when the first command is run and reuses it for the conversation, including delegated tasks and scheduled runs that use that conversation. It keeps the full container ID in PostgreSQL. A stopped container is restarted on the next command, with a warning that its temporary files were lost. If its recorded container is missing, Wingman creates a fresh replacement for the same conversation and warns that the old temporary files are unavailable.

The container runs as a non-root user with all capabilities dropped, `no-new-privileges`, no network, no host mounts, a read-only root filesystem, and a 64 MiB writable `/tmp`. It has one CPU, a 256 MiB memory limit and a 128-process limit. The working directory is `/tmp`; the image provides Python 3 and Alpine's BusyBox tools. The host environment is not forwarded. Commands run through the sandbox shell, retain Wingman's approval checks, have a 30-second deadline and bounded output, and never fall back to the host if Docker fails. Heredocs, pipes and redirection are supported in sandbox mode; the complete script requires approval.

`/tmp` is memory-backed: files persist across commands while the container is running, but are lost if it stops or Docker restarts. Wingman removes the conversation's container when its thread is deleted. The application and its host-side MCP servers remain outside the container. Docker daemon access is privileged, so run Wingman only with a trusted Docker daemon and protect access to it.

## View sandboxes

Open **Sandbox** in the web sidebar to see Wingman-owned containers, their status, container ID, creation and last-use times, and expiry state. Select a sandbox to view command stdout and stderr in an xterm.js terminal. The terminal is read-only: it has no input channel and cannot run commands. Use the conversation and its approval flow to run commands.

Output is streamed by Wingman's executor because Docker's container logs do not include `docker exec` output. The view shows a bounded recent output buffer held in the current server process; it is not a durable shell transcript, does not contain output from commands run outside Wingman, and is cleared when the server restarts. The list shows up to the 100 most recently used sandboxes.

## Container lifecycle

By default Wingman keeps containers running on graceful shutdown and expires them after 24 hours without a sandbox command. Configure the policy in the root `.env`:

```dotenv
SANDBOX_IDLE_TIMEOUT_HOURS=24
SANDBOX_SHUTDOWN_ACTION=retain
```

The idle timeout is measured from completion of the last sandbox command, with a minimum of one minute. Wingman checks on startup and every five minutes while running; active sandbox commands are protected from expiry. Expiry removes the container and its temporary files. The conversation remains. Its next sandbox command creates a replacement container and warns that the expired workspace files are unavailable. After a crash, there is no independent cleanup while Wingman is stopped: overdue containers are removed on its next startup.

Set `SANDBOX_SHUTDOWN_ACTION=stop` to stop idle tracked containers during graceful shutdown instead of retaining them. Stopping destroys their `/tmp` files; on the next command Wingman restarts the same container and warns that its previous temporary files were lost. This option affects tracked containers shared through the same database and Docker daemon, including idle ones used by another Wingman instance; active commands are skipped. Neither expiry nor shutdown cleanup affects unrelated Docker containers. Deleting a conversation removes its container immediately.

If a request is canceled or its Docker connection is interrupted, the remote command's outcome can be uncertain; avoid automatically retrying side effects. A command that reaches the deadline can exit with status 124, which a program can also return on its own.

For an opt-in real integration test, set `TEST_POSTGRES_CONNECTION_STRING` to a test database and run `npm run test:docker -w @wingman/core`. The test builds the image, creates a temporary container and database schema, verifies isolation and file reuse, and cleans up its test resources.
