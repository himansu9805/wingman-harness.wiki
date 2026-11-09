# Research and Analysis

Implementation: [orchestrated research PR](https://github.com/himansu9805/wingman-harness/pull/39). Until that PR merges, use branch `feat/orchestrated-research`. Configuration and behavior below describe that change; [MCP Servers](MCP-Servers) contains the self-hosted setup.

## Responsibilities

The orchestrator owns the user request: choose a direct answer or a bounded task plan, select registered specialists, state objectives and dependencies, and synthesize their results. It has memory, skill and optional scheduling capabilities, but no browser, web-search or shell access.

The researcher gathers external information using explicitly selected OpenSERP tools. It returns source titles, direct URLs, observed publication/event dates, supported facts and excerpts, disagreements and missing evidence. The analyst interprets supplied evidence without external tools. The operator handles bounded command tasks with normal human approvals.

```mermaid
flowchart LR
    User[User query] --> Orchestrator[Orchestrator]
    Orchestrator --> Plan[Explicit task plan]
    Plan --> Researcher[Researcher]
    Researcher --> Search[OpenSERP search]
    Search --> Read[Extract source pages]
    Read --> Evidence[Source brief and gaps]
    Evidence --> Analyst[Analyst when planned]
    Analyst --> Orchestrator
    Evidence --> Orchestrator
    Plan --> Operator[Operator when needed]
    Operator --> Approval[Command approval]
    Approval --> Orchestrator
    Orchestrator --> Reply[Grounded reply]
```

For information gathering alone, one researcher task is sufficient. For research plus interpretation, the orchestrator explicitly plans an analyst with `dependsOn` pointing to the researcher key. Nothing inserts an analyst automatically. The planner validates targets, dependencies, cycles and limits before starting work. Prompts guide agent selection; they do not guarantee an optimal live-model decision.

## Search efficiently

The researcher checks engine health once and selects healthy engines for fallback-aware `any_search`. It inspects an initial focused result set before expanding queries, extracts discovered sources before further searching, and targets specific evidence gaps. Prefer a batch extraction when several pages need reading. Do not repeatedly fetch the same material, invent URLs, treat snippets as full reports, or infer dates absent from the source.

HTTP 429 can mean an upstream search engine blocked a request. A completed MCP call can still contain an error or empty result. Engine fallback can try multiple upstream engines inside a single MCP request; the harness does not equate a successful tool response with verified facts.

## Enforced resource policy

| Policy | Researcher value | Scope |
| --- | --- | --- |
| `execution.timeoutMs` | 120000 | Processing time per delegated task across resumes |
| `execution.maxModelCalls` | 24 | Model-call attempts, bounded by the parent's ceiling |
| `execution.toolCallLimits.mcp__global__openserp__any_search` | 8 | Search attempts per delegated task |
| `execution.toolCallLimits.mcp__global__openserp__list_engines` | 1 | Engine-health checks per delegated task |
| Durable tool records | 32 | All tool requests, including rejected requests |

Limits are role configuration, not hardcoded search-specific execution branches. Tool-call limits use exact exposed names and are checked against selected tools when a graph is built. Failed dispatched attempts consume the allowance. Atomic reservations prevent a parallel batch from exceeding dispatch limits. Excess requests receive persisted error results stating they were not dispatched; these are not uncertain network actions.

Before each model call, the worker derives remaining allowances from its durable ledger and removes exhausted tools from the offered schemas. Extraction remains available after search is exhausted. There is no forced final model call or hidden research/finalization time split. Replaying a known result does not dispatch it again; rebuilding middleware does not reset allowances. Configuration changes follow existing fingerprint/recovery checks. These are per-task MCP limits, not plan-wide limits or a count of individual upstream HTTP requests.

## Incomplete research

If research times out or fails, dependent analysis remains blocked. The orchestrator reports supported observations and missing evidence; it cannot take over web or shell work. Unknown tool outcomes remain uncertain, with automatic replay disabled. Existing checkpoints and tool ledgers retain known responses, but bounded activity previews are not a complete evidence archive or automated verification system. Prerequisite summaries and tool output can be truncated, with explicit markers.

The current root agent ID is `orchestrator`, replacing the pre-release `default` ID. Historical records keep their original identities. Restart the CLI/server after changing roles or MCP configuration and submit a new query; interrupted or uncertain work is not automatically retried.

## Verify the integration

From the repository root:

```bash
npm run test:research
```

This starts the installed official MCP process against a local fixture API. It verifies tool grants, fallback-aware search, single/batch extraction, truncation and error propagation without public searches, paid models or the user's Docker database. Service-free tests separately cover parallel quota enforcement, failed-attempt accounting, replay, research-to-analysis dependencies and timeout reporting.
