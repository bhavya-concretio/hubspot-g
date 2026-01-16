# HubSpot Sandbox Scanner - Story Index

**Stack:** Next.js 15, Vercel, Vercel KV, HubSpot OAuth, TypeScript, Tailwind
**Deadline:** March 16, 2026

---

## Architecture Notes

| Component | Choice | Notes |
|-----------|--------|-------|
| Framework | Next.js 15 (App Router) | Server components by default |
| Hosting | Vercel | Free tier sufficient |
| Cache | Vercel KV | For scan caching + lead storage |
| Auth | HubSpot OAuth | 6 scopes required |
| Email | Resend | Free tier: 3000/month |

**Key decisions:**
- Vercel KV instead of cookies (scan results exceed 4KB cookie limit)
- Bulk association endpoint instead of per-pair queries
- Custom object pipelines fetched dynamically

---

## Story Status

| # | Story | Status | Commit | Notes |
|---|-------|--------|--------|-------|
| 01 | [Project Setup](PRD/01-project-setup.md) | pending | - | Next.js + Vercel KV |
| 02 | [Types & Constants](PRD/02-types-constants.md) | pending | - | Core types |
| 03 | [HubSpot OAuth](PRD/03-hubspot-oauth.md) | pending | - | 6 scopes |
| 04 | [HubSpot API Client](PRD/04-hubspot-api-client.md) | pending | - | + retry logic |
| 05 | [Scanner Logic](PRD/05-scanner-logic.md) | pending | - | + custom object pipelines |
| 06 | [Landing Page](PRD/06-landing-page.md) | pending | - | Home UI |
| 07 | [Scan Results Page](PRD/07-scan-results-page.md) | pending | - | Report UI |
| 08 | [Scan Cache](PRD/08-session-cache.md) | pending | - | Vercel KV |
| 09 | [Diff Algorithm](PRD/09-diff-algorithm.md) | pending | - | Comparison logic |
| 10 | [Compare Page](PRD/10-compare-page.md) | pending | - | Compare UI |
| 11 | [JSON Export](PRD/11-json-export.md) | pending | - | Download JSON |
| 12 | [GitHub Export](PRD/12-github-export.md) | pending | - | Commit to repo |
| 13 | [Error Handling](PRD/13-error-handling.md) | pending | - | User-friendly errors |
| 14 | [Email Capture](PRD/14-email-capture.md) | pending | - | + KV lead storage |
| 15 | [CTA & Branding](PRD/15-cta-branding.md) | pending | - | Polish |

**Status values:** `pending` | `in-progress` | `done` | `blocked`

---

## Build Order

```
01 → 02 → 03 → 04 → 05 → 06 → 07  (MVP: single scan)
                              ↓
                    08 → 09 → 10  (comparison feature)
                              ↓
                         11 → 12  (export features)
                              ↓
                    13 → 14 → 15  (polish)
```

---

## Epics

| Epic | Stories | Description |
|------|---------|-------------|
| 1. Foundation | 01, 02 | Project setup, types |
| 2. HubSpot Integration | 03, 04 | OAuth, API client |
| 3. Single Portal Scan | 05, 06, 07 | Core scan feature |
| 4. Portal Comparison | 08, 09, 10 | Diff feature |
| 5. Export Features | 11, 12 | JSON, GitHub |
| 6. Polish & Launch | 13, 14, 15 | Errors, email, CTA |

---

## Environment Variables

```env
# HubSpot OAuth
HUBSPOT_CLIENT_ID=
HUBSPOT_CLIENT_SECRET=
HUBSPOT_REDIRECT_URI=

# GitHub OAuth
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=

# Vercel KV (auto-populated when linked)
KV_REST_API_URL=
KV_REST_API_TOKEN=

# Session
SESSION_SECRET=

# Email
RESEND_API_KEY=

# App
NEXT_PUBLIC_APP_URL=
```

---

## Key References

- [scanner-spec.md](scanner-spec.md) - Full implementation spec with UI mockups
- [hubspot-sandbox-api-backup-spec.md](hubspot-sandbox-api-backup-spec.md) - HubSpot API reference

---

## Changelog

<!-- Update this section when stories are completed -->
<!-- Format: ### YYYY-MM-DD | Story # | Commit hash | Brief description -->

### [Unreleased]
- Initial PRD structure created
- Architecture audit: added Vercel KV, retry logic, custom object pipelines
