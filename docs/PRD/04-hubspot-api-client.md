# Story 04: HubSpot API Client

**Epic:** HubSpot Integration | **Depends on:** 03

## Task

Create typed HubSpot API client with retry logic for all required endpoints.

## Implementation

### `src/lib/hubspot.ts`

```typescript
import { Property, PropertyGroup, Pipeline, CustomObjectSchema, AssociationLabel } from './types';
import { HubSpotError } from './errors';

const BASE_URL = 'https://api.hubapi.com';

// Retry wrapper with exponential backoff
async function withRetry<T>(fn: () => Promise<T>, maxRetries = 3): Promise<T> {
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (err instanceof HubSpotError && err.code === 'RATE_LIMITED' && attempt < maxRetries - 1) {
        const delay = Math.pow(2, attempt) * 1000; // 1s, 2s, 4s
        await new Promise(r => setTimeout(r, delay));
        continue;
      }
      throw err;
    }
  }
  throw new HubSpotError('RATE_LIMITED', 'Rate limit exceeded after retries', true);
}

async function hubspotFetch<T>(endpoint: string, accessToken: string): Promise<T> {
  const res = await fetch(`${BASE_URL}${endpoint}`, {
    headers: { Authorization: `Bearer ${accessToken}` },
  });

  if (!res.ok) {
    if (res.status === 429) {
      throw new HubSpotError('RATE_LIMITED', 'HubSpot is busy. Retrying...', true);
    }
    if (res.status === 401) {
      throw new HubSpotError('TOKEN_EXPIRED', 'Session expired. Please reconnect HubSpot', false);
    }
    throw new HubSpotError('API_ERROR', `HubSpot API error: ${res.status}`, false);
  }

  return res.json();
}

export async function getProperties(objectType: string, token: string): Promise<Property[]> {
  return withRetry(async () => {
    const data = await hubspotFetch<{ results: Property[] }>(
      `/crm/v3/properties/${objectType}`,
      token
    );
    // Filter to custom properties only (exclude hubspot-defined)
    return data.results.filter(p => !p.name.startsWith('hs_') && !p.hubspotDefined);
  });
}

export async function getPropertyGroups(objectType: string, token: string): Promise<PropertyGroup[]> {
  return withRetry(async () => {
    const data = await hubspotFetch<{ results: PropertyGroup[] }>(
      `/crm/v3/properties/${objectType}/groups`,
      token
    );
    return data.results;
  });
}

export async function getPipelines(objectType: string, token: string): Promise<Pipeline[]> {
  return withRetry(async () => {
    const data = await hubspotFetch<{ results: Pipeline[] }>(
      `/crm/v3/pipelines/${objectType}`,
      token
    );
    return data.results;
  });
}

export async function getSchemas(token: string): Promise<CustomObjectSchema[]> {
  return withRetry(async () => {
    const data = await hubspotFetch<{ results: CustomObjectSchema[] }>(
      '/crm/v3/schemas',
      token
    );
    return data.results;
  });
}

export async function getAllAssociationLabels(token: string): Promise<AssociationLabel[]> {
  return withRetry(async () => {
    const data = await hubspotFetch<{ results: AssociationLabel[] }>(
      '/crm/v4/associations/definitions/configurations/all',
      token
    );
    // Only user-defined labels
    return data.results.filter(l => l.category === 'USER_DEFINED');
  });
}

export async function getPortalInfo(token: string): Promise<{ portalId: string; name: string }> {
  return withRetry(async () => {
    const data = await hubspotFetch<{ portalId: number; uiDomain: string }>(
      '/account-info/v3/details',
      token
    );
    return { portalId: String(data.portalId), name: data.uiDomain || `Portal ${data.portalId}` };
  });
}
```

### `src/lib/errors.ts`

```typescript
export type HubSpotErrorCode = 'OAUTH_DENIED' | 'TOKEN_EXPIRED' | 'RATE_LIMITED' | 'API_ERROR' | 'NETWORK_ERROR';

export class HubSpotError extends Error {
  constructor(
    public code: HubSpotErrorCode,
    public userMessage: string,
    public retryable: boolean = false
  ) {
    super(userMessage);
    this.name = 'HubSpotError';
  }
}

export const ERROR_MESSAGES: Record<HubSpotErrorCode, string> = {
  OAUTH_DENIED: 'Please grant access to scan your portal',
  TOKEN_EXPIRED: 'Session expired. Please reconnect HubSpot',
  RATE_LIMITED: 'HubSpot is busy. Retrying...',
  API_ERROR: "Couldn't fetch data. Partial results shown.",
  NETWORK_ERROR: 'Network error. Please check your connection.',
};
```

## API Endpoints Used

| Endpoint | Purpose |
|----------|---------|
| `GET /crm/v3/properties/{objectType}` | Properties (standard + custom objects) |
| `GET /crm/v3/properties/{objectType}/groups` | Property groups |
| `GET /crm/v3/pipelines/{objectType}` | Pipelines (deals, tickets, custom objects) |
| `GET /crm/v3/schemas` | Custom object schemas |
| `GET /crm/v4/associations/definitions/configurations/all` | All user-defined association labels |
| `GET /account-info/v3/details` | Portal info |

## Acceptance

- All functions return typed data
- Retry logic handles rate limits (3 retries with exponential backoff)
- Filters out HubSpot-defined properties
- Typed errors with user-friendly messages
- Works against real HubSpot sandbox
