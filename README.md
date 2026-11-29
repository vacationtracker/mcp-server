<p align="center">
  <img src="./icon-512.png" alt="Vacation Tracker" width="120" height="120">
</p>

# Vacation Tracker MCP server

[![Add to Claude](https://img.shields.io/badge/Claude-Add_to_Claude-D97757?style=flat-square&logo=claude&logoColor=white)](https://claude.ai/directory/vacationtracker) [![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=vacationtracker&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.vacationtracker.io%22%7D) [![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en-US/install-mcp?name=vacationtracker&config=eyJ1cmwiOiJodHRwczovL21jcC52YWNhdGlvbnRyYWNrZXIuaW8ifQ==)

Manage time off from inside your AI assistant. This is the remote [Model Context Protocol](https://modelcontextprotocol.io) server for **Vacation Tracker**. Check who's off, book, change and approve leave, and look up balances and holidays straight from Claude, ChatGPT, Copilot, Cursor, or any other MCP client. Every tool follows your role and permissions in Vacation Tracker.

- **Website:** https://vacationtracker.io/integrations/mcp/
- **Docs:** https://vacationtracker.io/developers/mcp/
- **Video:** https://www.youtube.com/watch?v=g6Qx2ChMRp0
- **MCP endpoint:** `https://mcp.vacationtracker.io`
- **Transport:** Streamable HTTP
- **Auth:** OAuth (sign in with your Vacation Tracker account on first use)
- **Availability:** all paid Vacation Tracker plans

## See it in action

Not ready to connect? Watch [how to set it up](https://www.youtube.com/watch?v=g6Qx2ChMRp0): under three minutes, from adding the URL to your first question.

[![An AI assistant building a Gantt chart of the team's Q2 time off from Vacation Tracker](https://vacationtracker.io/static/img/mcp/hub/mcp-video-poster.webp)](https://www.youtube.com/watch?v=g6Qx2ChMRp0)

<p align="center"><a href="https://www.youtube.com/watch?v=g6Qx2ChMRp0">▶ Watch the setup video (2:42)</a></p>

## What you can ask

Your AI only gets the tools your role allows.

**Employees**

- "Book me next Friday off as PTO, and tell me how many PTO days I'll have left."
- "Cancel my PTO on Aug 28 and move it to Sept 4 instead."
- "Who's out on my team next week, and is anyone off on the same days as me?"
- "Which week in July can I take off with the fewest people out on my team?"

**Approvers**

- "Show my team's pending requests, flag any that overlap with someone else's leave, and approve the rest."
- "Forecast December capacity for each department from approved and pending leave, and flag the weeks below 60%."
- "Find 2 days in May when at least half of the marketing team isn't on leave, avoiding public holidays."

**Admins**

- "Move Ana to the London location and the Engineering department."
- "Add a Montreal location with Quebec public holidays and a Monday to Friday work week."
- "Send managers a who's-out report every Monday at 9 AM."

## Connecting

Point any MCP-compatible client at the endpoint above. Most clients need nothing else: you sign in to Vacation Tracker the first time you use it.

### Claude

**One click:** open [Vacation Tracker in the Claude directory](https://claude.ai/directory/vacationtracker), connect it, and sign in. Works on Claude.ai, Claude Desktop and mobile.

**Or as a custom connector:** **Settings → Connectors → Add custom connector**, using the endpoint URL above. On Team and Enterprise plans, an Owner adds custom connectors for the organization first.

**Claude Code:**

```sh
claude mcp add --transport http vacationtracker https://mcp.vacationtracker.io
```

### ChatGPT

**Settings → MCP servers → Add server**. Name it Vacation Tracker, choose **Streamable HTTP** as the transport, enter the endpoint URL above, save, then select **Restart**. Select **Authenticate** next to the server and approve access. Type `/mcp` in the composer to see the tools.

Full access, including booking and approving time off, needs ChatGPT Business, Enterprise or Edu. ChatGPT Pro connects read-only.

### Codex

```sh
codex mcp add vacationtracker --url https://mcp.vacationtracker.io
codex mcp login vacationtracker
```

### GitHub Copilot in VS Code

Use the **Install in VS Code** button above, or add to `.vscode/mcp.json` (or your user `mcp.json`), then reload the window:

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

The tools appear in the tools picker in agent mode.

### GitHub Copilot CLI

```sh
copilot mcp add --transport http vacationtracker https://mcp.vacationtracker.io
```

Restart `copilot` and run `/mcp` to sign in.

### Microsoft Copilot Studio

Open your agent → **Tools → New tool → Model Context Protocol**. Server URL: the endpoint above. Authentication: **OAuth 2.0**, type **Dynamic discovery**. Select **Create** and sign in. Publish the agent to Microsoft Teams if you want people to use it there.

### Cursor

Use the **Add to Cursor** button above, or add to `~/.cursor/mcp.json`, then enable it in **Settings → MCP**:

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

### Gemini

**Gemini CLI:**

```sh
gemini mcp add --transport http vacationtracker https://mcp.vacationtracker.io
```

**Gemini Enterprise** needs a client ID and secret (see [Authentication](#authentication)). Add a custom MCP server with the endpoint URL above, enter the values Vacation Tracker shows you, and turn PKCE on.

### Grok

Go to [grok.com/connectors](https://grok.com/connectors), click **Add a custom connector**, add the endpoint URL above and click **Add MCP**. Then sign in.

### Perplexity

**Plugins → Add custom → Add MCP connector → Remote**. Paste the endpoint URL above. Under **Advanced**, set Authentication to **OAuth** and Transport to **Streamable HTTP**. Select **Add** and sign in. Needs Perplexity Pro, Max or Enterprise.

### Any other MCP client

Add a remote (Streamable HTTP) server with the endpoint URL above. The client finds the sign-in on its own.

Full per-client instructions live at [vacationtracker.io/developers/mcp/setup](https://vacationtracker.io/developers/mcp/setup/).

## Authentication

On first use the client runs the standard MCP OAuth sign-in against `https://auth.vacationtracker.io`. You log in to Vacation Tracker and approve access on the consent screen. No API keys, no shared secrets.

Some tools don't register themselves and ask for a **client ID and secret** instead: Gemini Enterprise, Copilot Studio with Manual authentication, or any client without Dynamic Client Registration. Create one in Vacation Tracker under **Integrations → MCP**:

- **Personal client:** anyone can create one; only you can sign in through it.
- **Company client:** admins only; everyone in your company signs in through it as themselves.

Vacation Tracker then shows the authorization URL, token URL, client ID, secret and scopes to enter in your tool. See [Client ID and secret](https://vacationtracker.io/developers/mcp/setup/).

## Permissions

You grant access per scope on the consent screen, and your Vacation Tracker role always sets the limit. Nobody sees or changes more through MCP than they can in the web app.

| Scope | Allows | Usable by |
| --- | --- | --- |
| `mcp:workspace:read` | Departments, locations, leave types, labels, holidays, policies, automations | Everyone |
| `mcp:users:read` | People's profiles, labels, balances and quotas | Everyone |
| `mcp:leaves:read` | Leave and TOIL, as your wallchart shows them | Everyone |
| `mcp:leaves:write` | Request, edit, cancel, approve and deny leave and TOIL | Everyone (approving needs Approver) |
| `mcp:users:write` | Update users' profiles, departments, locations, work weeks, quotas | Location admins and Admins |
| `mcp:workspace:write` | Change departments, locations, holidays, leave types, policies, automations | Location admins and Admins |

- Tools above your role are not listed at all.
- `request_leave` shows a preview first; nothing is sent until you confirm.
- Every change is logged in Vacation Tracker as made "via AI assistant (MCP)".
- Connected with read access only? The write tools ask for the extra permission when you first use them.

Full details: [Scopes](https://vacationtracker.io/developers/mcp/scopes/).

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

## Troubleshooting

- **Can't connect:** check the URL is `https://mcp.vacationtracker.io`. The older `https://mcp.vacationtracker.io/mcp` still works. Opening the URL in a browser shows the docs, not the server. Behind a company proxy, allow `mcp.vacationtracker.io` and `auth.vacationtracker.io`.
- **Your company blocks custom connectors:** on Claude Team/Enterprise, ChatGPT Business/Enterprise, Cursor Enterprise and others, an admin adds or allows the server first.
- **Connected, but no tools appear:** with a client ID and secret, the scopes field was probably left empty. Enter the scopes, then disconnect and connect again.
- **Write tools fail after connecting:** you granted read access only. Disconnect and reconnect, and approve the write permissions.
- **"Paid plan required":** MCP is on all paid Vacation Tracker plans.

More: [Troubleshooting](https://vacationtracker.io/developers/mcp/troubleshooting/).

## Support and feedback

- Missing a feature or hit a bug? Ask your assistant to send it: the `give_us_feedback` tool puts it in front of the team that builds these tools.
- Email [developers@vacationtracker.io](mailto:developers@vacationtracker.io).

## Who it's for

Employees, managers and HR admins who already live in an AI assistant and want time off where they work: who's out next week, booking a day off, approving the team's requests. Not in yet another tab.

## About this repository

This repo is the **public listing and manifest** for the Vacation Tracker MCP server (`server.json`, client config, install notes). The server itself runs remotely at `https://mcp.vacationtracker.io`, so there is nothing to build or host here. To use it, just point your client at the endpoint.

## License

[MIT](./LICENSE).
