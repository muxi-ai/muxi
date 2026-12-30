# Formation Examples

Complete, working MUXI formation examples. Copy, customize, and deploy.

## Quick Start

Each example includes:
- Complete `formation.afs`
- README with setup instructions
- `secrets` template
- Testing commands
- Customization tips

## Examples

### [01. Simple Chatbot](01-simple-chatbot/)
**Difficulty:** Beginner | **Time:** 2 minutes

The simplest MUXI formation - one agent, no tools, no memory.

**Perfect for:**
- Learning MUXI basics
- Testing setup
- Building a foundation

```bash
cp -r examples/01-simple-chatbot my-bot
cd my-bot
muxi secrets setup
muxi up
```

---

### [02. Customer Support](02-customer-support/)
**Difficulty:** Intermediate | **Time:** 5 minutes

Support bot with memory and knowledge base.

**Features:**
- ✅ Remembers conversations
- ✅ Company knowledge base (FAQs, policies)
- ✅ Empathetic soul
- ✅ Clarifies ambiguous questions

**Perfect for:**
- Customer service
- Internal helpdesk
- FAQ automation

```bash
cp -r examples/02-customer-support my-support
cd my-support
# Add your docs to knowledge/
muxi secrets setup
muxi up
```

---

### [03. Research Assistant](03-research-assistant/)
**Difficulty:** Intermediate | **Time:** 10 minutes

AI researcher with web search and file access.

**Features:**
- ✅ Web search (Brave API)
- ✅ File system access
- ✅ Creates PDF reports
- ✅ Tool chaining

**Perfect for:**
- Market research
- Competitive analysis
- Information gathering

**Requirements:**
- Brave Search API key (free tier)

```bash
cp -r examples/03-research-assistant my-researcher
cd my-researcher
npm install -g @modelcontextprotocol/server-brave-search
npm install -g @modelcontextprotocol/server-filesystem
muxi secrets setup
muxi up
```

---

### [04. Code Reviewer](04-code-reviewer/)
**Difficulty:** Advanced | **Time:** 15 minutes

Automated code reviewer integrated with GitHub.

**Features:**
- ✅ Reviews pull requests automatically
- ✅ Checks security, performance, quality
- ✅ Posts comments on GitHub
- ✅ Creates issues for critical problems

**Perfect for:**
- Open source projects
- Team code quality
- Automated reviews

**Requirements:**
- GitHub Personal Access Token
- Public MUXI server (for webhooks)

```bash
cp -r examples/04-code-reviewer my-reviewer
cd my-reviewer
npm install -g @modelcontextprotocol/server-github
muxi secrets setup
muxi deploy production  # Needs public URL
```

---

### [05. Multi-Agent Team](05-multi-agent-team/)
**Difficulty:** Advanced | **Time:** 10 minutes

Team of specialized agents with automatic coordination.

**Features:**
- ✅ Researcher, Analyst, Writer agents
- ✅ Automatic workflow decomposition
- ✅ Parallel task execution
- ✅ Agent-to-agent collaboration

**Perfect for:**
- Complex tasks requiring multiple skills
- Business intelligence
- Content creation at scale

```bash
cp -r examples/05-multi-agent-team my-team
cd my-team
npm install -g @modelcontextprotocol/server-brave-search
muxi secrets setup
muxi up
```

---

### [06. Floo Deployer](06-floo-deployer/)
**Difficulty:** Advanced | **Time:** 10 minutes

Agent that builds and runs production web apps on Floo through its remote MCP server.

**Features:**
- ✅ Remote MCP, nothing to install locally
- ✅ Hosting, Postgres, auth, scheduled jobs, and storage
- ✅ Bearer auth from MUXI secrets

**Perfect for:**
- Shipping internal tools from a chat request
- Prototypes that need a real database and a live URL
- Automating deploys and app operations

**Requirements:**
- Floo API key

```bash
cp -r examples/06-floo-deployer my-deployer
cd my-deployer
muxi secrets setup
muxi up
```


## Example Comparison

