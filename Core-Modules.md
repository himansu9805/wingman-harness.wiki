# Core modules and agent extensions

> Availability: this implementation is on `refactor/core-modules` in [PR #38](https://github.com/himansu9805/wingman-harness/pull/38), pending merge into main. The earlier specialized-agent implementation from PR #37 is on main.

## Responsibilities

```text
packages/core/src/
  agents/               role definitions, modules, registry and graph construction
    builtins/            coordinator, analyst, operator and browser modules
  capabilities/          shared local tools; grants remain explicit
  conversations/         turns, approvals, history and tool previews
  delegation/            plans, workers, budgets, accounting and evidence contracts
    storage/             durable-store interface and Postgres implementation
  integrations/          protocol and infrastructure adapters
    browser/             typed browser operations and execution-owned sessions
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
  delegatedBy: ["default"],
  execution: { timeoutMs: 30000, maxModelCalls: 8 },
});
```

Import `reviewerModule` and add it to the returned module list in `agents/builtins/index.ts`. No changes to worker execution, coordinator dispatch, runtime construction or shutdown are needed. `defineAgent` defaults to a fixed powerful model with no tools, MCP, skills or memory. Capability selection remains explicit.

For an existing shared MCP profile, set `capabilities.useGlobalMcpServers: [{ serverId: "search", tools: ["search"] }]`. A private profile belongs under `agents.reviewer.mcpServers` in `mcp.config.json` and is selected using `capabilities.mcp`. Grants use original server tool names. The coordinator cannot delegate to a role unless the module's `delegatedBy` or the coordinator's explicit target list authorizes it.

A module that needs application-owned private tools can supply `tools`, select their names in `capabilities.tools`, and optionally implement `prepare` and `resources`. `prepare` discovers external capabilities before graph execution. The runtime releases execution resources on terminal completion, cancellation or deletion, retains them through approval pauses, and drains them before closing MCP connections at shutdown. Cleanup failures remain errors and retain the browser provider's ownership record for a retry; they are not silently treated as successful cleanup.

The coordinator's delegation limits are ceilings. A specialist's optional `execution` budget can be smaller, and cannot exceed those ceilings. The browser has a 120-second/12-call budget; analyst and operator roles have 30-second/8-call budgets.

## Browser integration

The browser module exposes only `browser_open({ url })`, `browser_snapshot({ selector?, depth? })` and `browser_close({})`. Their strict schemas exclude session identity, domain-policy changes, restoration settings and arbitrary CLI arguments. The trusted provider binds a stable session ID to the agent ID and worker checkpoint ID. Different tasks have separate sessions; approval resumes reuse the same task identity.

`mcp.config.json` launches `agent-browser mcp --config ./agent-browser.json`. Stdio working directories are resolved relative to the MCP config file, so CLI and server startup resolve the same trusted browser file. There is no shared fixed `wingman-browser` session and no configurable argument blocklist.

The configured browser currently has general navigation access. A domain allowlist, if required, belongs in the trusted `agent-browser.json`; include the required subdomains and asset hosts. Model tool arguments cannot alter that policy. Browser session separation is not OS isolation.

Normal completion, errors, cancellation, deletion and runtime shutdown trigger scoped cleanup. After a hard process crash, the provider can derive the same task session on resume; agent-browser's configured idle timeout bounds orphan browser lifetime. Cross-process ownership and immediate crash cleanup are not provided by this process-local resource manager.

## MCP responses and partial evidence

MCP tool responses are validated using the official SDK result schema. An `isError` response becomes a correlated error ToolMessage that the model can inspect. Transport/protocol exceptions remain exceptions; the execution ledger prevents automatically replaying a call of uncertain outcome. The adapter covers text, image, audio, resource links, embedded resources, structured content and original protocol artifacts. It does not parse exception strings to infer outcomes.

Plan results and snapshots carry `observations` separately from `output`: recent bounded tool-response previews, tool identity, success/error status and the requested URL where known. A requested URL is not a claim that a redirect destination or page contents were verified. Only known returned responses appear; uncertain calls do not become evidence. A stopped task has no fabricated final answer. Successful prerequisite results remain the only inputs that unblock dependent tasks.

## Verification

- `npm test`: service-free module, worker, approval, protocol and client tests.
- `npm run test:browser`: opt-in integration test requiring `agent-browser` and its installed browser; uses a local fixture to test session separation, explicit errors and scoped cleanup without a model.
- `npm run test:postgres`: persistence and recovery tests using `TEST_POSTGRES_CONNECTION_STRING` and isolated schemas.
- `npm run build`, `npm run typecheck`, `npm run format:check`: workspace checks.

References: [MCP tool results and errors](https://modelcontextprotocol.io/specification/2025-11-25/server/tools), [agent-browser sessions](https://agent-browser.dev/sessions), [agent-browser configuration](https://agent-browser.dev/configuration).
