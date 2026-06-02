---
name: add-document
description: Write a new document to your KnowledgeOps KB and commit it. Trigger with "add this to the KB", "save [content] as a KB doc", "create a document in the knowledge base", or "write [topic] to the KB".
---

# Add Document

Write a new markdown document to your KnowledgeOps knowledge base, committed via git.

## How It Works

**With MCP connected:** Uses `kb_write` MCP tool.
**Without MCP:** Writes file to `{kbPath}/sources/` and runs `git add + git commit`.

## Workflow

### Step 1: Determine Document Path

```
User: "save the API design doc as engineering/api-design.md"
→ Path: engineering/api-design.md

User: "add notes about our Q2 priorities"
→ Prompt: "What path should I save this under?"
```

### Step 2: Validate Path

- Path must be under `sources/`
- Must end in `.md`
- Check `kb_list` or local files to avoid collisions
- If exists, suggest `update-document` instead

### Step 3: Write Content

Accept content from:
- User's message body
- Pasted text
- Previous conversation context
- File upload

Format as markdown with:
- Title as H1
- Frontmatter with `tags` if user provides them
- Proper heading hierarchy

### Step 4: Write and Confirm

Show a preview, then write:

**With MCP:** `kb_write(path, content, message)` → returns SHA
**Without MCP:** Write to `{kbPath}/sources/{path}`, `git add`, `git commit`

### Step 5: Confirm

```markdown
✅ Document created

**Path:** `sources/engineering/api-design.md`
**Commit:** a1b2c3d
```

## Related Skills

- **update-document** — Update existing docs
- **search-kb** — Find docs before adding to avoid duplicates
