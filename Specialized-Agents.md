# Specialized agents and task delegation

This page describes the specialized-agent implementation merged in [PR #37](https://github.com/himansu9805/wingman-harness/pull/37), tracking [#36](https://github.com/himansu9805/wingman-harness/issues/36).

> Availability: the six implementation phases are on `main` and remain pre-release. The `refactor/core-modules` extension in PR #38 is documented separately in [Core Modules](Core-Modules).

A coordinator can answer directly or submit one bounded task plan. Specialists work in internal checkpoint threads; their results, approvals and progress belong to the originating conversation. Delegation does not create sidebar conversations or Agenda jobs.

```mermaid
flowchart LR
    Chat[User conversation] --> Coordinator[Coordinator]
    Coordinator --> Plan[Validate task plan]
    Plan --> Queue[Shared worker queue]
    Queue --> Research[Research task]
    Queue --> Compare[Comparison task]
    Research --> Review[Dependent verification]
    Compare --> Review
    Review --> Approval[Human approval when required]
    Approval --> Results[Persisted task results]
    Results --> Coordinator
    Coordinator --> Reply[Reply in the same conversation]
```

## Registered roles and capabilities

`core/agents/configuration.ts` is the trusted application composition point. It registers definitions, shared and private tools, models and the runtime-wide concurrency limit. `CoreRuntime` owns shared models, MCP connections, memory, skills, checkpoints, delegation persistence and shutdown. Worker construction borrows these services rather than opening additional infrastructure pools.

The default roles are:

| Agent | Purpose | Model | Default capabilities |
| --- | --- | --- | --- |
| `default` | Interactive coordinator | Routed | Explicit shared local tools, installed skills, memory and private `delegate_task`; scheduler tools when enabled |
| `analyst` | Analyze supplied information | Powerful | No tools, MCP, skills or memory |
| `operator` | Bounded command tasks | Powerful | Explicit shared `exec_bash_command` grant; no MCP, skills or memory |

Capabilities are opt-in. A globally available tool or MCP profile is not inherited automatically. `useGlobalTools` and `useGlobalMcpServers` select shared capabilities; `tools` and `mcp` select capabilities private to the agent. `skills` and `memory` also control prompt context. Unknown names and inconsistent selections fail validation.

To add a read-only reviewer, register a definition and allow it as a delegation target in `loadAgentConfiguration`:

```ts
const coordinator = createDefaultAgentDefinition(settings.SCHEDULER_ENABLED);
const reviewer = {
  ...analystAgentDefinition,
  id: "reviewer",
  description: "Reviews supplied findings for gaps and unsupported claims",
  instructions: "Review only the supplied task data. Identify uncertainty and unsupported claims.",
};
coordinator.delegation.agents.push("reviewer");

return {
  definitions: [coordinator, analystAgentDefinition, operatorAgentDefinition, reviewer],
  globalTools: createLocalTools(skills),
  models: { fast: fastModel, powerful: strongModel, routingMiddleware: modelRouter },
  delegationConcurrency: 4,
};
```

No coordinator branching code is required. Private tools are supplied through `agentTools[agentId]` and selected by the definition. [MCP Servers](MCP-Servers) describes the equivalent shared/private profile selection.

## Task contract and dependencies

The model's `delegate_task` tool accepts a `tasks` array, including for a single task:

```json
{
  "tasks": [
    {"key":"research","agentId":"analyst","objective":"Analyze the supplied options","context":"Only necessary task data","expectedResult":"Findings and uncertainties","dependsOn":[]},
    {"key":"compare","agentId":"analyst","objective":"Compare the supplied constraints","context":"Only necessary constraints","expectedResult":"Tradeoffs","dependsOn":[]},
    {"key":"verify","agentId":"operator","objective":"Verify the findings with permitted commands","context":"Use the normal command policy","expectedResult":"Verified observations or explicit limitations","dependsOn":["research","compare"]}
  ]
}
```

The harness injects conversation, parent execution, plan, task and tool-call identity. Models cannot choose checkpoint IDs, grant tools or approve commands. The whole plan is checked before reservation: unique task keys, known targets/dependencies, no cycles, bounded inputs and the configured task limit. Call `delegate_task` alone, once per user turn.

Ready tasks run in dependency order. Tool-free workers may run concurrently. A worker with tool, MCP, skill or memory capabilities takes an exclusive runtime permit; this deliberately serializes potential workspace mutations. The queue is FIFO across conversations. Failed prerequisites block their dependants while independent tasks can still finish. Successful prerequisite results are passed as bounded, explicitly labelled data, with truncation flags.

## Limits

| Setting | Default | Scope |
| --- | --- | --- |
| `delegation.maxTasks` | 8 | Tasks in one plan; hard maximum 8 |
| `delegation.maxConcurrency` | 2 | Parallel ready workers in one plan; maximum 4 |
| `AgentConfiguration.delegationConcurrency` | 4 | Simultaneous workers across one runtime; maximum 16 |
| `delegation.maxModelCalls` | 8 | Provider-call attempts per child across approval resumes; maximum 100 |
| `delegation.timeoutMs` | 30000 | Child processing budget across resumes and queue-wait deadline; maximum 120000 |

Only one coordinator level is supported. Delegated agents must use a fixed model and cannot delegate recursively. Worker tool calls are bounded to 32 and persisted result sizes are bounded. Each final task preview contains at most 4000 characters; prerequisite context uses a smaller serialized bound. Truncation is explicit.

Concurrency and exclusive permits are process-local. They are not a distributed cross-replica lock, OS sandbox or filesystem isolation. Continue to use a single scheduler owner per database. Execution isolation is tracked separately in #30.

## Approvals, cancellation and recovery

Workers use the same command validation and approval policy as direct execution. A child pause becomes a parent approval bridge. Public approval IDs are opaque; `execution.agentId`, `execution.taskId` and `execution.toolCallId` identify the owner. Match the internal task ID to the plan snapshot for its task key.

Use the existing GET pending and POST resume endpoints. Submit a boolean answer for every pending ID exactly once. A true answer permits that command; false declines it. A coordinator or another worker cannot approve on the user's behalf. Sequential approval rounds preserve their interrupt positions so an earlier answer cannot authorize a later command.

A plan drains its active wave before exposing approvals. Completed prerequisites do not run again when an approval resumes. Processing/model-call budgets survive pauses; approval idle time does not consume the processing budget.

Postgres stores `delegated_plans` and `delegated_tasks`; child graphs use separate internal checkpoint thread IDs. Atomic claims, owner tokens and leases fence concurrent execution. Completed results are saved before aggregation and reused during replay. A tool-result ledger reuses known results. Ambiguous side effects enter `recovery_required` and are never automatically retried. A failed task is reported rather than silently retried; automatic retry policies and distributed execution are not provided.

A new user message abandons outstanding work. Cancellation intent is persisted before child cleanup so a crash during cleanup cannot dispatch remaining tasks. Thread deletion drains children and deletes their checkpoints and records. Graceful shutdown drains owned work before closing shared resources. After a hard crash, recovery inspects checkpoints after ownership expiry; it does not blindly rerun actions. Parent checkpoint and event-journal writes remain separate transactions, so a hard crash can leave an incomplete parent run.

## Events and client accounting

The existing parent SSE stream carries:

- `delegation`: child lifecycle with plan ID, task key, agent and execution IDs.
- `agent_activity`: a child tool/skill/memory event, scoped by internal `taskId` plus `toolCallId`.
- `delegation_plan`: a complete bounded snapshot of the plan and all task states, including pending/blocked tasks, dependencies, results, approval decisions, per-task usage and timing.
- `run`: inclusive API-run and user-turn timing/token metadata.

Replace a plan snapshot with the next snapshot for its `planId`. Do not add repeated snapshots, task tokens or cached results to the turn total. `run.metadata.turn.usage` already includes coordinator and worker calls; routing-classifier usage is excluded. Missing provider counts remain null/unavailable or partial. Reserved worker attempts without a usage report are explicitly reconciled as missing.

Plan elapsed time is wall-clock time. Child processing durations can overlap and must not be summed to derive plan or turn elapsed time. Timing fields describe `asOf`, not a browser stopwatch. Approval waiting is separate from active processing.

The web chat displays compact task rows that expand to show objectives, prerequisites, recent tool activity, results and accounting. Commands declined by the user are labelled from persisted decisions, not guessed from result text. The CLI prints task transitions and owner-attributed approvals. Neither client creates additional conversations or repeats POSTs on reconnect.

SSE replay uses `Last-Event-ID` and reads only persisted events. Child IDs remain stable across resumes. Browser state retains bounded recent tool activity; snapshots still contain every planned task and its final bounded result. Older events emitted before this feature do not gain reconstructed snapshots.

## Verification and examples

Run `npm run format:check`, `npm run build`, `npm run typecheck`, `npm test` and the isolated Postgres suite described in [Testing](Testing). Deterministic tests cover parallel waves, failure dependencies, exclusive workers, approvals, cancellation intent, replay, recovery, partial usage, UI ownership and parent HTTP accounting. Scheduled entry points use the same orchestration and originating-thread binding.

In Bruno, run Create thread, Events and **Delegate a task plan**. After a pause, run Pending, review every command/owner, then explicitly submit Approve pending batch, Deny pending batch or edited mixed decisions. Refresh Pending for each new round. These are manual live-model smoke tests; automated fixtures provide deterministic coverage. See [HTTP API](HTTP-API) and [Run Metadata](Run-Metadata).


## Core module refactor (PR #38)

[Core Modules](Core-Modules) describes [PR #38](https://github.com/himansu9805/wingman-harness/pull/38): the `refactor/core-modules` layout, agent registration, typed browser capabilities and evidence contracts. Use that branch until it is merged.
