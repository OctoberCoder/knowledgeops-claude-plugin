# Connectors

This plugin works standalone with local markdown files, and gets supercharged when you connect your infrastructure.

## Cloud Mode

| Connector | Purpose | Configuration |
|-----------|---------|---------------|
| **KnowledgeOps Cloud** | MCP endpoint for all KB operations | `cloud.apiKey` + `cloud.kbId` in settings |
| **Azure AI Search** | Search index (connected via Cloud Tier) | Configured in Cloud Tier dashboard |

## Local Mode

| Tool | Purpose | How to connect |
|------|---------|----------------|
| **Local MCP Server** | Run MCP via local CLI | `kbPath` in settings pointing to cloned KB repo |
| **Git** | Version control for your KB | Already included — every write creates a commit |

## Requirements

### Cloud Mode
- A KnowledgeOps Cloud account
- An API key (generate from Cloud Tier dashboard)
- A configured knowledge base

### Local Mode
- Node.js >= 20
- `@knowledgeops/cli` installed (`npm install -g @knowledgeops/cli`)
- A cloned KB repository
