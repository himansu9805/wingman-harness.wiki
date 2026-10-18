# Roadmap

Planned work is tracked in [GitHub issues](https://github.com/himansu9805/wingman-harness/issues). The next milestone is **[v0.1: Web UI](https://github.com/himansu9805/wingman-harness/milestone/1)**.

## Done

- Human approval for shell commands, using LangGraph interrupts
- Monorepo with a shared core package
- NestJS API streaming turns as Server-Sent Events
- Durable conversations and approvals in Postgres
- CI and a protected `main` branch

## v0.1: Web UI

| Issue | Summary |
| --- | --- |
| [#2](https://github.com/himansu9805/wingman-harness/issues/2) | Thread list and history endpoints |
| [#3](https://github.com/himansu9805/wingman-harness/issues/3) | Return 401 for a missing or invalid token |
| [#4](https://github.com/himansu9805/wingman-harness/issues/4) | Stream `tool_result` events with tool output |
| [#6](https://github.com/himansu9805/wingman-harness/issues/6) | `dev:server` rebuilds core on changes |
| [#8](https://github.com/himansu9805/wingman-harness/issues/8) | React web app |

## Later

| Issue | Summary |
| --- | --- |
| [#5](https://github.com/himansu9805/wingman-harness/issues/5) | Allow re-running a declined command when asked |
| [#7](https://github.com/himansu9805/wingman-harness/issues/7) | Per-thread event stream, with the scheduler in the server |
| [#9](https://github.com/himansu9805/wingman-harness/issues/9) | Investigate router classifier confidence |
| [#10](https://github.com/himansu9805/wingman-harness/issues/10) | Automated tests |

Want to help? Issues labelled [`good first issue`](https://github.com/himansu9805/wingman-harness/labels/good%20first%20issue) are a good place to start.
