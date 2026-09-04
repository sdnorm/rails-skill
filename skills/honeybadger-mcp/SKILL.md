---
name: honeybadger-mcp
description: |
  Connect Claude Code to Honeybadger through its hosted MCP server so the agent can
  investigate errors, read occurrences and stack traces, run BadgerQL Insights
  queries, and manage alarms without leaving the terminal. Use when setting up a new
  project that reports to Honeybadger, when the user asks to "add Honeybadger MCP",
  "hook Claude up to Honeybadger", or investigate a production error by ID or URL,
  and whenever a `.mcp.json` needs a Honeybadger entry. Also use when the MCP server
  seems connected but returns nothing (usually scope or region). Do NOT use for
  installing the `honeybadger` gem or SDK itself — this is about the agent
  connection, not app-side error reporting.
---

# Honeybadger MCP for new projects

> Source: <https://docs.honeybadger.io/resources/mcp/> (checked 2026-09-04). The
> hosted server is the default; the self-hosted Docker option is documented at the
> end for when a token-based, non-interactive setup is needed.

Honeybadger runs a hosted MCP server. Claude Code connects to it over HTTP, the
first call opens a browser to authorize an account, and the token refreshes
itself. Nothing to install and no API key to store.

## Setup checklist for a new project

1. **Confirm the app reports to Honeybadger.** The MCP server reads the same
   projects the app writes to. If the `honeybadger` gem is not yet configured,
   do that first; this skill only covers the agent side.

2. **Add the server at project scope** so it lands in `.mcp.json` and ships with
   the repo for the whole team:

   ```bash
   claude mcp add --transport http --scope project honeybadger https://mcp.honeybadger.io/mcp
   ```

   EU-region accounts use `https://eu-mcp.honeybadger.io/mcp` instead.

   The resulting `.mcp.json` should look like this and is safe to commit — it
   holds no credentials:

   ```json
   {
     "mcpServers": {
       "honeybadger": {
         "type": "http",
         "url": "https://mcp.honeybadger.io/mcp"
       }
     }
   }
   ```

   If it should only be available to one person rather than the whole repo, use
   `--scope user` (every project on that machine) or omit `--scope` for the
   default local scope (this project, this machine only).

3. **Authorize on first use.** Run `/mcp` in Claude Code, pick `honeybadger`, and
   complete the browser flow. Choose the Honeybadger account to grant and pick
   **read-only** unless the project genuinely needs the agent to create or
   change projects, dashboards, or alarms. Read-only is enough for error
   investigation.

4. **Verify** by asking Claude to list Honeybadger projects. If the list is empty
   or the wrong account appears, re-run `/mcp` and re-authorize; if the server
   shows as connected but every tool errors, check the region URL.

5. **Note it in the project's `CLAUDE.md`** in one line, for example: "Honeybadger
   MCP is configured in `.mcp.json`; use it for error investigation instead of
   asking for stack traces to be pasted."

## What the server exposes

| Area | Tools cover |
|------|-------------|
| Projects | List, create, update, delete; generate reports |
| Errors | Search and filter faults, view occurrences, stack traces, affected users |
| Insights | Run BadgerQL queries against event data |
| Dashboards | Manage Insights dashboards |
| Alarms | Create, update, delete alarms; review alarm history |

Full tool list: <https://mcp.honeybadger.io>.

## Typical workflows

- **Investigate an error:** paste a Honeybadger fault URL or ID and ask for the
  root cause. The agent pulls occurrences, the stack trace, and affected users,
  then correlates with the code in the working tree.
- **Review projects:** "Which projects had the most new faults this week?"
- **Insights chart:** describe the question in plain English and let the agent
  write the BadgerQL and create the chart (needs read-write authorization).

## Access and revocation

- The connection inherits the authorizing user's Honeybadger permissions. The
  agent cannot see projects that user cannot see.
- Revoke at any time from User Settings → API Access, or from the account admin
  panel. Revocation is immediate.
- Because `.mcp.json` holds only the URL, a teammate cloning the repo still has
  to authorize their own account. Nothing is shared through git.

## Self-hosted alternative (Docker, token-based)

Use this only when the browser flow is not an option, for example in a headless
environment. It runs the server locally via stdio and needs a personal auth
token from <https://app.honeybadger.io/users/edit#authentication>. Keep the token
out of the committed `.mcp.json`; put this in a user- or local-scope config or
inject the env var from the shell.

```json
{
  "mcpServers": {
    "honeybadger": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-e", "HONEYBADGER_PERSONAL_AUTH_TOKEN",
        "ghcr.io/honeybadger-io/honeybadger-mcp-server"
      ],
      "env": {
        "HONEYBADGER_PERSONAL_AUTH_TOKEN": "your personal auth token"
      }
    }
  }
}
```

- Defaults to read-only. Set `HONEYBADGER_READ_ONLY=false` in `env` for write access.
- EU region: add `HONEYBADGER_API_URL=https://eu-app.honeybadger.io` to `env`.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Added with default (local) scope, teammates do not get it | Re-add with `--scope project` so it is in `.mcp.json` |
| US URL on an EU account | Use `https://eu-mcp.honeybadger.io/mcp` |
| Granted read-write by habit | Re-authorize read-only unless write is actually needed |
| Personal auth token committed in `.mcp.json` | Move to user/local scope or shell env, rotate the token |
