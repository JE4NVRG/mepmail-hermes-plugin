# MepMail for Hermes

MepMail is an email platform for people and agents: mailboxes on your own domains, an API, and a
remote MCP server with OAuth. This plugin teaches Hermes to connect and use it. It ships no code,
no credentials and no background process.

## What you get

- **Mailboxes on your own domains** (person or agent mailboxes), with `read`, `draft` and `send` scopes.
- **Agent-ready MCP**: `https://api.mepmail.dev/mcp`, OAuth 2.1 with per-scope consent.
- **Operations the agent can run**: list mailboxes, read threads, save drafts, send what you approved,
  inspect domains and DNS, manage templates, webhooks, audience and broadcasts (per granted scope).

## Connect (one command)

```bash
hermes mcp add mepmail --url https://api.mepmail.dev/mcp --auth oauth
```

Then set the server to ask for approval before any tool call by adding `trust: untrusted` under
`mcp_servers.mepmail` in `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  mepmail:
    trust: untrusted
```

Hermes discovers the authorization server (`https://mepmail.dev`), opens the consent page and caches
the token at `~/.hermes/mcp-tokens/mepmail.json`. No API key pasted into config.

Then verify:

```bash
hermes mcp test mepmail
```

## Scopes

`mail:read`, `mail:draft`, `mail:send`, `mailboxes:read`, `mailboxes:write`, `domains:read`,
`domains:write`, `templates:read`, `templates:write`, `webhooks:write`, `audience:read`,
`audience:write`, `broadcasts:read`, `broadcasts:write`, `emails:read`, `emails:send`,
`api-keys:write`, `offline_access`. Grant the minimum your work needs.

## Skills in this plugin

| Skill | Use |
|---|---|
| `mepmail-connect` | connect, verify, re-authorize, choose scopes |
| `mepmail-inbox` | read and triage threads, save drafts, never send unasked |
| `mepmail-send` | send an approved message, confirm delivery, report the message id |

## Safety

Sending is a real external action, and the server can also change data (webhooks, broadcasts,
domains, templates, API keys). The documented setup sets `trust: untrusted` on `mcp_servers.mepmail`,
so Hermes asks for approval before every MCP tool call instead of trusting the server's tools
automatically. The agent drafts by default and sends only when you asked for that exact message.
Credentials stay in the OAuth token cache; this package never stores them.

Built by JE4NDEV. Product: https://mepmail.dev
