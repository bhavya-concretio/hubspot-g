# AGENTS.md - HubSpot Sandbox Scanner

## Project Overview

Free web tool to scan HubSpot portals and compare environments for migration readiness.

**Stack:** Next.js 15 (App Router), TypeScript, Tailwind CSS, Vercel

## Before You Code

1. **Check story status** in [docs/STORIES.md](docs/STORIES.md)
2. **Read the story file** in `docs/PRD/` for the task you're implementing
3. **Reference specs** for UI mockups and API details:
   - [scanner-spec.md](docs/scanner-spec.md) - UI mockups, user flows
   - [hubspot-sandbox-api-backup-spec.md](docs/hubspot-sandbox-api-backup-spec.md) - HubSpot API endpoints

## File Structure

```
src/
├── app/              # Next.js App Router pages
│   ├── api/          # API routes (auth, scan, export)
│   ├── scan/         # Single scan results
│   └── compare/      # Compare flow
├── lib/              # Shared utilities
│   ├── types.ts      # TypeScript types
│   ├── constants.ts  # App constants
│   ├── hubspot.ts    # HubSpot API client
│   ├── scanner.ts    # Scan orchestration
│   ├── diff.ts       # Diff algorithm
│   └── auth.ts       # Session management
└── components/       # React components
```

## Conventions

- **Types first:** Define types in `lib/types.ts` before implementation
- **Server components:** Use by default, client components only when needed
- **Error handling:** Use `HubSpotError` class from `lib/errors.ts`
- **No `any`:** All types must be explicit
- **Parallel fetches:** Use `Promise.all` for independent API calls

## After Completing a Story

1. Update story status in [docs/STORIES.md](docs/STORIES.md)
2. Add commit hash to the story row
3. Add entry to Changelog section

## Zoho Projects Integration

See [docs/zoho.md](docs/zoho.md) for portal details and team member ZPUIDs.
