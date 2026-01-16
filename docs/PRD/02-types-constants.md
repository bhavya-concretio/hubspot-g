# Story 02: Types & Constants

**Epic:** Foundation | **Depends on:** 01

## Task

Define TypeScript types and constants for the entire app.

## Implementation

### `src/lib/types.ts`

```typescript
// HubSpot API response types
export interface Property {
  name: string;
  label: string;
  type: string;
  fieldType: string;
  groupName: string;
  description?: string;
  options?: { label: string; value: string }[];
}

export interface PropertyGroup {
  name: string;
  label: string;
  displayOrder: number;
}

export interface PipelineStage {
  id: string;
  label: string;
  displayOrder: number;
  metadata?: Record<string, string>;
}

export interface Pipeline {
  id: string;
  label: string;
  displayOrder: number;
  stages: PipelineStage[];
}

export interface CustomObjectSchema {
  id: string;
  name: string;
  labels: { singular: string; plural: string };
  properties: Property[];
}

export interface AssociationLabel {
  typeId: number;
  label: string;
  category: string;
}

// Scan results
export type ComplexityRating = 'simple' | 'medium' | 'complex';

export interface ScanResult {
  meta: {
    portalId: string;
    portalName: string;
    scannedAt: string;
  };
  summary: {
    complexity: ComplexityRating;
    totalProperties: number;
    totalPipelines: number;
    totalCustomObjects: number;
    totalAssociationLabels: number;
  };
  properties: Record<string, Property[]>;
  propertyGroups: Record<string, PropertyGroup[]>;
  pipelines: Record<string, Pipeline[]>;
  schemas: CustomObjectSchema[];
  associations: AssociationLabel[];
}

// Diff results
export interface DiffResult {
  meta: {
    comparedAt: string;
    portalA: { id: string; name: string };
    portalB: { id: string; name: string };
  };
  summary: {
    totalDifferences: number;
    onlyInA: number;
    onlyInB: number;
    modified: number;
  };
  diff: {
    properties: DiffCategory<Property>;
    pipelines: DiffCategory<Pipeline>;
    schemas: DiffCategory<CustomObjectSchema>;
    associations: DiffCategory<AssociationLabel>;
  };
}

export interface DiffCategory<T> {
  onlyInA: T[];
  onlyInB: T[];
  modified: { item: T; changes: string[] }[];
  same: T[];
}
```

### `src/lib/constants.ts`

```typescript
export const HUBSPOT_OBJECT_TYPES = ['contacts', 'companies', 'deals', 'tickets'] as const;

export const HUBSPOT_OAUTH_SCOPES = [
  'crm.schemas.read',
  'crm.objects.contacts.read',
  'crm.objects.companies.read',
  'crm.objects.deals.read',
  'crm.objects.tickets.read',
].join(' ');

export const COMPLEXITY_THRESHOLDS = {
  simple: { maxProperties: 20, maxPipelines: 2, maxCustomObjects: 0 },
  medium: { maxProperties: 75, maxPipelines: 5, maxCustomObjects: 3 },
};
```

## Acceptance

- `npm run build` passes with no type errors
- Types cover all HubSpot API responses we need
- No `any` types in core interfaces
