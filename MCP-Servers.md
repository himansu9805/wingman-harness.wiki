# MCP Servers

Wingman can use tools from any [Model Context Protocol](https://modelcontextprotocol.io) server. On the specialized-agent branch (PR #37), profiles form a catalogue; each agent explicitly selects the server tools it can use. See [Specialized Agents](Specialized-Agents).

## Configuration

Servers are listed in `mcp.config.json` (in `WINGMAN_HOME`, the repository root by default):

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--no-usage-statistics",
        "--slim",
        "--headless"
      ]
    }
  }
}
```

Each entry under `mcpServers` is passed to [`@langchain/mcp-adapters`](https://www.npmjs.com/package/@langchain/mcp-adapters)' `MultiServerMCPClient`. A local server is started with `command` and `args`; see the adapter's documentation for remote servers and other options.

On that branch, selected profiles connect lazily and are closed by the shared runtime. Missing configuration yields an empty catalogue; malformed profiles or discovery failures fail explicitly. Global clients are shared, while private profiles are owned by their agent ID.

## Choosing servers

- **MCP tools run without approval.** Wingman's approval step covers only its own shell tool. Add only servers you trust, and prefer ones with limited reach.
- **Select tools per agent.** `useGlobalMcpServers: [{serverId: "profile-id", tools: ["original_tool_name"]}]` opts into shared tools. `mcp` selects private profiles from `agents[agentId].mcpServers`. An empty list grants nothing; `tools: "all"` is an explicit grant of every discovered tool on that profile.
- **Pin versions** for anything important. `@latest` can change under you.

## The included browser server

The repository config includes a Chrome DevTools profile in headless mode. On the specialized-agent branch, it is available for opt-in selection and is not automatically granted to any agent. The system prompt includes browsing rules for small models: read results with `browser_snapshot`, only open links seen on a page, and stop after five pages.

## Scoped profile example (PR #37)

```json
{
  "mcpServers": {"shared-search": {"command": "your-installed-search-server", "args": []}},
  "agents": {"reviewer": {"mcpServers": {"private-review": {"command": "your-installed-review-server", "args": []}}}}
}
```

These are configuration placeholders, not installation commands. Select shared profiles with `capabilities.useGlobalMcpServers` and private ones with `capabilities.mcp`, using `{serverId, tools}` grants. Names exposed to models are namespaced as `mcp__global__<server>__<tool>` or `mcp__agent__<agent>__<server>__<tool>`. Task input cannot add profiles or expand grants.


## Core module refactor (PR #38)

[Core Modules](Core-Modules) describes [PR #38](https://github.com/himansu9805/wingman-harness/pull/38): the `refactor/core-modules` layout, agent registration, typed browser capabilities and evidence contracts. Use that branch until it is merged.
