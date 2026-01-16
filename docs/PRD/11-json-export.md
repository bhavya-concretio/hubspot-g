# Story 11: JSON Export

**Epic:** Export Features | **Depends on:** 07, 10

## Task

Download scan or diff results as JSON file.

## Implementation

### `src/app/api/export/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server';

export async function POST(request: NextRequest) {
  const { type, data } = await request.json();

  const json = JSON.stringify(data, null, 2);
  const filename = type === 'diff'
    ? `hubspot-diff-${data.meta.portalA.id}-${data.meta.portalB.id}-${Date.now()}.json`
    : `hubspot-scan-${data.meta.portalId}-${Date.now()}.json`;

  return new NextResponse(json, {
    headers: {
      'Content-Type': 'application/json',
      'Content-Disposition': `attachment; filename="${filename}"`,
    },
  });
}
```

### Client-Side Download Button

```tsx
function DownloadButton({ data, type }: { data: ScanResult | DiffResult; type: 'scan' | 'diff' }) {
  const handleDownload = async () => {
    const res = await fetch('/api/export', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ type, data }),
    });

    const blob = await res.blob();
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = res.headers.get('Content-Disposition')?.split('filename=')[1] || 'export.json';
    a.click();
    URL.revokeObjectURL(url);
  };

  return <button onClick={handleDownload}>Download JSON</button>;
}
```

## JSON Structure

Single scan: matches `ScanResult` type exactly
Diff: matches `DiffResult` type with full scans included

## Acceptance

- Click "Download JSON" triggers browser download
- Filename includes portal ID and timestamp
- JSON is valid and properly formatted
- Works for both single scan and diff reports
