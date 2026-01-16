# AGENTS.md - Source Code

## Folder Structure

```
src/
├── app/                    # Next.js App Router
│   ├── page.tsx            # Landing page
│   ├── layout.tsx          # Root layout
│   ├── globals.css         # Tailwind styles
│   ├── scan/page.tsx       # Single scan results
│   ├── compare/page.tsx    # Compare flow
│   └── api/
│       ├── auth/hubspot/   # HubSpot OAuth
│       ├── auth/github/    # GitHub OAuth
│       ├── scan/           # Run scan
│       └── export/         # JSON/GitHub export
├── lib/                    # Utilities
│   ├── types.ts            # All TypeScript types
│   ├── constants.ts        # App constants
│   ├── hubspot.ts          # HubSpot API client
│   ├── scanner.ts          # Scan orchestration
│   ├── diff.ts             # Diff algorithm
│   ├── auth.ts             # Session/JWT helpers
│   ├── cache.ts            # Scan result caching
│   └── errors.ts           # Error types
└── components/             # React components
    ├── ScanReport.tsx      # Single scan report
    ├── CompareReport.tsx   # Comparison report
    └── ...
```

## Implementation Guidelines

### Types

All types live in `lib/types.ts`. Key types:
- `ScanResult` - output of single scan
- `DiffResult` - output of comparison
- `Property`, `Pipeline`, `CustomObjectSchema` - HubSpot entities

### HubSpot API

Use `lib/hubspot.ts` for all HubSpot calls. Never call HubSpot API directly from components.

```typescript
import * as hubspot from '@/lib/hubspot';
const props = await hubspot.getProperties('contacts', token);
```

### Error Handling

```typescript
import { HubSpotError, ERROR_MESSAGES } from '@/lib/errors';

if (res.status === 429) {
  throw new HubSpotError('RATE_LIMITED', ERROR_MESSAGES.RATE_LIMITED, true);
}
```

### Session

```typescript
import { getSession, createSession } from '@/lib/auth';
const session = await getSession(); // { accessToken, portalId }
```

## Testing Locally

1. Copy `.env.example` to `.env.local`
2. Fill in HubSpot OAuth credentials
3. `npm run dev`
4. Test with a HubSpot sandbox account
