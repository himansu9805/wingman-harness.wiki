# MCP Servers

MCP profiles are a shared or agent-owned catalogue. Registering a server never grants every role its tools; each agent explicitly selects permitted profiles and original tool names. See [Specialized Agents](Specialized-Agents).

## OpenSERP research profile

The repository uses the official `@openserp/mcp` package, pinned to `0.1.12` in the core workspace and lockfile. Install workspace dependencies at the repository root with `npm install`. Your self-hosted OpenSERP API must already be running; the harness does not start or modify its Docker container.

`mcp.config.json` in `WINGMAN_HOME` contains:

```json
{
  "mcpServers": {
    "openserp": {
      "transport": "stdio",
      "command": "npx",
      "args": ["--no-install", "openserp-mcp", "--stdio"],
      "env": {
        "OPENSERP_BACKEND": "oss",
        "OPENSERP_BASE_URL": "http://127.0.0.1:7000"
      }
    }
  },
  "agents": {}
}
```

Change `OPENSERP_BASE_URL` in this trusted profile if the API runs elsewhere. `--no-install` uses the installed, locked package rather than downloading a new version at runtime. Stdio working directories resolve beside the configuration file, so server and CLI startup use the same profile. Self-hosted OSS mode needs no cloud API key.

The researcher opts into only:

```ts
useGlobalMcpServers: [{
  serverId: "openserp",
  tools: ["any_search", "extract", "batch_extract", "list_engines"],
}]
```

`any_search` uses a preferred-engine order with provider fallback. `extract` reads one page and `batch_extract` reads multiple pages; search snippets are leads rather than full reports. `list_engines` reports health. Other advertised MCP tools, including the separate engine-specific `search`, are not granted. The orchestrator and analyst have no OpenSERP grant.

There is no agent-browser adapter or browser session configuration. The existing MCP manager owns lazy connection discovery, tool names, correlation, protocol validation and shutdown. See [Research and Analysis](Research-and-Analysis) for the request budgets and workflow.

## Other shared and private servers

A shared profile lives in `mcpServers` and is selected with `capabilities.useGlobalMcpServers`. A private profile lives in `agents[agentId].mcpServers` and is selected with `capabilities.mcp`. Each selection is `{serverId, tools}`, with original server tool names; `tools: "all"` explicitly grants every discovered tool on that profile. Empty selections grant nothing.

Models see `mcp__global__<server>__<tool>` or `mcp__agent__<agent>__<server>__<tool>`. Models cannot create profiles or widen grants. Global connections are shared by the runtime; private profiles are scoped to their owning role.

MCP calls are not covered by Wingman's shell-command approval flow. Configure trusted servers and narrow grants. An MCP `isError` response becomes a correlated tool error; transport exceptions remain uncertain execution and are not automatically replayed. Missing configuration yields an empty catalogue; malformed profiles, unavailable selections or discovery failures fail explicitly.

References: [OpenSERP](https://github.com/karust/openserp), [official MCP server](https://github.com/openserpapi/mcp), [MCP tools](https://modelcontextprotocol.io/specification/2025-11-25/server/tools).
