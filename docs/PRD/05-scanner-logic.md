# Story 05: Scanner Logic

**Epic:** Single Portal Scan | **Depends on:** 04

## Task

Orchestrate all API calls and calculate complexity rating.

## Implementation

### `src/lib/scanner.ts`

```typescript
import { ScanResult, ComplexityRating } from './types';
import { HUBSPOT_OBJECT_TYPES, COMPLEXITY_THRESHOLDS } from './constants';
import * as hubspot from './hubspot';

export async function scanPortal(accessToken: string): Promise<ScanResult> {
  const portalInfo = await hubspot.getPortalInfo(accessToken);

  // Parallel fetch all data
  const [properties, groups, pipelines, schemas, associations] = await Promise.all([
    fetchAllProperties(accessToken),
    fetchAllPropertyGroups(accessToken),
    fetchAllPipelines(accessToken),
    hubspot.getSchemas(accessToken),
    fetchAssociationLabels(accessToken),
  ]);

  const summary = calculateSummary(properties, pipelines, schemas, associations);

  return {
    meta: {
      portalId: portalInfo.portalId,
      portalName: portalInfo.name,
      scannedAt: new Date().toISOString(),
    },
    summary,
    properties,
    propertyGroups: groups,
    pipelines,
    schemas,
    associations,
  };
}

async function fetchAllProperties(token: string) {
  const results: Record<string, Property[]> = {};
  await Promise.all(
    HUBSPOT_OBJECT_TYPES.map(async (type) => {
      results[type] = await hubspot.getProperties(type, token);
    })
  );
  return results;
}

// Similar for fetchAllPropertyGroups, fetchAllPipelines, fetchAssociationLabels

function calculateComplexity(
  totalProps: number,
  totalPipelines: number,
  totalCustomObjects: number
): ComplexityRating {
  const { simple, medium } = COMPLEXITY_THRESHOLDS;

  if (totalProps <= simple.maxProperties &&
      totalPipelines <= simple.maxPipelines &&
      totalCustomObjects <= simple.maxCustomObjects) {
    return 'simple';
  }

  if (totalProps > medium.maxProperties ||
      totalPipelines > medium.maxPipelines ||
      totalCustomObjects > medium.maxCustomObjects) {
    return 'complex';
  }

  return 'medium';
}
```

## Complexity Rating

| Rating | Properties | Pipelines | Custom Objects |
|--------|------------|-----------|----------------|
| Simple | <20 | <2 | 0 |
| Medium | 20-75 | 2-5 | 1-3 |
| Complex | >75 | >5 | >3 |

## Acceptance

- Returns complete `ScanResult` in <10 seconds
- Parallel API calls (not sequential)
- Complexity rating matches spec logic
- Custom properties only (no `hs_` prefix)
