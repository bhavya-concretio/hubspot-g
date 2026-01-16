# Story 01: Project Setup

**Epic:** Foundation | **Depends on:** None

## Task

Initialize Next.js 15 project with TypeScript, Tailwind, and Vercel deployment.

## Implementation

```bash
npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir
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
HUBSPOT_CLIENT_ID=
HUBSPOT_CLIENT_SECRET=
HUBSPOT_REDIRECT_URI=http://localhost:3000/api/auth/hubspot
SESSION_SECRET=generate-32-char-secret
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

Create `.env.example` with same keys (no values).

### Vercel

- Connect GitHub repo to Vercel
- Configure environment variables in Vercel dashboard

## Acceptance

- `npm run dev` starts at localhost:3000
- `npm run build` succeeds
- Deploys to Vercel without errors
