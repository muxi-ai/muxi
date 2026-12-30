# Floo Deployer

## An agent that builds and runs production web apps on Floo, connected through Floo's remote MCP server.

**Difficulty:** Advanced
**Time to setup:** 10 minutes

## What It Does

- Creates and deploys web apps on Floo from a chat request
- Provisions managed Postgres, auth, scheduled jobs, and file storage
- Manages secrets and reads logs through the same MCP tools
- Reports the live URL and what changed after every deploy

## Features

- ✅ **Remote MCP**: No local MCP server to install, Floo hosts it at `https://api.getfloo.com/mcp`
- ✅ **Full platform**: Hosting, Postgres, sign-in, cron, and storage in one tool set
- ✅ **Bearer auth**: Your Floo API key is sent from MUXI secrets, never hardcoded

## Prerequisites

- MUXI Server running
- OpenAI API key
- Floo API key (see the [Floo MCP guide](https://getfloo.com/docs/guides/mcp))

## Setup

### 1. Copy Example

```bash
cp -r examples/06-floo-deployer my-deployer
cd my-deployer
```

### 2. Set Secrets

```bash
muxi secrets setup
# You'll need:
# - OPENAI_API_KEY
# - FLOO_KEY (your Floo API key)
```

### 3. Run

```bash
muxi up
```

No MCP server install step is needed: `mcp/floo.afs` points at Floo's hosted
Streamable HTTP endpoint.

## Test It

```bash
curl -X POST http://localhost:7890/draft/floo-deployer/v1/chat \
  -H "Content-Type: application/json" \
  -H "X-Muxi-Client-Key: YOUR_CLIENT_KEY" \
  -H "X-Muxi-User-Id: user_123" \
  -d '{"message": "Build me a small inventory tracker with a Postgres database and deploy it."}'
```

## Configuration Highlights

### Floo MCP

`mcp/floo.afs`:

```yaml
schema: "1.0.0"
id: floo
description: "Floo - build and run production web apps with your agent: hosting, Postgres, auth, scheduled jobs and storage, managed through MCP"
type: http
endpoint: "https://api.getfloo.com/mcp"
timeout_seconds: 120
auth:
  type: bearer
token: "${{ secrets.FLOO_KEY }}"
```

### Deployer Instructions

`agents/deployer.afs` tells the agent to check what exists before creating
anything, ship the smallest working version first, confirm before destructive
changes, and report the live URL after every deploy.

## Customization

### Scope the Tool Surface

Floo exposes its full platform tool set. To limit what this formation can do,
add a `tools.allow` / `tools.deny` filter to `mcp/floo.afs` (see
[Tools & MCP](../../concepts/tools-and-mcp.md)).

### Change the Agent's Guardrails

Edit `system_message` in `agents/deployer.afs`, for example to require
approval before every production deploy.

## Common Issues

### "Unauthorized" from the Floo MCP server

Check that `FLOO_KEY` is set and current:

```bash
muxi secrets setup
```

### Agent cannot see Floo tools

Confirm `floo` is listed under `mcp.servers` in `formation.afs` and check logs:

```bash
muxi logs floo-deployer
```

## Next Steps

- [Code Reviewer](../04-code-reviewer/) - Pair deploys with automated review
- [Multi-Agent Team](../05-multi-agent-team/) - Add specialist agents
- [Add Tools Guide](../../guides/add-mcp-tools.md) - Integrate more capabilities
- [Floo MCP guide](https://getfloo.com/docs/guides/mcp) - Floo tools and auth
