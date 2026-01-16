# Story 03: HubSpot OAuth Flow

**Epic:** HubSpot Integration | **Depends on:** 02

## Task

Implement HubSpot OAuth for portal access.

## Prerequisites

1. Create HubSpot developer account
2. Create public app at https://developers.hubspot.com/
3. Configure OAuth redirect URL: `{APP_URL}/api/auth/hubspot`
4. Add scopes: `crm.schemas.read`, `crm.objects.*.read`

## Implementation

### `src/lib/auth.ts`

```typescript
import { cookies } from 'next/headers';
import { SignJWT, jwtVerify } from 'jose';

const secret = new TextEncoder().encode(process.env.SESSION_SECRET);

export async function createSession(accessToken: string, portalId: string) {
  const token = await new SignJWT({ accessToken, portalId })
    .setProtectedHeader({ alg: 'HS256' })
    .setExpirationTime('1h')
    .sign(secret);

  cookies().set('session', token, { httpOnly: true, secure: true, sameSite: 'lax' });
}

export async function getSession() {
  const token = cookies().get('session')?.value;
  if (!token) return null;

  try {
    const { payload } = await jwtVerify(token, secret);
    return payload as { accessToken: string; portalId: string };
  } catch {
    return null;
  }
}

export function clearSession() {
  cookies().delete('session');
}
```

### `src/app/api/auth/hubspot/route.ts`

```typescript
// OAuth callback - exchanges code for access token
// 1. Receive code from HubSpot
// 2. POST to https://api.hubapi.com/oauth/v1/token
// 3. Store access_token in session
// 4. Redirect to /scan or /compare based on state param
```

### `src/app/api/auth/hubspot/start/route.ts`

```typescript
// Initiates OAuth flow
// 1. Build authorize URL with scopes
// 2. Include state param (scan|compare|compare-second)
// 3. Redirect to HubSpot
```

## HubSpot OAuth URLs

```
Authorize: https://app.hubspot.com/oauth/authorize
Token: https://api.hubapi.com/oauth/v1/token
```

## Acceptance

- Can initiate OAuth from landing page
- Token exchange works
- Session persists across page loads
- Can read portal ID from token info
