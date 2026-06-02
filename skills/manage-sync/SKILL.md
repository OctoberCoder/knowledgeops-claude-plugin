---
name: manage-sync
description: Sync your KnowledgeOps KB to the configured search provider. Trigger with "sync the KB", "push changes to [provider]", "run sync", "check provider health", or "update the search index".
---

# Manage Sync

Push pending changes from your KnowledgeOps KB to the configured search provider.

## Workflow

### Step 1: Check Status

Run `kb_status` to see:
- Current document/chunk counts
- Provider health
- Last sync time

### Step 2: Review Pending Changes

Run `kb_changed` to see what will be synced.

If there are unexpected changes, suggest running `/knowledgeops:diff` first.

### Step 3: Run Sync

**Local mode:** Run `npx @knowledgeops/cli sync` in the KB directory
**Cloud mode:** Trigger sync via the Cloud Tier API

### Step 4: Confirm

```markdown
✅ Sync complete

**Changes pushed:**
- 12 documents upserted
- 3 documents deleted
- Index: kb-{workspace} (Azure AI Search)

**Duration:** 14 seconds
```

## Related Skills

- **review-history** — Check changes before syncing
