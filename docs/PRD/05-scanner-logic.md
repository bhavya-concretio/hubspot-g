# Story 05: Scanner Logic

**Epic:** Single Portal Scan | **Depends on:** 04

## Task

Orchestrate all API calls and calculate complexity rating. Include custom object pipelines.

## Implementation

### `src/lib/scanner.ts`

```typescript
import { ScanResult, ComplexityRating, Property, Pipeline } from './types';
import { HUBSPOT_OBJECT_TYPES, COMPLEXITY_THRESHOLDS } from './constants';
import * as hubspot from './hubspot';

export async function scanPortal(accessToken: string): Promise<ScanResult> {
  // First fetch portal info and schemas (needed for custom object pipelines)
  const [portalInfo, schemas] = await Promise.all([
    hubspot.getPortalInfo(accessToken),
    hubspot.getSchemas(accessToken),
  ]);

  // Get custom object type IDs for pipeline fetching
  const customObjectIds = schemas.map(s => s.objectTypeId);

  // Parallel fetch all data
  const [properties, groups, pipelines, associations] = await Promise.all([
    fetchAllProperties(accessToken, customObjectIds),
    fetchAllPropertyGroups(accessToken),
    fetchAllPipelines(accessToken, customObjectIds),
    hubspot.getAllAssociationLabels(accessToken),
  ]);

  const summary = calculateSummary(properties, pipelines, schemas, associations);

  return {
    meta: {
      portalId: portalInfo.portalId,
      portalName: portalInfo.name,
      scannedAt: new Date().toISOString(),
      toolVersion: '1.0.0',
    },
    summary,
    properties,
    propertyGroups: groups,
    pipelines,
    schemas,
    associations,
  };
}

async function fetchAllProperties(token: string, customObjectIds: string[]) {
  const results: Record<string, Property[]> = {};
  const allTypes = [...HUBSPOT_OBJECT_TYPES, ...customObjectIds];

  await Promise.all(
    allTypes.map(async (type) => {
      try {
        results[type] = await hubspot.getProperties(type, token);
      } catch {
        results[type] = []; // Graceful fallback
      }
    })
  );
  return results;
}

async function fetchAllPropertyGroups(token: string) {
  const results: Record<string, PropertyGroup[]> = {};
  await Promise.all(
    HUBSPOT_OBJECT_TYPES.map(async (type) => {
      try {
        results[type] = await hubspot.getPropertyGroups(type, token);
      } catch {
        results[type] = [];
      }
    })
  );
  return results;
}

async function fetchAllPipelines(token: string, customObjectIds: string[]) {
  const results: Record<string, Pipeline[]> = {};
  // Pipelines exist for deals, tickets, and custom objects
  const pipelineTypes = ['deals', 'tickets', ...customObjectIds];

  await Promise.all(
    pipelineTypes.map(async (type) => {
      try {
        results[type] = await hubspot.getPipelines(type, token);
      } catch {
        results[type] = [];
      }
    })
  );
  return results;
}

function calculateSummary(
  properties: Record<string, Property[]>,
  pipelines: Record<string, Pipeline[]>,
  schemas: CustomObjectSchema[],
  associations: AssociationLabel[]
) {
  const totalProperties = Object.values(properties).flat().length;
  const totalPipelines = Object.values(pipelines).flat().length;
  const totalCustomObjects = schemas.length;
  const totalAssociationLabels = associations.length;

  return {
    complexity: calculateComplexity(totalProperties, totalPipelines, totalCustomObjects),
    totalProperties,
    totalPipelines,
    totalCustomObjects,
    totalAssociationLabels,
  };
}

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
- Fetches pipelines for custom objects (not just deals/tickets)
- Graceful fallback if individual API calls fail
- Complexity rating matches spec logic
- Custom properties only (no `hs_` prefix)
