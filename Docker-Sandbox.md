# Docker Sandbox

Wingman's built-in command tool runs only in a conversation-owned Docker sandbox. Docker CLI and a reachable daemon are required at startup; there is no host-shell fallback. PostgreSQL and the configured model services are also required. From the repository root, run `npm install` after pulling changes to install the supervisor workspace dependency. `COMMAND_EXECUTION_TARGET` is no longer used.

Start Docker Desktop or Docker Engine, then start Wingman. The server builds the image from `packages/core/sandbox/Dockerfile` and creates a container when the conversation first runs a sandbox command. A conversation and its delegated agents share one persistent Bash session in that container. Commands in the same sandbox run one at a time; separate sandboxes can run concurrently.

The shell runs in a pseudo-terminal (PTY). Changes to the working directory, shell variables, and exported environment carry over to later commands in the same session. Standard output and standard error are combined by the PTY; output from background processes can appear while a later command is running. The sandbox tool accepts shell scripts, including heredocs, pipes, and redirection, subject to Wingman's approval policy. The current command deadline is 90 seconds. Programs requiring interactive input are not supported by the read-only viewer and can time out.

Each conversation container has a dedicated Docker bridge network, a read-only root filesystem, a 64 MiB writable `/tmp`, one CPU, a 256 MiB memory limit, a 128-process limit, no host mounts, and a non-root user with capabilities dropped and `no-new-privileges`. The image includes Python 3, Node.js, npm, Bash, Git, curl, and jq. The Node supervisor uses the pinned `node-pty` 1.2.0-beta.18; it is compiled against Alpine libraries inside the image. The host environment is not forwarded. A bridge network allows outbound connections and may also reach services on the host or local network; it is not a domain allowlist. Wingman's host-side MCP servers are outside this sandbox. Docker daemon access is privileged.

## View sandbox output

Open **Sandbox**, then select **View output** for a container. The dialog displays command output through a read-only xterm.js terminal over an authenticated WebSocket. The browser cannot enter shell commands. It can resize the PTY; if multiple viewers resize it, the most recent size is used.

Output is retained in a bounded buffer in the server process (up to 65,536 UTF-16 code units per sandbox and 200 sandbox buffers). A reconnect can replay retained output and reports gaps; the buffer is not a durable transcript and is lost when the server restarts. The list shows up to 100 recently used sandboxes, each with a stable aerospace-themed name, conversation and status. The output dialog shows the current container ID. The sandbox name remains stable when its container is replaced; the ID changes. Commands and terminal output can contain sensitive information; anyone authorized to view the sandbox can see the retained output.

## Session and container lifecycle

The shell environment and working directory last for the life of the shell session. The supervisor closes an abandoned session after it stops receiving the server's heartbeat. Stopping, removing, or replacing the container ends the session. A server restart also ends the server-owned shell session even when the container is retained; the next command starts a new shell and reports that previous shell state is unavailable. Files in `/tmp` survive a graceful server restart while the container remains running, but are lost if the container stops or is removed.

If a command is interrupted or its outcome cannot be established, Wingman records that uncertainty and blocks further commands in the sandbox. Use **Stop container** or **Remove container** in the Sandbox menu to reset it. Both actions wait for any active command to finish and discard `/tmp` files; the conversation remains. The next command restarts a stopped container or creates a replacement. Commands are not automatically retried after an uncertain outcome.

By default Wingman retains containers on graceful shutdown and expires idle sandboxes after 24 hours. Configure:

```dotenv
SANDBOX_IDLE_TIMEOUT_HOURS=24
SANDBOX_SHUTDOWN_ACTION=retain
```

The idle timeout is measured from the last sandbox command, with a minimum of one minute. Wingman checks on startup and every five minutes while running; active commands are protected from expiry. Expiry removes the container and temporary files. If Wingman is stopped, overdue containers are cleaned up on its next startup. `SANDBOX_SHUTDOWN_ACTION=stop` stops tracked idle containers during graceful shutdown and discards their temporary files. Deleting a conversation removes its container and dedicated network. A conversation's PTY has one server owner; another server instance cannot run commands in a separate shell for the same session.

Existing containers built before the Node PTY supervisor was added do not contain the current supervisor. Remove and recreate such a sandbox from the Sandbox page to use the persistent shell; save any files first because removal deletes `/tmp`.

## Verification

With an isolated test database configured through `TEST_POSTGRES_CONNECTION_STRING`, run `npm run test:docker -w @wingman/core` for sandbox lifecycle tests and `npm run test:sandbox -w @wingman/server` for the PTY-to-WebSocket integration test. The tests create temporary containers and database schemas and clean them up.
