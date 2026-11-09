# Core modules and agent extensions

The domain layout was introduced in merged [PR #38](https://github.com/himansu9805/wingman-harness/pull/38). Current role and research behavior is tracked in [the orchestrated research PR](https://github.com/himansu9805/wingman-harness/pull/39).

## Responsibilities

```text
packages/core/src/
  agents/               role definitions, modules, registry and graph construction
    builtins/            orchestrator, analyst, operator and researcher modules
  capabilities/          shared local tools; grants remain explicit
  conversations/         turns, approvals, history and tool previews
  delegation/            plans, workers, budgets, accounting and evidence contracts
    storage/             durable-store interface and Postgres implementation
  integrations/          protocol and infrastructure adapters
    mcp/                 connection ownership and protocol response conversion
    models/              provider models and routing
    postgres/            checkpoint adapter
  runtime/               composition, dependencies and lifecycle
  telemetry/             model usage contracts and aggregation
  memory/                graph-memory implementation
  skills/                installed skill catalogue
  scheduler/             schedules and delivery
```

The root `index.ts`, `turns.ts` and `tasks.ts` remain the public package entry points. Internal imports point directly to their owning modules; there are no forwarding files under the old `src/core` paths. Settings remain a root configuration entry so source and bundled builds retain the same default Wingman home.

## Add an agent

Create a module, for example `agents/builtins/reviewer.ts`:

```ts
import { defineAgent } from "../module";

export const reviewerModule = defineAgent({
  id: "reviewer",
  description: "Reviews supplied findings for missing evidence",
  instructions: "Review the supplied findings. Identify unsupported claims and uncertainties.",
  delegatedBy: ["orchestrator"],
  execution: { timeoutMs: 30000, maxModelCalls: 8 },
});
```

Import `reviewerModule` and add it to the returned module list in `agents/builtins/index.ts`. No changes to worker execution, orchestrator dispatch, runtime construction or shutdown are needed. `defineAgent` defaults to a fixed powerful model with no tools, MCP, skills or memory. Capability selection remains explicit.

For an existing shared MCP profile, set `capabilities.useGlobalMcpServers: [{ serverId: "search", tools: ["search"] }]`. A private profile belongs under `agents.reviewer.mcpServers` in `mcp.config.json` and is selected using `capabilities.mcp`. Grants use original server tool names. The orchestrator cannot delegate to a role unless the module's `delegatedBy` or the orchestrator's explicit target list authorizes it.

A module that needs application-owned private tools can supply `tools`, select their names in `capabilities.tools`, and optionally implement `prepare` and `resources`. `prepare` discovers external capabilities before graph execution. The runtime releases execution resources on terminal completion, cancellation or deletion, retains them through approval pauses, and drains them before closing MCP connections at shutdown. Cleanup failures remain errors rather than being silently treated as successful cleanup.

The orchestrator's delegation limits are ceilings. A specialist's optional `execution` budget can be smaller, and cannot exceed those ceilings. The orchestrator permits delegated work up to 120 seconds and 24 model calls. The researcher selects a 120-second/24-call budget; analyst and operator roles retain their explicit 30-second/8-call limits. OpenSERP operations are tool calls within the researcher execution budget, not a separate reasoning agent.

## Built-in roles

The orchestrator explicitly lists `analyst`, `operator` and `researcher` in its delegation targets. A module's `delegatedBy` declares additional authorized callers; assembly adds missing targets without duplicating explicit ones. New modules need one registration in `agents/builtins/index.ts`, not dispatcher-specific branches.

[Research and Analysis](Research-and-Analysis) describes role responsibilities, OpenSERP tool grants, per-tool budgets and failure behavior. [MCP Servers](MCP-Servers) documents connection configuration. [Testing](Testing) lists the verification commands.
