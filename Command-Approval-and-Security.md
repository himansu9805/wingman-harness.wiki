# Command Approval and Security

Wingman's command tool can run commands on the host or in a Docker sandbox, depending on trusted configuration. This page explains how each target is checked.

## How commands are checked

`exec_bash_command` (`packages/core/src/capabilities/commands.ts`) handles every command in three steps:

1. **Select target.** Trusted configuration chooses host or sandbox; the model cannot change it.
2. **Check.** Host commands use the argument parser and host deny/allow rules below. In sandbox mode, the full command is run by the sandbox shell: only a conservative set of simple allowlisted commands runs without approval; all other commands and shell scripts require approval.
3. **Act.** The approved command runs on its selected target, with no fallback from sandbox to host.

| Verdict | Default patterns | What happens |
| --- | --- | --- |
| Allow | `docker ps`, `docker ps *`, `git status`, `git log *`, `ls *`, `pwd` | Runs immediately. |
| Host deny | `rm *`, `sudo *`, `shutdown *`, `reboot *`, `kill *`, `killall *` | Blocked in host mode. In sandbox mode these commands require approval. |
| Ask | Anything else | The turn pauses until someone approves or declines. |

A trailing `*` matches any further arguments. Host mode rejects heredocs, pipes, redirection, command chaining and wildcards and executes a single argument vector without a shell. Sandbox mode supports these constructs through `/bin/sh -c`; Wingman passes the exact script as an argument and asks for approval for the complete script. Commands have a 30-second timeout. Syntax filtering is not a complete security boundary: an approved interpreter or program can still modify files accessible to its execution target. A dedicated file-writing tool is not provided by the default operator; prompting does not add one. See [Docker Sandbox](Docker-Sandbox) for sandbox restrictions.

To change the rules, edit `RULESET` in `commands.ts`.

## Who answers an approval

| Where | How |
| --- | --- |
| CLI | Asks `Execute command: "…"? [y/N]`. Ctrl+C cancels the turn. |
| HTTP API | The persistent thread stream emits `approval`; the client calls `resume` and receives `202`. The subscription stays open. See [HTTP API](HTTP-API). |
| Scheduled tasks | Declined automatically, because nobody may be watching. |

An approval left unanswered is declined when the next message arrives on that thread.

## What approval guarantees

- **It's enforced inside the agent graph.** A command that needs approval can't run until a turn is resumed with `true` for its approval id. A client can't skip the check.
- **Each command is approved on its own.** Approving `df -h` doesn't approve anything else.
- **Declined commands aren't retried automatically.** The agent is told to ask you how to proceed. (Re-running after an explicit request is tracked in [#5](https://github.com/himansu9805/wingman-harness/issues/5).)

## Limits to understand

- **The allow list is trusted completely.** Anything matching it runs without asking. Keep it short and read-only.
- **The deny list is a safety net, not a sandbox.** Commands run with your user's permissions. An approved command can do anything you could do.
- **MCP tools aren't covered.** Tools from MCP servers run without Wingman's approval step. Only add servers you trust. Some servers, such as browser automation, are powerful.
- **Prompt injection is possible.** Content the agent reads (web pages, files, command output) can try to steer it. Approval prompts are your check: read each command before approving it.

## Running the server safely

- It binds to `127.0.0.1` only. Don't expose it to a network without real authentication, TLS and per-user access control.
- Use a long random `WINGMAN_API_TOKEN` and keep it out of version control.
- Set `WEB_ORIGIN` to the exact origin of your web client.
- Saved conversations include the output of approved commands. Keep the Postgres database private and back it up like any other personal data.
