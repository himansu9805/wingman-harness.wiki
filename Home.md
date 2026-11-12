# Wingman Harness

Wingman is a self-hosted AI agent harness. It gives a tool-calling agent a shell (with human approval), on-demand skills, MCP servers, long-term graph memory and scheduled tasks, and you can use it from a terminal or over a streaming HTTP API.

The [README](https://github.com/himansu9805/wingman-harness#readme) covers the quick start. This wiki goes deeper.

## Start here

- **[Getting Started](Getting-Started):** a complete setup, from models and Postgres to your first conversation.
- **[Configuration](Configuration):** every setting, with example setups.

## Using Wingman

- **[HTTP API](HTTP-API):** endpoints, stream events, errors and the approval round trip.
- **[Command Approval and Security](Command-Approval-and-Security):** how shell commands are checked, and how to run Wingman safely.
- **[Scheduled Tasks](Scheduled-Tasks):** reminders and recurring jobs.
- **[OpenShell Sandbox](OpenShell-Sandbox):** isolated command execution and gateway setup.

## Extending Wingman

- **[Specialized Agents](Specialized-Agents):** scoped roles, task plans, approvals, limits and replayable progress.

- **[Writing Skills](Writing-Skills):** teach the agent new kinds of tasks with Markdown.
- **[MCP Servers](MCP-Servers):** add tools from any Model Context Protocol server.
- **[Memory](Memory):** how long-term memory is stored and how to inspect it.

## Under the hood

- **[Model Routing](Model-Routing):** route probabilities, confidence and classifier errors.
- **[Testing](Testing):** automated suites, focused commands and Postgres integration.
- **[Architecture](Architecture):** packages, the agent loop, routing, and how turns pause and resume.
- **[Development](Development):** working on the code, the build setup and the contribution flow.
- **[Troubleshooting](Troubleshooting):** fixes for problems we've run into.
- **[Roadmap](Roadmap):** what's planned next.

Detailed documentation lives in this wiki during pre-release development. A detailed repository `docs/` directory is planned for v1.0.0.

- **[Research and Analysis](Research-and-Analysis):** orchestrator planning, OpenSERP source gathering, bounded searches and evidence-based interpretation.
