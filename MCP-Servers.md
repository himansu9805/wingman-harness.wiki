# MCP Servers

Wingman can use tools from any [Model Context Protocol](https://modelcontextprotocol.io) server. Their tools appear next to the built-in ones, and the agent can call them like any other tool.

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

Servers are connected at startup and closed on shutdown. If `mcp.config.json` is missing or invalid, Wingman logs a warning and starts without MCP tools.

## Choosing servers

- **MCP tools run without approval.** Wingman's approval step covers only its own shell tool. Add only servers you trust, and prefer ones with limited reach.
- **Each server adds tools to every prompt.** Many tools make it harder for small models to pick the right one. Add what you use.
- **Pin versions** for anything important. `@latest` can change under you.

## The included browser server

The default config adds Chrome DevTools in headless mode, which lets the agent open pages and read them. The system prompt includes browsing rules for small models: read results with `browser_snapshot`, only open links seen on a page, and stop after five pages.
