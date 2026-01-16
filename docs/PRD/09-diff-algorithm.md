# Story 09: Diff Algorithm

**Epic:** Portal Comparison | **Depends on:** 02

## Task

Compare two scan results and generate diff report.

## Implementation

### `src/lib/diff.ts`

```typescript
import { ScanResult, DiffResult, DiffCategory, Property, Pipeline } from './types';

export function diffScans(scanA: ScanResult, scanB: ScanResult): DiffResult {
  const propertyDiff = diffProperties(scanA.properties, scanB.properties);
  const pipelineDiff = diffPipelines(scanA.pipelines, scanB.pipelines);
  const schemaDiff = diffSchemas(scanA.schemas, scanB.schemas);
  const associationDiff = diffAssociations(scanA.associations, scanB.associations);

  const totalDiff =
    propertyDiff.onlyInA.length + propertyDiff.onlyInB.length + propertyDiff.modified.length +
    pipelineDiff.onlyInA.length + pipelineDiff.onlyInB.length + pipelineDiff.modified.length +
    schemaDiff.onlyInA.length + schemaDiff.onlyInB.length + schemaDiff.modified.length +
    associationDiff.onlyInA.length + associationDiff.onlyInB.length;

  return {
    meta: {
      comparedAt: new Date().toISOString(),
      portalA: { id: scanA.meta.portalId, name: scanA.meta.portalName },
      portalB: { id: scanB.meta.portalId, name: scanB.meta.portalName },
    },
    summary: {
      totalDifferences: totalDiff,
      onlyInA: /* count */,
      onlyInB: /* count */,
      modified: /* count */,
    },
    diff: {
      properties: propertyDiff,
      pipelines: pipelineDiff,
      schemas: schemaDiff,
      associations: associationDiff,
    },
  };
}
```

## Match Keys

| Asset | Match Key | Fields to Compare |
|-------|-----------|-------------------|
| Properties | `objectType.name` | label, type, fieldType, options, groupName |
| Pipelines | `objectType.label` | stages (count, names, order) |
| Schemas | `name` | labels, properties, associations |
| Associations | `from.to.label` | typeId |

## Diff Logic

```typescript
function diffByKey<T>(
  listA: T[],
  listB: T[],
  getKey: (item: T) => string,
  getChanges: (a: T, b: T) => string[]
): DiffCategory<T> {
  const mapA = new Map(listA.map(item => [getKey(item), item]));
  const mapB = new Map(listB.map(item => [getKey(item), item]));

  const onlyInA: T[] = [];
  const onlyInB: T[] = [];
  const modified: { item: T; changes: string[] }[] = [];
  const same: T[] = [];

  for (const [key, itemA] of mapA) {
    const itemB = mapB.get(key);
    if (!itemB) {
      onlyInA.push(itemA);
    } else {
      const changes = getChanges(itemA, itemB);
      if (changes.length > 0) {
        modified.push({ item: itemB, changes });
      } else {
        same.push(itemA);
      }
    }
  }

  for (const [key, itemB] of mapB) {
    if (!mapA.has(key)) {
      onlyInB.push(itemB);
    }
  }

  return { onlyInA, onlyInB, modified, same };
}
```

## Acceptance

- Correctly identifies items only in A
- Correctly identifies items only in B
- Correctly identifies modified items with change list
- Correctly identifies same items
- Summary counts are accurate
