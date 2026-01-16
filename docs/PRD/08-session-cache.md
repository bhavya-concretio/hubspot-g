# Story 08: Session Cache for Scans

**Epic:** Portal Comparison | **Depends on:** 05

## Task

Cache first scan result so it persists through second OAuth flow.

## Problem

Compare flow:
1. OAuth portal A → scan → **need to store result**
2. OAuth portal B → scan → diff against stored result

OAuth redirects clear React state, so we need server-side caching.

## Implementation

### `src/lib/cache.ts`

```typescript
import { cookies } from 'next/headers';
import { SignJWT, jwtVerify } from 'jose';
import { ScanResult } from './types';

const secret = new TextEncoder().encode(process.env.SESSION_SECRET);

export async function cacheScanResult(scan: ScanResult): Promise<void> {
  // Store as encrypted JWT in cookie
  // Large payload - consider compression if needed
  const token = await new SignJWT({ scan })
    .setProtectedHeader({ alg: 'HS256' })
    .setExpirationTime('30m')
    .sign(secret);

  cookies().set('cached_scan', token, {
    httpOnly: true,
    secure: true,
    sameSite: 'lax',
    maxAge: 30 * 60, // 30 minutes
  });
}

export async function getCachedScan(): Promise<ScanResult | null> {
  const token = cookies().get('cached_scan')?.value;
  if (!token) return null;

  try {
    const { payload } = await jwtVerify(token, secret);
    return payload.scan as ScanResult;
  } catch {
    return null;
  }
}

export function clearCachedScan(): void {
  cookies().delete('cached_scan');
}
```

### Alternative: Server-side Storage

If cookie size is an issue (>4KB), use:
- Vercel KV (Redis)
- Store scan with UUID key, put UUID in cookie

## Acceptance

- First scan caches successfully
- Cache survives OAuth redirect
- Can retrieve cached scan for diffing
- Cache expires after 30 minutes
- Clear cache after comparison complete
