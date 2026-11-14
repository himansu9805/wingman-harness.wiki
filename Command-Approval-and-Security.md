# Command Approval and Security

Wingman's built-in `exec_bash_command` tool runs only in a conversation-owned Docker sandbox. The coder agent uses the same tool and approval policy; there is no local host shell executor.

## How commands are checked

Wingman parses a command to identify a narrow allow list: `pwd`, `git status`, `git log *`, `ls *` and `docker ps *`. Only simple commands matching that list and the conservative syntax check run without approval. Matching a rule does not guarantee the executable is installed in the sandbox. Everything else, including `rm`, interpreters, pipes, heredocs, redirects, expansions and compound scripts, requires approval for the complete script. A trailing `*` in a rule matches additional arguments.

The approved script runs in the conversation's persistent Bash PTY. The default command deadline is 90 seconds. Wingman does not automatically retry an interrupted or uncertain command. An earlier host-target approval cannot authorize a sandbox command. See [Docker Sandbox](Docker-Sandbox) for lifecycle and recovery.

The sandbox is a Docker container, not a comprehensive security boundary for all Wingman capabilities. It has no host mounts or Docker socket by default, but its bridge network can reach destinations allowed by Docker and the environment; there is no destination allow-list. The server, model calls and host-side MCP processes run outside the sandbox. Docker daemon access itself is privileged.

## Who answers an approval

| Where | How |
| --- | --- |
| CLI | Asks `Execute command: "…"? [y/N]`. Ctrl+C cancels the turn. |
| HTTP API | The persistent thread stream emits `approval`; the client calls `resume` and receives `202`. The subscription stays open. See [HTTP API](HTTP-API). |
| Scheduled tasks | Server runs can pause for a user decision in the originating conversation; the CLI scheduler declines approvals automatically. |

An approval left unanswered is declined when the next message arrives on that thread.

## What approval guarantees

- **It's enforced inside the agent graph.** A command that needs approval can't run until a turn is resumed with `true` for its approval id. A client can't skip the check.
- **Each command is approved on its own.** Approving `df -h` doesn't approve anything else.
- **Declined commands aren't retried automatically.** The agent is told to ask you how to proceed. (Re-running after an explicit request is tracked in [#5](https://github.com/himansu9805/wingman-harness/issues/5).)

## Limits to understand

- **The allow list is trusted completely.** Anything matching it runs without asking. Keep it short and read-only.
- **Approved scripts have broad access inside the sandbox.** They can modify its writable files and use its network access. Review the entire script before approving it.
- **MCP tools aren't covered.** Tools from MCP servers run without Wingman's approval step. Only add servers you trust. Some servers, such as browser automation, are powerful.
- **Prompt injection is possible.** Content the agent reads (web pages, files, command output) can try to steer it. Approval prompts are your check: read each command before approving it.

## Running the server safely

- It binds to `127.0.0.1` only. Don't expose it to a network without real authentication, TLS and per-user access control.
- Use a long random `WINGMAN_API_TOKEN` and keep it out of version control.
- Set `WEB_ORIGIN` to the exact origin of your web client.
- Saved conversations include the output of approved commands. Keep the Postgres database private and back it up like any other personal data.