| Example | Agents | Tools | Memory | Knowledge | Difficulty |
|---------|--------|-------|--------|-----------|------------|
| Simple Chatbot | 1 | 0 | ❌ | ❌ | ⭐ |
| Customer Support | 1 | 0 | ✅ | ✅ | ⭐⭐ |
| Research Assistant | 1 | 2 | ✅ | ❌ | ⭐⭐ |
| Code Reviewer | 1 | 1 | ✅ | ❌ | ⭐⭐⭐ |
| Multi-Agent Team | 3 | 2 | ✅ | ❌ | ⭐⭐⭐ |
| Floo Deployer | 1 | 1 | ✅ | ❌ | ⭐⭐⭐ |

## Learning Path

**Recommended order:**

1. **Start:** Simple Chatbot → Understand MUXI basics
2. **Add Memory:** Customer Support → Conversations persist
3. **Add Tools:** Research Assistant → Give agents capabilities
4. **Integration:** Code Reviewer → External systems (GitHub)
5. **Advanced:** Multi-Agent Team → Orchestration and workflows
6. **Deploy:** Floo Deployer → Ship apps to production (Floo)

## Testing Examples

All examples include test commands. General pattern:

```bash
# Start formation
muxi up

# Test with curl
curl -X POST http://localhost:7890/draft/FORMATION_ID/v1/chat \
  -H "Content-Type: application/json" \
  -H "X-Muxi-Client-Key: YOUR_CLIENT_KEY" \
  -H "X-Muxi-User-Id: user_123" \
  -d '{"message": "Your test message"}'
```

## Customization

Each example is a starting point. Common customizations:

### Change LLM
```yaml
llm:
  models:
    - text: "openai/gpt-4-turbo"  # Faster, cheaper
    # or
    - text: "openai/gpt-4o"       # Best reasoning
    # or
    - text: "anthropic/claude-3-opus"
```

### Add Tools

Create `mcp/postgres.afs`:
```yaml
schema: "1.0.0"
id: postgres
type: command
command: npx
args: ["-y", "@modelcontextprotocol/server-postgres"]
auth:
  type: env
  DATABASE_URL: "${{ secrets.DATABASE_URL }}"
```

### Adjust Memory
```yaml
memory:
  buffer:
    size: 100  # More messages
```

### Change Soul
```yaml
overlord:
  soul: |
    You are a friendly, casual assistant.
    Use conversational language and be approachable.
```

## Deploy to Production

All examples can be deployed:

```bash
# 1. Create profile
muxi profiles add production \
  --server https://muxi.yourcompany.com:7890 \
  --key-id $KEY_ID \
  --secret $SECRET

# 2. Deploy
muxi deploy production

# 3. Test
curl https://muxi.yourcompany.com:7890/formations/my-formation/v1/chat \
  -H "Authorization: Bearer $MUXI_API_KEY" \
  -d '{"message": "..."}'
```

## Next Steps

After trying examples:

- **[Formation Reference](../reference/formation-schema.md)** - Complete YAML spec
- **[Add Tools Guide](../guides/add-mcp-tools.md)** - Integrate more capabilities
- **[Add Memory Guide](../guides/add-memory.md)** - Persistence options
- **[Deploy Guide](../guides/deploy-to-production.md)** - Production deployment
- **[Multi-Agent Guide](../guides/build-multi-agent-systems.md)** - Build teams

## Contributing Examples

Have a great formation example? Share it!

1. Fork the [`muxi-ai/muxi`](https://github.com/muxi-ai/muxi) repo
2. Add your example to `docs/examples/`
3. Follow the format (README, formation.afs, secrets)
4. Submit a pull request

## Troubleshooting

See [Troubleshooting Guide](../guides/troubleshooting.md) for common issues.

**Quick fixes:**
```bash
# Installation
curl -fsSL https://muxi.org/install | bash

# Server not running
muxi-server start

# Secrets missing
muxi secrets setup

# Check logs
muxi logs formation-name
```

## Get Help

- **Docs:** https://docs.muxi.org
- **Community:** https://muxi.org/go/community
- **Issues:** https://github.com/muxi-ai/muxi/issues
