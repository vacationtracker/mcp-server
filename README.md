<p align="center">
  <img src="./icon-512.png" alt="Vacation Tracker" width="120" height="120">
</p>

# Vacation Tracker MCP server

Manage time off from inside your AI assistant. This is the remote [Model Context Protocol](https://modelcontextprotocol.io) server for **Vacation Tracker**. Check who's off, book, change and approve leave, and look up balances and holidays straight from Claude, ChatGPT, Cursor, or any other MCP client. Every tool follows your role and permissions in Vacation Tracker.

- **Website:** https://vacationtracker.io/integrations/mcp/
- **Docs:** https://vacationtracker.io/developers/mcp/
- **MCP endpoint:** `https://mcp.vacationtracker.io`
- **Transport:** Streamable HTTP
- **Auth:** OAuth (sign in with your Vacation Tracker account on first use)

## Connecting

Point any MCP-compatible client at the endpoint above.

### Claude

**Settings → Connectors → Add custom connector**, using the endpoint URL above. For Claude Code:

```sh
claude mcp add --transport http vacationtracker https://mcp.vacationtracker.io
```

### ChatGPT

**Settings → Connectors → Create**, using the endpoint URL above. For Codex:

```sh
codex mcp add vacationtracker --url https://mcp.vacationtracker.io
```

### Cursor

Add to `~/.cursor/mcp.json`, then enable it in **Settings → MCP**:

```json
{
  "mcpServers": {
    "vacationtracker": {
      "url": "https://mcp.vacationtracker.io"
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "vacationtracker": {
      "serverUrl": "https://mcp.vacationtracker.io"
    }
  }
}
```

### Cline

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

### Gemini CLI

```sh
gemini mcp add --transport http vacationtracker https://mcp.vacationtracker.io
```

Full per-client instructions, including Copilot Studio, Grok and Perplexity, live at [vacationtracker.io/integrations/mcp](https://vacationtracker.io/integrations/mcp/).

## Authentication

On first use the client runs the standard MCP OAuth sign-in against `https://auth.vacationtracker.io`. You log in to Vacation Tracker and approve access on the consent screen. No API keys, no shared secrets. Clients that don't register themselves (for example Gemini Enterprise) can use a client ID and secret created in Vacation Tracker under **Integrations → MCP**. See [Setup](https://vacationtracker.io/developers/mcp/).

Nobody sees or changes more through MCP than they can in the web app, and every change is logged as made "via AI assistant (MCP)".

## Tools

- `get_workspace_info` — departments, locations, leave types and labels
- `find_users` — search people by name, email, department, location or label
- `get_user_details` — a person's profile, work week, balances and quotas
- `get_leaves` — leave and TOIL in a date range, as your wallchart shows them
- `get_holidays` — public holidays per location and year
- `get_workspace_settings` — leave policies, automations, notifications and scheduled reports
- `request_leave` — preview or submit leave or TOIL (write)
- `update_leave` — edit, cancel or delete a leave or TOIL request (write)
- `decide_leave` — approve or deny a request, approvers only (write)
- `manage_user` — profile, location, department, activation, labels, work week, quotas; location admins (write)
- `manage_organization` — departments, locations, work weeks, holidays, labels; location admins (write)
- `manage_leave_setup` — leave types and leave policies per location; location admins (write)
- `manage_automations` — automations, notifications, scheduled reports; location admins (write)
- `give_us_feedback` — send a missing feature or a problem to the Vacation Tracker team

The full, always-current catalogue is at [vacationtracker.io/developers/mcp/tools](https://vacationtracker.io/developers/mcp/tools/).

## Who it's for

Employees, managers and HR admins who already live in an AI assistant and want time off where they work: who's out next week, booking a day off, approving the team's requests. Not in yet another tab.

## About this repository

This repo is the **public listing and manifest** for the Vacation Tracker MCP server (`server.json`, client config, install notes). The server itself runs remotely at `https://mcp.vacationtracker.io`, so there is nothing to build or host here. To use it, just point your client at the endpoint.

## License

[MIT](./LICENSE).
