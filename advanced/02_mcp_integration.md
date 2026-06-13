# Level 3: Advanced - 02. MCP Integration

## What is MCP?
**Model Context Protocol (MCP)** is an open standard that allows AI agents to connect to external data sources and tools. It's like giving geminiCLI a "plugin" system that works across different AI providers.

## The Power of MCP
With MCP, geminiCLI can interact with:
- **Google Search**: Find the latest documentation.
- **Slack/Discord**: Read and send messages.
- **GitHub/GitLab**: Manage issues and PRs.
- **Local Databases**: Query SQL/NoSQL directly.
- **Custom APIs**: Connect to your company's internal tools.

## Configuring MCP Servers

### Adding a Server
You can add a server by specifying its command. Many are available via `npx`:
```bash
gemini mcp add google-search "npx -y @modelcontextprotocol/server-google-search"
```

### Listing Servers
Check which servers are configured and their status:
```bash
gemini mcp list
```

### Removing/Disabling
- `gemini mcp remove <name>`
- `gemini mcp disable <name>` (Keeps the config but stops the server)

## Security
MCP servers run as separate processes. geminiCLI communicates with them via standard input/output (stdio). This provides a layer of isolation, but you should only add servers from trusted sources.

## Refreshing Servers
If an MCP server crashes or you update its configuration, use `/mcp reload` inside the REPL to restart all active servers.
