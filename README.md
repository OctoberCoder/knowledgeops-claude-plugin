# KnowledgeOps Plugin

A [Claude](https://claude.ai) plugin for managing Git-native knowledge bases for production RAG. Search, write, sync, and review changes across version-controlled KBs — works with Claude Cowork and Claude Code.

## Installation

### Cowork

Install from [claude.com/plugins](https://claude.com/plugins/) or add this repo as a marketplace source.

### Claude Code

```bash
claude plugin marketplace add OctoberCoder/knowledgeops-claude-plugin
claude plugin install knowledgeops
```

## Setup

1. **Configure your KB** — Set `kbPath` in `settings.local.json` for a local repo, or `cloud.apiKey` + `cloud.kbId` for the Cloud Tier.
2. **Connect to MCP** — The plugin auto-detects which transport to use based on your settings.
3. **Start using it** — Skills fire automatically when relevant. Slash commands available via `/knowledgeops:search`, `/knowledgeops:add`, `/knowledgeops:status`.

## What You Can Do

| Skill | How to trigger |
|-------|---------------|
| Search KB | "search the KB for deployment process" |
| Add document | "save this as engineering/api-design.md" |
| Update document | "update the roadmap doc with Q3 plans" |
| Review history | "what changed in the KB?" |
| Create KB | "start a new KB for my project" |
| Sync KB | "sync the KB to Azure AI Search" |

## MCP Integrations

See [CONNECTORS.md](./CONNECTORS.md) for supported tools and connection details.

## License

Apache 2.0
