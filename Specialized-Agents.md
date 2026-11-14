# Specialized agents and task delegation

This page describes trusted roles, durable delegation and recovery. The orchestrator/researcher update is tracked in [the implementation PR](https://github.com/himansu9805/wingman-harness/pull/39).

An orchestrator can answer directly or submit one bounded task plan. Specialists work in internal checkpoint threads; their results, approvals and progress belong to the originating conversation. Delegation does not create sidebar conversations or Agenda jobs.

```mermaid
flowchart LR
    Chat[User conversation] --> Orchestrator[Orchestrator]
    Orchestrator --> Plan[Validate task plan]
    Plan --> Queue[Shared worker queue]
    Queue --> Research[Research task]
    Queue --> Compare[Comparison task]
    Research --> Review[Dependent verification]
    Compare --> Review
    Review --> Approval[Human approval when required]
    Approval --> Results[Persisted task results]
    Results --> Orchestrator
    Orchestrator --> Reply[Reply in the same conversation]
```

## Registered roles and capabilities

`packages/core/src/runtime/configuration.ts` is the trusted application composition point. It registers definitions, shared and private tools, models and the runtime-wide concurrency limit. `CoreRuntime` owns shared models, MCP connections, memory, skills, checkpoints, delegation persistence and shutdown. Worker construction borrows these services rather than opening additional infrastructure pools.

The default roles are:

| Agent | Purpose | Model | Default capabilities |
| --- | --- | --- | --- |
| `orchestrator` | Plan requests and synthesize specialist results | Routed | Explicit memory and skill tools, private `delegate_task`; scheduling tools when enabled; no shell or web access |
| `researcher` | Gather sourced information and evidence gaps | Powerful | OpenSERP `any_search`, `extract`, `batch_extract`, `list_engines`; no shell or memory |
| `analyst` | Interpret supplied information | Powerful | No tools, MCP, skills or memory |
| `coder` | Implement, debug and test code in the sandbox | Powerful | Shared `exec_bash_command` grant under normal approvals; no MCP, skills or memory |

The coder runs approved shell scripts in the conversation sandbox, including heredocs and redirection. It inspects, implements and tests code using its explicitly granted shell tool, and reports verified paths and results. Sandbox files are not host workspace files; no host workspace is mounted by default.

Capabilities are opt-in. A globally available tool or MCP profile is not inherited automatically. `useGlobalTools` and `useGlobalMcpServers` select shared capabilities; `tools` and `mcp` select capabilities private to the agent. `skills` and `memory` also control prompt context. Unknown names and inconsistent selections fail validation.

Create a role with `defineAgent`, declare its explicit capabilities and `delegatedBy: ["orchestrator"]`, then register it in `agents/builtins/index.ts`. See [Core Modules](Core-Modules) for the complete example. The orchestrator explicitly lists its built-in targets: `analyst`, `coder` and `researcher`. Module assembly deduplicates those targets and adds authorized extension roles.

Research and interpretation use an explicit researcher task followed by an analyst task with `dependsOn: ["research"]`. A request for collected facts can use the researcher alone; the runtime does not append an analyst automatically. The orchestrator checks statuses and evidence before replying. Failed research blocks dependent analysis, and the orchestrator has no web or shell tool with which to repeat the work itself.

## Task contract and dependencies

The model's `delegate_task` tool accepts a `tasks` array, including for a single task:

```json
{
  "tasks": [
    {"key":"research","agentId":"researcher","objective":"Gather reliable source evidence for the user question","context":"Preserve the user's scope and requested dates","expectedResult":"Cited facts, observed dates and evidence gaps","dependsOn":[]},
    {"key":"analysis","agentId":"analyst","objective":"Analyze the supplied research evidence","context":"Distinguish observations from interpretation","expectedResult":"Supported findings, limitations and citations","dependsOn":["research"]}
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
| Orchestrator `delegation.maxModelCalls` | 24 | Provider-call attempts per child across approval resumes; maximum 100 |
| Orchestrator `delegation.timeoutMs` | 120000 | Child processing budget across resumes and queue-wait deadline; maximum 120000 |

Only one orchestrator level is supported. Delegated agents must use a fixed model and cannot delegate recursively. Researcher execution is limited to 120 seconds and 24 model calls; analyst selects 30 seconds and 8 model calls, and coder selects 120 seconds and 8 model calls, always bounded by the parent ceiling. Worker tool records are bounded to 32 and persisted result sizes are bounded. `execution.toolCallLimits` adds per-tool attempt limits; the researcher dispatches at most eight search requests and one engine-health check per task, with exhausted tools removed while extraction remains available. See [Research and Analysis](Research-and-Analysis). Each final task preview contains at most 4000 characters; prerequisite context uses a smaller serialized bound. Truncation is explicit.

Concurrency and exclusive permits are process-local. They are not a distributed cross-replica lock, OS sandbox or filesystem isolation. Continue to use a single scheduler owner per database. Built-in command execution uses the conversation Docker sandbox; other capabilities, including host-side MCP processes, are outside it.

## Approvals, cancellation and recovery

Workers use the same command validation and approval policy as direct execution. A child pause becomes a parent approval bridge. Public approval IDs are opaque; `execution.agentId`, `execution.taskId` and `execution.toolCallId` identify the owner. Match the internal task ID to the plan snapshot for its task key.

Use the existing GET pending and POST resume endpoints. Submit a boolean answer for every pending ID exactly once. A true answer permits that command; false declines it. An orchestrator or another worker cannot approve on the user's behalf. Sequential approval rounds preserve their interrupt positions so an earlier answer cannot authorize a later command.

A plan drains its active wave before exposing approvals. Completed prerequisites do not run again when an approval resumes. Processing/model-call budgets survive pauses; approval idle time does not consume the processing budget.

Postgres stores `delegated_plans` and `delegated_tasks`; child graphs use separate internal checkpoint thread IDs. Atomic claims, owner tokens and leases fence concurrent execution. Completed results are saved before aggregation and reused during replay. A tool-result ledger reuses known results. Ambiguous side effects enter `recovery_required` and are never automatically retried. A failed task is reported rather than silently retried; automatic retry policies and distributed execution are not provided.

A new user message abandons outstanding work. Cancellation intent is persisted before child cleanup so a crash during cleanup cannot dispatch remaining tasks. Thread deletion drains children and deletes their checkpoints and records. Graceful shutdown drains owned work before closing shared resources. After a hard crash, recovery inspects checkpoints after ownership expiry; it does not blindly rerun actions. Parent checkpoint and event-journal writes remain separate transactions, so a hard crash can leave an incomplete parent run.

## Events and client accounting

The parent conversation WebSocket stream carries:

- `delegation`: child lifecycle with plan ID, task key, agent and execution IDs.
- `agent_activity`: a child tool/skill/memory event, scoped by internal `taskId` plus `toolCallId`.
- `delegation_plan`: a complete bounded snapshot of the plan and all task states, including pending/blocked tasks, dependencies, results, approval decisions, per-task usage and timing.
- `run`: inclusive API-run and user-turn timing/token metadata.

Replace a plan snapshot with the next snapshot for its `planId`. Do not add repeated snapshots, task tokens or cached results to the turn total. `run.metadata.turn.usage` already includes orchestrator and worker calls; routing-classifier usage is excluded. Missing provider counts remain null/unavailable or partial. Reserved worker attempts without a usage report are explicitly reconciled as missing.

Plan elapsed time is wall-clock time. Child processing durations can overlap and must not be summed to derive plan or turn elapsed time. Timing fields describe `asOf`, not a browser stopwatch. Approval waiting is separate from active processing.

The web chat displays compact task rows that expand to show objectives, prerequisites, recent tool activity, results and accounting. Commands declined by the user are labelled from persisted decisions, not guessed from result text. The CLI prints task transitions and owner-attributed approvals. Neither client creates additional conversations or repeats POSTs on reconnect.

WebSocket replay uses the `after=<thread-id>:<sequence>` query parameter and reads only persisted events. Child IDs remain stable across resumes. Browser state retains bounded recent tool activity; snapshots still contain every planned task and its final bounded result. Older events emitted before this feature do not gain reconstructed snapshots.

## Verification and examples

Run `npm run format:check`, `npm run build`, `npm run typecheck`, `npm test` and the isolated Postgres suite described in [Testing](Testing). Deterministic tests cover parallel waves, failure dependencies, exclusive workers, approvals, cancellation intent, replay, recovery, partial usage, UI ownership and parent HTTP accounting. Scheduled entry points use the same orchestration and originating-thread binding.

In Bruno, run Create thread, Events and **Delegate a task plan**. After a pause, run Pending, review every command/owner, then explicitly submit Approve pending batch, Deny pending batch or edited mixed decisions. Refresh Pending for each new round. These are manual live-model smoke tests; automated fixtures provide deterministic coverage. See [HTTP API](HTTP-API) and [Run Metadata](Run-Metadata).


## Core module refactor (PR #38)

[Core Modules](Core-Modules) describes the domain layout and modular agent registration introduced in merged [PR #38](https://github.com/himansu9805/wingman-harness/pull/38). [Research and Analysis](Research-and-Analysis) covers the orchestrator, OpenSERP and research budgets.
