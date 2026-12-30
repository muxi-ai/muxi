---
title: Formations
description: Define complete AI systems in YAML
---

# Formations

## Define complete AI systems in YAML

A formation is everything your AI needs: agents, tools, memory, knowledge, and workflows - all in one portable package.

<!-- TODO: Add diagram/illustration -->
<!-- [Image placeholder: Visual of formation components] -->


## What's in a Formation?

```
my-formation/
├── formation.afs      # Main configuration
├── agents/            # Agent definitions (listed in formation manifest)
├── mcp/               # Tool configurations (listed in formation manifest)
├── sops/              # Standard procedures (auto-discovered)
├── triggers/          # Webhook templates (auto-discovered)
├── knowledge/         # RAG sources
├── secrets.enc        # Encrypted credentials
└── secrets.example    # Template for required secrets
```

## Basic Formation

The simplest formation that works:

```yaml
# formation.afs
schema: "1.0.0"
id: my-assistant
name: My Assistant

llm:
  models:
    - text: "openai/gpt-5.4"
  api_keys:
    openai: "${{ secrets.OPENAI_API_KEY }}"

agents:
  - assistant
```

> [!TIP]
> File extension `.afs` stands for **Agent Formation Schema**. You can also use `.afs` or `.yml`.


## Formation Components

:::: cols=2

(agents.md)[[card]]
#### Agents
AI agents with roles and capabilities. Define specialists like researchers, writers, or support staff.
[[/card]]

(tools.md)[[card]]
#### Tools (MCP)
Give agents superpowers - web search, file access, databases, and any MCP server.
[[/card]]

(memory.md)[[card]]
#### Memory
Layered, scoped, event-sourced memory with provenance, ingestion, lifecycle controls, and derived intelligence.
[[/card]]

(knowledge.md)[[card]]
#### Knowledge
RAG from your documents - PDFs, markdown, and more.
[[/card]]

(triggers.md)[[card]]
#### Triggers
Webhooks that invoke your agents from external systems.
[[/card]]

(sops.md)[[card]]
#### SOPs
Standard operating procedures for consistent workflows.
[[/card]]

::::

## Create Your First Formation

[[steps]]

[[step Generate the structure]]

```bash
muxi new formation my-assistant
cd my-assistant
```
[[/step]]

[[step Configure your secrets]]

```bash
muxi secrets setup
```

Enter API keys when prompted.
[[/step]]

[[step Run locally]]

```bash
muxi up
```
[[/step]]

[[step Deploy to server]]

```bash
muxi deploy
```
[[/step]]

[[/steps]]

## Quick Reference

| Section | Purpose | Required |
|---------|---------|----------|
| `schema` | Schema version | Yes |
| `id` | Unique identifier | Yes |
| `llm` | Language model config | Yes |
| `agents` | Agent definitions | Yes (at least one) |
| `memory` | Memory configuration | No |
| `mcps` | MCP tool integrations | No |
| `triggers` | Webhook triggers | No |
| `knowledge` | RAG sources | No |

## Minimal Example

The simplest multi-agent formation:

```yaml
# formation.afs
schema: "1.0.0"
id: research-assistant
description: AI research and writing team

llm:
  models:
    - text: "openai/gpt-5.4"
  api_keys:
    openai: "${{ secrets.OPENAI_API_KEY }}"

agents:
  - researcher
  - writer
```

```yaml
# agents/researcher.afs
schema: "1.0.0"
id: researcher
name: Researcher
description: Research topics with web search

system_message: |
  You are a research specialist.
  Your job is to gather accurate information...
```

```yaml
# agents/writer.afs
schema: "1.0.0"
id: writer
name: Writer
description: Creates content

system_message: |
  You are a content writer.
  Your job is to create clear, engaging content...
```

> [!TIP]
> This minimal example works! MUXI provides sensible defaults for memory, workflows, and more. Add configuration as needed.

## Next Steps

[+] [Full Schema Guide](schema-guide.md) - Complete configuration reference with all options
[+] [Agents](../concepts/agents-and-orchestration.md) - Configure AI agents
[+] [Tools](../concepts/tools-and-mcp.md) - Add MCP integrations
[+] [Examples](examples.md) - Real-world formations
