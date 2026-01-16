# Story 10: Compare Flow Page

**Epic:** Portal Comparison | **Depends on:** 08, 09

## Task

Two-step compare flow: connect portal A, then portal B, show diff.

## User Flow

```
1. Click "Compare Two Portals" on landing
2. OAuth → Connect first portal (Production)
3. Scan runs, result cached, show preview
4. Click "Connect Second Portal"
5. OAuth → Connect second portal (Sandbox)
6. Scan runs, diff calculated against cached scan
7. View comparison report
8. Actions: Download Diff JSON, Export to GitHub, Compare Again
```

## Implementation

### `src/app/compare/page.tsx`

```tsx
export default async function ComparePage() {
  const session = await getSession();
  const cachedScan = await getCachedScan();

  // State 1: No session - redirect to OAuth
  if (!session) {
    redirect('/api/auth/hubspot/start?flow=compare');
  }

  // State 2: Have session but no cached scan - this is first portal
  if (!cachedScan) {
    const scanA = await scanPortal(session.accessToken);
    await cacheScanResult(scanA);
    return <FirstPortalConnected scan={scanA} />;
  }

  // State 3: Have cached scan - this is second portal
  const scanB = await scanPortal(session.accessToken);
  const diff = diffScans(cachedScan, scanB);
  await clearCachedScan();

  return <CompareReport diff={diff} scanA={cachedScan} scanB={scanB} />;
}
```

### `src/components/FirstPortalConnected.tsx`

```tsx
// Shows preview of first scan
// "Now connect your second portal" button
// Links to /api/auth/hubspot/start?flow=compare-second
```

### `src/components/CompareReport.tsx`

Render comparison matching spec format:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ENVIRONMENT COMPARISON
  Production (12345) ↔ Sandbox (67890)
  Compared: {date}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SUMMARY
───────
  Total differences: {n}
  Only in Production: {n}
  Only in Sandbox: {n}
  Modified: {n}

PROPERTIES
──────────
  ✚ Only in Sandbox (+{n})
    ├─ {objectType}.{name}
    ...

  ✖ Only in Production (+{n})
    └─ {objectType}.{name}

  ⚡ Different ({n})
    └─ {name}: {field}: "{valueA}" → "{valueB}"

PIPELINES
─────────
  (same format)

CUSTOM OBJECTS
──────────────
  (same format)

ASSOCIATION LABELS
──────────────────
  (same format)

ACTIONS
───────
[Download Diff JSON]  [Export to GitHub]  [Compare Again]
```

## Acceptance

- Two-portal OAuth flow works end-to-end
- First scan caches correctly
- Second scan triggers diff
- Diff report renders correctly
- "Compare Again" clears cache and restarts
