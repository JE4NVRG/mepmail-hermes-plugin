---
name: mepmail-connect
description: Connect, verify or re-authorize the MepMail MCP server in Hermes. Use when a MepMail tool is missing, returns an authorization error, or the user asks to set up MepMail.
---

# Connect MepMail

MepMail exposes a remote MCP server with OAuth at `https://api.mepmail.dev/mcp`.

## 1. Check what already exists

```bash
hermes mcp list
```

If `mepmail` is listed and authenticated, test it before changing anything:

```bash
hermes mcp test mepmail
```

## 2. Add it

```bash
hermes mcp add mepmail --url https://api.mepmail.dev/mcp --auth oauth
```

Then add `trust: untrusted` under `mcp_servers.mepmail` in `~/.hermes/config.yaml` so Hermes asks for
approval before every MCP tool call (sending, broadcasts, webhooks, API keys and any data change):

```yaml
mcp_servers:
  mepmail:
    trust: untrusted
```

Hermes prints an authorize URL, opens the browser when it can, and waits for the callback on a local
loopback port. The token is cached at `~/.hermes/mcp-tokens/mepmail.json` with 0o600 permissions.

## 3. Verify

```bash
hermes mcp test mepmail
```

Then list the mailboxes through the tools this server exposes (`mailbox_list_accounts` or the
equivalent for your client). An empty list means the OAuth grant has no mailbox; fix it in the
consent screen rather than guessing.

## 4. Re-authorize

```bash
hermes mcp login mepmail
```

## Rules

- Never ask the user to paste an API key into chat, config or this skill.
- Never write the token anywhere; the cache is the only store.
- If the server advertises a different authorization server than `https://mepmail.dev`, stop and
  report it. That is what token-hijack protection is for.
- Grant only the scopes the task needs; `mail:send` is a real capability.
- Keep `trust: untrusted` on `mcp_servers.mepmail`; never switch it to `full` to skip approvals.
