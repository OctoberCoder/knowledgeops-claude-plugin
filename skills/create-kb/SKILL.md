---
name: create-kb
description: Initialize a new KnowledgeOps knowledge base repository. Trigger with "start a new KB for [project]", "create a knowledge base", "initialize a KB", or "set up a new knowledge base for [topic]".
---

# Create Knowledge Base

Initialize a new git repository as a KnowledgeOps-managed knowledge base.

## Workflow

### Step 1: Gather Requirements

Ask the user:
1. "What project or topic is this KB for?"
2. "Where should I create it? (directory path)"
3. "Which search provider? (azure-ai-search, openai, or local-only)"

### Step 2: Initialize

```bash
mkdir -p {target-dir}
cd {target-dir}
git init
npx @knowledgeops/cli init
```

### Step 3: Configure Provider

If using Azure AI Search:

```bash
npx @knowledgeops/cli configure \
  --provider azure-ai-search \
  --search-endpoint {endpoint} \
  --api-key {key} \
  --index-name {name}
```

### Step 4: Create Structure

```markdown
{target-dir}/
├── sources/          # Your markdown docs go here
├── knowledgeops.yaml # KB configuration
└── .knowledgeops/    # Internal state (do not edit)
```

### Step 5: Confirm

```markdown
✅ Knowledge base created at `/path/to/project-kb`

**Next steps:**
1. `/knowledgeops:add` to add your first document
2. `/knowledgeops:status` to check provider connection
3. Run `cd /path/to/project-kb && git push` to back up to GitHub
```

## Related Skills

- **add-document** — Add initial content
- **manage-sync** — Sync to provider
