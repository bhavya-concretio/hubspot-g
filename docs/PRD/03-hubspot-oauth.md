# Story 03: HubSpot OAuth Flow

**Epic:** HubSpot Integration | **Depends on:** 02

## Task

Implement HubSpot OAuth for portal access.

## Prerequisites

1. Create HubSpot developer account
2. Create public app at https://developers.hubspot.com/
3. Configure OAuth redirect URL: `{APP_URL}/api/auth/hubspot`
4. Add required scopes (see below)

## OAuth Scopes Required

```
crm.schemas.read
crm.objects.contacts.read
crm.objects.companies.read
crm.objects.deals.read
crm.objects.tickets.read
crm.objects.custom.read
```

**Note:** `crm.objects.custom.read` is required for reading custom object properties.

## Implementation

### `src/lib/auth.ts`

```typescript
import { cookies } from 'next/headers';
import { SignJWT, jwtVerify } from 'jose';

const secret = new TextEncoder().encode(process.env.SESSION_SECRET);

export async function createSession(accessToken: string, portalId: string, portalName: string) {
  const token = await new SignJWT({ accessToken, portalId, portalName })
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
    return payload as { accessToken: string; portalId: string; portalName: string };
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
// 3. Fetch portal info from /account-info/v3/details
// 4. Store access_token + portal info in session
// 5. Redirect to /scan or /compare based on state param
```

### `src/app/api/auth/hubspot/start/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { HUBSPOT_OAUTH_SCOPES } from '@/lib/constants';

export async function GET(request: NextRequest) {
  const { searchParams } = new URL(request.url);
  const flow = searchParams.get('flow') || 'scan';

  const params = new URLSearchParams({
    client_id: process.env.HUBSPOT_CLIENT_ID!,
    redirect_uri: process.env.HUBSPOT_REDIRECT_URI!,
    scope: HUBSPOT_OAUTH_SCOPES,
    state: flow,
  });

  return NextResponse.redirect(
    `https://app.hubspot.com/oauth/authorize?${params}`
  );
}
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
- Portal ID and name stored in session
- Works for both scan and compare flows
