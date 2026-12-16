# Connecting a client

Endpoint: `https://www.occavia.com/api/mcp` (Streamable HTTP, no auth).

## Claude (web, Desktop, mobile)
Open the connector in the Claude directory: https://claude.ai/directory/connectors/occavia-wedding-planner → **Connect**.
Or: Settings → Connectors → Add custom connector → paste the endpoint.

## Claude Code
```bash
claude mcp add --transport http occavia-wedding-planner https://www.occavia.com/api/mcp
```

## Cursor (`~/.cursor/mcp.json`) / Windsurf
```json
{ "mcpServers": { "occavia-wedding-planner": { "url": "https://www.occavia.com/api/mcp" } } }
```

## VS Code (`.vscode/mcp.json`)
```json
{ "servers": { "occavia-wedding-planner": { "type": "http", "url": "https://www.occavia.com/api/mcp" } } }
```

## Any other MCP client
Add a remote (Streamable HTTP) server with the endpoint above. No headers or keys are needed.

Interactive widgets (seating floor plan, result cards) appear in clients that support MCP Apps. Other clients get the same results as text.
