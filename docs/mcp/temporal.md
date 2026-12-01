---
title: Temporal MCP
description: Connect OpenCode to the Temporal documentation MCP server.
---

## Get started with Temporal MCP

Add the server to your global OpenCode configuration:

```bash
opencode mcp add --global --url https://temporal.mcp.kapa.ai temporal-mcp
```

This writes the following to `~/.config/opencode/opencode.json`:

```json
{
  "mcp": {
    "servers": {
      "temporal-mcp": {
        "type": "remote",
        "url": "https://temporal.mcp.kapa.ai"
      }
    }
  }
}
```

Sign in and check the connection:

```bash
opencode mcp auth temporal-mcp
opencode mcp list
```

## Is there any external references to this documentation?

- [Temporal MCP notes](https://github.com/nori-cloud/knowledge-base/blob/main/content/docs/scratchpad/temporal/mcp/overview.md) — signing in from a remote devbox and troubleshooting.
- [OpenCode MCP servers](https://opencode.ai/docs/mcp-servers/) — configuration options.
