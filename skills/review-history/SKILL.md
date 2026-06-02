---
name: review-history
description: Review KB sync status, recent changes, and diffs between versions. Trigger with "what changed in the KB?", "show me recent changes", "diff the KB", "KB status", "sync history", or "what's new in the knowledge base".
---

# Review History

Inspect sync status, recent changes, and detailed diffs in your KnowledgeOps KB.

## Commands This Skill Supports

"KB status" → Show full status overview
"what changed" → Show recent changes (kb_changed)
"diff [from] [to]" → Show detailed diff between refs

## Output Format

### Status Overview
```markdown
## KB Status
| Metric | Value |
|--------|-------|
| Documents | 47 |
| Chunks | 1,203 |
| Provider | Azure AI Search |
| Provider Health | ✅ Healthy |
| Last Sync | 2026-06-01 14:30 UTC |
| Sync Status | ✅ Success |
```

### Recent Changes
```markdown
## Recent Changes
| File | Change | Lines |
|------|--------|-------|
| sources/engineering/api.md | Modified | +45 / -12 |
| sources/product/roadmap.md | Added | +89 / -0 |
| sources/old/doc.md | Deleted | — |
```

### Detailed Diff
When user asks for a specific diff, use `kb_diff(from, to)` and show the full patch for each changed file.

## Related Skills

- **manage-sync** — Run a sync after reviewing changes
