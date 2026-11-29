# Installing the Vacation Tracker MCP server

This is a **remote** MCP server. There is no package to install and nothing to run locally — you only need to register the endpoint with an MCP client.

- **Endpoint:** `https://mcp.vacationtracker.io`
- **Transport:** Streamable HTTP
- **Auth:** OAuth on first use (sign in with a Vacation Tracker account). No API key.

## Register the server

Pick the block for the client you are configuring.

**Claude (CLI):**

```sh
claude mcp add --transport http vacationtracker https://mcp.vacationtracker.io
```

**Cursor** — `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "vacationtracker": {
      "url": "https://mcp.vacationtracker.io"
    }
  }
}
```

**Windsurf** — `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "vacationtracker": {
      "serverUrl": "https://mcp.vacationtracker.io"
    }
  }
}
```

**Cline** — MCP settings:

```json
{
  "mcpServers": {
    "vacationtracker": {
      "type": "streamableHttp",
      "url": "https://mcp.vacationtracker.io"
    }
  }
}
```

**GitHub Copilot in VS Code** — `.vscode/mcp.json`:

```json
{
  "servers": {
    "vacationtracker": {
      "type": "http",
      "url": "https://mcp.vacationtracker.io"
    }
  }
}
```

**Codex:**

```sh
codex mcp add vacationtracker --url https://mcp.vacationtracker.io
codex mcp login vacationtracker
```

After registering, trigger any tool (e.g. `get_workspace_info`) to start the OAuth sign-in. Clients that can't register themselves can use a client ID and secret created in Vacation Tracker under **Integrations → MCP**.

Full docs: https://vacationtracker.io/developers/mcp/
