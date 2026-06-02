---
name: update-document
description: Update an existing document in your KnowledgeOps KB and commit the change. Trigger with "update [doc] in the KB", "edit [path] in the knowledge base", "revise [topic] doc", or "fix [path] to say [change]".
---

# Update Document

Modify an existing document in your KnowledgeOps knowledge base with a git commit.

## Workflow

### Step 1: Read Current Content

**With MCP:** `kb_read(path)` → current content
**Without MCP:** Read `{kbPath}/sources/{path}`

### Step 2: Show Diff

Present the proposed changes using a unified diff format:

```diff
-# Old heading
+# New heading
 Old content
+New content
```

Ask user to confirm before writing.

### Step 3: Write Update

**With MCP:** `kb_update(path, content, message)` → returns SHA
**Without MCP:** Write file, `git add`, `git commit -m "kb_update: {path}"`

### Step 4: Confirm

```markdown
✅ Document updated

**Path:** `sources/engineering/api-design.md`
**Commit:** f4e5d6c
**Changes:** +12 / -3 lines
```

## Related Skills

- **add-document** — Create new docs
- **review-history** — See what changed
