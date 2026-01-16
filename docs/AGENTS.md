# AGENTS.md - Documentation

## Folder Structure

```
docs/
├── STORIES.md                     # Story index & status tracker
├── PRD/                           # Individual story files
│   └── 01-15-*.md
├── scanner-spec.md                # Implementation spec (UI, flows)
└── hubspot-sandbox-api-backup-spec.md  # HubSpot API reference
```

## PRD Workflow

### Starting a Story

1. Open [STORIES.md](STORIES.md) to find next pending story
2. Read the story file in `PRD/` completely
3. Update status to `in-progress` in STORIES.md

### Completing a Story

1. Update status to `done` in STORIES.md
2. Add commit hash to the Commit column
3. Add entry to Changelog section at bottom

### Story File Format

Each story contains:
- **Task:** What to build
- **Implementation:** Code snippets and file paths
- **Acceptance:** How to verify completion

## Key References

- **UI Mockups:** [scanner-spec.md](scanner-spec.md) lines 98-157 (single scan), 202-273 (comparison)
- **API Endpoints:** [hubspot-sandbox-api-backup-spec.md](hubspot-sandbox-api-backup-spec.md) lines 45-120
- **Complexity Logic:** [scanner-spec.md](scanner-spec.md) lines 159-165
