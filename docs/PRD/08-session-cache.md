# Story 08: Scan Cache with Vercel KV

**Epic:** Portal Comparison | **Depends on:** 05

## Task

Cache first scan result using Vercel KV so it persists through second OAuth flow.

## Problem

Compare flow:
1. OAuth portal A → scan → **need to store result**
2. OAuth portal B → scan → diff against stored result

OAuth redirects clear React state, and cookies have a 4KB limit (scan results are larger). Use Vercel KV (Redis) for reliable caching.

## Implementation

### `src/lib/cache.ts`

```typescript
import { kv } from '@vercel/kv';
import { cookies } from 'next/headers';
import { ScanResult } from './types';
import { randomUUID } from 'crypto';

const CACHE_TTL = 30 * 60; // 30 minutes in seconds

export async function cacheScanResult(scan: ScanResult): Promise<string> {
  const cacheId = randomUUID();

  // Store scan in Vercel KV
  await kv.set(`scan:${cacheId}`, JSON.stringify(scan), { ex: CACHE_TTL });

  // Store cache ID in cookie (small, won't exceed 4KB)
  cookies().set('scan_cache_id', cacheId, {
    httpOnly: true,
    secure: true,
    sameSite: 'lax',
    maxAge: CACHE_TTL,
  });

  return cacheId;
}

export async function getCachedScan(): Promise<ScanResult | null> {
  const cacheId = cookies().get('scan_cache_id')?.value;
  if (!cacheId) return null;

  try {
    const data = await kv.get<string>(`scan:${cacheId}`);
    if (!data) return null;
    return JSON.parse(data) as ScanResult;
  } catch {
    return null;
  }
}

export async function clearCachedScan(): Promise<void> {
  const cacheId = cookies().get('scan_cache_id')?.value;

  if (cacheId) {
    await kv.del(`scan:${cacheId}`);
  }

  cookies().delete('scan_cache_id');
}
```

## Why Vercel KV?

| Approach | Limit | Works for Scans? |
|----------|-------|------------------|
| Cookies | 4KB | No - scans can be 50KB+ |
| JWT in cookie | 4KB | No - same limit |
| Vercel KV | 100MB per key | Yes |

Vercel KV free tier: 30,000 requests/month, 256MB storage - plenty for this use case.

## Acceptance

- First scan caches successfully in KV
- Cache survives OAuth redirect
- Can retrieve cached scan for diffing
- Cache expires after 30 minutes (TTL)
- Clear cache after comparison complete
- Works with large scan results (100+ properties)
