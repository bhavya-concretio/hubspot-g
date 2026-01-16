# Story 07: Scan Results Page

**Epic:** Single Portal Scan | **Depends on:** 05, 06

## Task

Display single portal scan results with full inventory report.

## Implementation

### `src/app/scan/page.tsx`

```tsx
// Server component that:
// 1. Gets session (redirect to / if none)
// 2. Calls scanPortal()
// 3. Renders ScanReport component
```

### `src/components/ScanReport.tsx`

Render report matching spec format:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  HUBSPOT SANDBOX MIGRATION SCANNER
  Portal: {portalId} ({portalName})
  Scanned: {date}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

CONFIGURATION INVENTORY
───────────────────────
Custom Properties                    {total}
  ├─ Contacts                        {count}
  ├─ Companies                       {count}
  ...

Property Groups                      {total}

Custom Objects                       {total}
  ├─ {name} ({propCount} properties)
  ...

Pipelines                            {total}
  ├─ {type}: {name} ({stageCount} stages)
  ...

Association Labels                   {total}

───────────────────────

MIGRATION COMPLEXITY             {RATING}

What this means:
• {explanation based on rating}

───────────────────────

WARNINGS
────────
⚠️  New sandbox = new Portal ID (integrations break)
⚠️  No resync available in Standard Sandbox model
ℹ️  Private apps will need new access tokens

───────────────────────

ACTIONS
───────
[Download JSON]  [Export to GitHub]  [Scan Again]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Migration looks complex? We can help.
  → concret.io/hubspot-migration
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Complexity Explanations

| Rating | Message |
|--------|---------|
| Simple | Quick setup - under 30 minutes to recreate |
| Medium | 1-2 hours to manually recreate in new sandbox |
| Complex | Consider exporting configs before deleting sandbox |

## Acceptance

- Full inventory displays correctly
- Complexity rating and explanation shown
- Warnings section always visible
- Action buttons present (JSON download works in Story 11)
- CTA banner at bottom links to concret.io
