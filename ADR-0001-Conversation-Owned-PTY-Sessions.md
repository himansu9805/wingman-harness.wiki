# ADR 0001: Conversation-owned persistent PTY sessions

**Status:** Accepted (implemented in PR #47).

## Context

A separate shell for each command loses the working directory and environment between commands. Agents working on the same conversation need a shared execution context, while users need a read-only live view of the terminal.

## Decision

Each active conversation sandbox has one server-owned Bash PTY session. Commands are serialized per sandbox and retain the existing approval policy. A Node.js supervisor inside the container uses `node-pty` to own the shell and sends completion over a separate control channel and uses a terminal output boundary to order output before completion. The web application observes a bounded, sequenced event stream over an authenticated WebSocket; terminal input remains available only to the sandbox tool. A database-backed ownership lock prevents separate server runtimes from running different sessions for the same conversation.

The server records command intent before execution. If the outcome is uncertain, later commands are blocked until the sandbox is explicitly stopped or removed. Shell state resets when the session ends, including server restart. Container files in `/tmp` are also lost when the container stops or is removed.

## Consequences

Agents in a conversation share shell state and can interfere through that state, so commands must not run concurrently. PTY output merges stdout and stderr, and background process output can appear during subsequent commands. Output replay is bounded and process-local rather than a durable terminal transcript. Interactive terminal input from users is not supported. A shared PTY and its shell protocol are not a security boundary between agents; container isolation and the approval policy remain important.

The supervisor is started with `docker exec`, but individual commands are submitted to its persistent shell. A per-command `docker exec` approach was rejected because it cannot preserve shell state. A persistent shell without a PTY was not selected because the requested execution environment should behave like a terminal.
