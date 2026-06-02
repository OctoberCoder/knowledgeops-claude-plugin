---
name: search-kb
description: Search and retrieve information from your KnowledgeOps knowledge base. Trigger with "search the KB for [topic]", "what does the KB say about [topic]", "find [topic] in knowledge base", or "ask the knowledge base about [topic]".
---

# Search Knowledge Base

Search your KnowledgeOps-managed knowledge base and get answers with citations.

## How It Works

This skill works with or without an MCP connection to the KnowledgeOps server.

**With MCP connected:** Uses `kb_search` and `kb_read` MCP tools against the configured KB.
**Without MCP:** Searches markdown files in the local `kbPath` directory directly.

## Execution Flow

### Step 1: Parse the Question

```
User: "what does the KB say about our deployment process?"
→ Query: "deployment process"
→ Parse user intent: factual lookup
```

### Step 2: Search the KB

**If MCP is connected:**

1. Call `kb_search` with the query and limit=5
2. For each result, call `kb_read` with the path for full content
3. Collect all relevant chunks

**If no MCP (local files):**

1. Walk `{kbPath}/sources/` for `.md` files
2. Read each file, split by headings
3. Score chunks by keyword overlap with the query
4. Return top matches

### Step 3: Synthesize Answer

Combine results into a coherent answer with citations:

```markdown
Our deployment process uses GitHub Actions to deploy to Vercel
with automatic rollbacks on failure.

### Sources
- `sources/engineering/deployment.md` → CI/CD Pipeline
- `sources/operations/runbook.md` → Deploy Process

### Confidence
High — found explicit documentation covering this topic.
```

## Output Format

```markdown
## Answer
[2-4 sentence summary with key findings]

### Details
- [Finding 1] — [citation]
- [Finding 2] — [citation]
- [Finding 3] — [citation]

### Sources
- `{path}` → {heading}
- `{path}` → {heading}

---

*Retrieved from KnowledgeOps KB ({source}). Results from latest commit on `{branch}`.*
```

## Related Skills

- **add-document** — Add new docs to the KB
- **update-document** — Update existing docs
