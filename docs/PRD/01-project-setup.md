# Story 01: Project Setup

**Epic:** Foundation | **Depends on:** None

## Task

Initialize Next.js 15 project with TypeScript, Tailwind, Vercel KV, and deployment.

## Implementation

```bash
npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir
npm install @vercel/kv jose resend
```

### File Structure

```
src/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   └── globals.css
├── lib/           # Shared utilities
└── components/    # React components
```

### Environment Setup

Create `.env.local`:
```env
# HubSpot OAuth
HUBSPOT_CLIENT_ID=
HUBSPOT_CLIENT_SECRET=
HUBSPOT_REDIRECT_URI=http://localhost:3000/api/auth/hubspot

# GitHub OAuth (optional)
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=

# Vercel KV (get from Vercel dashboard after creating KV store)
KV_REST_API_URL=
KV_REST_API_TOKEN=

# Session
SESSION_SECRET=generate-32-char-secret

# Email
RESEND_API_KEY=

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

Create `.env.example` with same keys (no values).

### Vercel Setup

1. Connect GitHub repo to Vercel
2. Create Vercel KV store (Storage → Create → KV)
3. Link KV store to project (auto-populates env vars)
4. Configure remaining environment variables

### Dependencies

| Package | Purpose |
|---------|---------|
| `@vercel/kv` | Redis-compatible cache for scan results |
| `jose` | JWT signing for session tokens |
| `resend` | Email delivery |

## Acceptance

- `npm run dev` starts at localhost:3000
- `npm run build` succeeds
- Vercel KV connection works (test with simple set/get)
- Deploys to Vercel without errors
