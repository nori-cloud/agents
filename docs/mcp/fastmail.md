---
title: Fastmail MCP
description: Connect OpenCode to your Fastmail mail, contacts, and calendar.
---

## Get started with Fastmail MCP

Add the server to your global OpenCode configuration:

```bash
opencode mcp add --global --url https://api.fastmail.com/mcp fastmail
```

This writes the following to `~/.config/opencode/opencode.json`:

```json
{
  "mcp": {
    "servers": {
      "fastmail": {
        "type": "remote",
        "url": "https://api.fastmail.com/mcp"
      }
    }
  }
}
```

Sign in and check the connection:

```bash
opencode mcp auth fastmail
opencode mcp list
```

The Fastmail consent screen offers three access levels: **read-only**, **write**
(update emails, drafts, contacts, and events), and **send**. Choose the lowest
level you need.

## Is there any external references to this documentation?

- [An MCP server for Fastmail](https://www.fastmail.com/blog/an-mcp-server-for-fastmail/) — announcement and access levels.
- [OpenCode MCP servers](https://opencode.ai/docs/mcp-servers/) — configuration options.
