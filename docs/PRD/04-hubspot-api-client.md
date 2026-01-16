# Story 04: HubSpot API Client

**Epic:** HubSpot Integration | **Depends on:** 03

## Task

Create typed HubSpot API client for all required endpoints.

## Implementation

### `src/lib/hubspot.ts`

```typescript
import { Property, PropertyGroup, Pipeline, CustomObjectSchema, AssociationLabel } from './types';

const BASE_URL = 'https://api.hubapi.com';

async function hubspotFetch<T>(endpoint: string, accessToken: string): Promise<T> {
  const res = await fetch(`${BASE_URL}${endpoint}`, {
    headers: { Authorization: `Bearer ${accessToken}` },
  });

  if (!res.ok) {
    if (res.status === 429) throw new Error('RATE_LIMITED');
    throw new Error(`HubSpot API error: ${res.status}`);
  }

  return res.json();
}

export async function getProperties(objectType: string, token: string): Promise<Property[]> {
  const data = await hubspotFetch<{ results: Property[] }>(
    `/crm/v3/properties/${objectType}`,
    token
  );
  // Filter to custom properties only (exclude hubspot-defined)
  return data.results.filter(p => !p.name.startsWith('hs_'));
}

export async function getPropertyGroups(objectType: string, token: string): Promise<PropertyGroup[]> {
  const data = await hubspotFetch<{ results: PropertyGroup[] }>(
    `/crm/v3/properties/${objectType}/groups`,
    token
  );
  return data.results;
}

export async function getPipelines(objectType: string, token: string): Promise<Pipeline[]> {
  const data = await hubspotFetch<{ results: Pipeline[] }>(
    `/crm/v3/pipelines/${objectType}`,
    token
  );
  return data.results;
}

export async function getSchemas(token: string): Promise<CustomObjectSchema[]> {
  const data = await hubspotFetch<{ results: CustomObjectSchema[] }>(
    '/crm/v3/schemas',
    token
  );
  return data.results;
}

export async function getAssociationLabels(
  fromObject: string,
  toObject: string,
  token: string
): Promise<AssociationLabel[]> {
  const data = await hubspotFetch<{ results: AssociationLabel[] }>(
    `/crm/v4/associations/${fromObject}/${toObject}/labels`,
    token
  );
  // Only user-defined labels
  return data.results.filter(l => l.category === 'USER_DEFINED');
}

export async function getPortalInfo(token: string): Promise<{ portalId: string; name: string }> {
  const data = await hubspotFetch<{ portalId: number; hub_domain: string }>(
    '/account-info/v3/details',
    token
  );
  return { portalId: String(data.portalId), name: data.hub_domain };
}
```

## API Endpoints Used

| Endpoint | Purpose |
|----------|---------|
| `GET /crm/v3/properties/{objectType}` | Properties |
| `GET /crm/v3/properties/{objectType}/groups` | Property groups |
| `GET /crm/v3/pipelines/{objectType}` | Pipelines |
| `GET /crm/v3/schemas` | Custom objects |
| `GET /crm/v4/associations/{from}/{to}/labels` | Association labels |
| `GET /account-info/v3/details` | Portal info |

## Acceptance

- All 6 functions return typed data
- Filters out HubSpot-defined properties
- Handles rate limiting with clear error
- Works against real HubSpot sandbox
