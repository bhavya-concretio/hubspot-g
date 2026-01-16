# HubSpot Sandbox Scanner - Implementation Spec

**Date:** 2026-01-16
**Status:** Ready for Implementation
**Effort:** 16 hours
**Target Launch:** Before March 1, 2026

---

## What It Does

A free web tool that:
1. **Scans** a HubSpot portal and generates a migration readiness report
2. **Compares** two environments (e.g., Sandbox vs Production) to show differences

---

## User Flows

### Flow A: Single Portal Scan

```
1. Land on tool page
   ↓
2. Click "Scan Single Portal"
   ↓
3. OAuth → HubSpot grants access
   ↓
4. Auto-scan runs (5-10 seconds)
   ↓
5. View report (inventory + complexity)
   ↓
6. Optional: Export to JSON / GitHub
   ↓
7. CTA: "Need help migrating? Contact us"
```

### Flow B: Compare Two Environments

```
1. Land on tool page
   ↓
2. Click "Compare Two Portals"
   ↓
3. OAuth → Connect first portal (e.g., Production)
   ↓
4. Scan runs, results cached
   ↓
5. Click "Connect Second Portal"
   ↓
6. OAuth → Connect second portal (e.g., Sandbox)
   ↓
7. Scan runs, diff calculated
   ↓
8. View comparison report
   ↓
9. Optional: Export diff to JSON / GitHub
   ↓
10. CTA: "Need help syncing environments? Contact us"
```

---

## Scope

### In Scope

| Feature | Description |
|---------|-------------|
| HubSpot OAuth | One-click login, no token copy/paste |
| Property scan | Count + list all custom properties by object type |
| Pipeline scan | Count + list pipelines and stages |
| Schema scan | Count + list custom object definitions |
| Association scan | Count custom association labels |
| Complexity rating | Simple/Medium/Complex based on counts |
| Warning flags | Private apps, integrations, no-resync reminder |
| **Compare two portals** | Connect 2 environments, show diff |
| **Diff report** | What's only in A, only in B, modified |
| JSON export | Download report as JSON file (single + diff) |
| GitHub export | Optional: commit to user's repo (single + diff) |
| Email capture | Optional: email report to user |

### Out of Scope (Phase 1)

| Feature | Reason |
|---------|--------|
| Restore | Phase 2 |
| Workflow scan | Beta API, unreliable |
| Form/list scan | No API exists |
| Data migration | Not our problem |
| Scheduled scans | Adds complexity |
| >2 environments | 2 covers 95% of use cases |

---

## Report Output

### On-Screen Report

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  HUBSPOT SANDBOX MIGRATION SCANNER
  Portal: 12345678 (dev-sandbox)
  Scanned: January 16, 2026 at 2:30 PM UTC
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

CONFIGURATION INVENTORY
───────────────────────────────────────────────────

Custom Properties                              47
  ├─ Contacts                                  23
  ├─ Companies                                 12
  ├─ Deals                                      8
  └─ Tickets                                    4

Property Groups                                 6

Custom Objects                                  2
  ├─ vehicles (12 properties)
  └─ subscriptions (8 properties)

Pipelines                                       4
  ├─ Deals: Sales Pipeline (6 stages)
  ├─ Deals: Enterprise Pipeline (8 stages)
  ├─ Tickets: Support Pipeline (4 stages)
  └─ Custom: Vehicle Pipeline (5 stages)

Association Labels                              5

───────────────────────────────────────────────────

MIGRATION COMPLEXITY                       MEDIUM

What this means:
• 1-2 hours to manually recreate in new sandbox
• Recommend exporting configs before deleting sandbox

───────────────────────────────────────────────────

WARNINGS
────────
⚠️  New sandbox = new Portal ID (integrations break)
⚠️  No resync available in Standard Sandbox model
⚠️  Workflows must be manually recreated (no API backup)
ℹ️  Private apps will need new access tokens

───────────────────────────────────────────────────

ACTIONS
───────
[Download JSON]  [Export to GitHub]  [Scan Again]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Migration looks complex? We can help.
  → concret.io/hubspot-migration
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Complexity Rating Logic

| Rating | Criteria |
|--------|----------|
| **Simple** | <20 properties, <2 pipelines, 0 custom objects |
| **Medium** | 20-75 properties, 2-5 pipelines, 1-3 custom objects |
| **Complex** | >75 properties OR >5 pipelines OR >3 custom objects |

### JSON Export Structure (Single Scan)

```json
{
  "meta": {
    "portalId": "12345678",
    "portalName": "dev-sandbox",
    "scannedAt": "2026-01-16T14:30:00Z",
    "toolVersion": "1.0.0"
  },
  "summary": {
    "complexity": "medium",
    "totalProperties": 47,
    "totalPipelines": 4,
    "totalCustomObjects": 2,
    "totalAssociationLabels": 5
  },
  "properties": {
    "contacts": [...],
    "companies": [...],
    "deals": [...],
    "tickets": [...]
  },
  "pipelines": {
    "deals": [...],
    "tickets": [...]
  },
  "schemas": [...],
  "associations": [...]
}
```

---

## Comparison Report Output

### On-Screen Comparison Report

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ENVIRONMENT COMPARISON
  Production (12345) ↔ Sandbox (67890)
  Compared: January 16, 2026 at 2:45 PM UTC
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SUMMARY
───────
  Total differences: 7
  Only in Production: 1
  Only in Sandbox: 5
  Modified: 1

───────────────────────────────────────────────────

PROPERTIES
──────────
  ✚ Only in Sandbox (+3)
    ├─ contacts.lead_score_v2
    ├─ deals.custom_discount_reason
    └─ companies.territory_code

  ✖ Only in Production (+1)
    └─ contacts.legacy_field_deprecated

  ⚡ Different (1)
    └─ deals.deal_stage_notes
       Label: "Stage Notes" → "Deal Stage Notes"

───────────────────────────────────────────────────

PIPELINES
─────────
  ✚ Only in Sandbox (+1)
    └─ deals: "Enterprise Pipeline" (8 stages)

  ✓ Same in both (3)
    ├─ deals: "Sales Pipeline"
    ├─ tickets: "Support Pipeline"
    └─ tickets: "Escalation Pipeline"

───────────────────────────────────────────────────

CUSTOM OBJECTS
──────────────
  ✚ Only in Sandbox (+1)
    └─ subscriptions (8 properties)

  ✓ Same in both (1)
    └─ vehicles

───────────────────────────────────────────────────

ASSOCIATION LABELS
──────────────────
  ✓ All labels match (5)

───────────────────────────────────────────────────

ACTIONS
───────
[Download Diff JSON]  [Export to GitHub]  [Compare Again]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Need help syncing these environments?
  → concret.io/hubspot-migration
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Diff JSON Export Structure

```json
{
  "meta": {
    "comparedAt": "2026-01-16T14:45:00Z",
    "toolVersion": "1.0.0",
    "portalA": {
      "id": "12345",
      "name": "production"
    },
    "portalB": {
      "id": "67890",
      "name": "dev-sandbox"
    }
  },
  "summary": {
    "totalDifferences": 7,
    "onlyInA": 1,
    "onlyInB": 5,
    "modified": 1
  },
  "diff": {
    "properties": {
      "onlyInA": ["contacts.legacy_field_deprecated"],
      "onlyInB": ["contacts.lead_score_v2", "deals.custom_discount_reason", "companies.territory_code"],
      "modified": [
        {
          "name": "deals.deal_stage_notes",
          "field": "label",
          "valueA": "Stage Notes",
          "valueB": "Deal Stage Notes"
        }
      ],
      "same": ["contacts.email", "contacts.firstname", "..."]
    },
    "pipelines": {
      "onlyInA": [],
      "onlyInB": ["deals.Enterprise Pipeline"],
      "modified": [],
      "same": ["deals.Sales Pipeline", "tickets.Support Pipeline"]
    },
    "schemas": {
      "onlyInA": [],
      "onlyInB": ["subscriptions"],
      "modified": [],
      "same": ["vehicles"]
    },
    "associations": {
      "onlyInA": [],
      "onlyInB": [],
      "modified": [],
      "same": ["contact-company.Primary", "contact-deal.Decision Maker"]
    }
  },
  "fullScanA": { "...full scan data for portal A..." },
  "fullScanB": { "...full scan data for portal B..." }
}
```

### Diff Logic

| Asset | Match Key | Fields Compared |
|-------|-----------|-----------------|
| Properties | `name` | label, type, fieldType, options, groupName |
| Pipelines | `label` | stages (count, names, order, metadata) |
| Schemas | `name` | properties, labels, associations |
| Associations | `fromObject + toObject + label` | typeId |

---

## Technical Architecture

### Stack

| Component | Choice | Reason |
|-----------|--------|--------|
| Framework | Next.js 15 | Fast, serverless-ready |
| Hosting | Vercel | Free tier, easy deploy |
| Auth | HubSpot OAuth | No tokens, secure |
| Storage | Session-based (for comparison) | Cache first scan during compare flow |
| GitHub | Optional OAuth | For git export feature |

### API Calls Required

| Endpoint | Purpose | Count |
|----------|---------|-------|
| `GET /crm/v3/properties/contacts` | Contact properties | 1 |
| `GET /crm/v3/properties/companies` | Company properties | 1 |
| `GET /crm/v3/properties/deals` | Deal properties | 1 |
| `GET /crm/v3/properties/tickets` | Ticket properties | 1 |
| `GET /crm/v3/properties/{objectType}/groups` | Property groups (x4) | 4 |
| `GET /crm/v3/schemas` | Custom object schemas | 1 |
| `GET /crm/v3/pipelines/deals` | Deal pipelines | 1 |
| `GET /crm/v3/pipelines/tickets` | Ticket pipelines | 1 |
| `GET /crm/v4/associations/.../labels` | Association labels | 2-4 |
| **Total** | | **13-17** |

**Rate limit safe:** 100 requests/10 seconds allowed, we use <20.

### OAuth Scopes Required

```
crm.schemas.read
crm.objects.contacts.read
crm.objects.companies.read
crm.objects.deals.read
crm.objects.tickets.read
```

### File Structure

```
hubspot-scanner/
├── app/
│   ├── page.tsx                    # Landing page (both CTAs)
│   ├── scan/page.tsx               # Single scan results
│   ├── compare/page.tsx            # Compare flow + results
│   └── api/
│       ├── auth/
│       │   ├── hubspot/route.ts    # HubSpot OAuth callback
│       │   └── github/route.ts     # GitHub OAuth
│       ├── scan/route.ts           # Run scan
│       ├── compare/route.ts        # Run diff
│       └── export/route.ts         # Generate JSON/diff export
├── lib/
│   ├── hubspot.ts                  # HubSpot API client
│   ├── scanner.ts                  # Scan logic
│   ├── diff.ts                     # Diff algorithm
│   ├── cache.ts                    # Session-based scan caching
│   └── report.ts                   # Report generation
├── components/
│   ├── LandingCTA.tsx              # Two-button landing
│   ├── ScanReport.tsx              # Single scan report
│   ├── CompareReport.tsx           # Comparison report
│   ├── DiffSection.tsx             # Diff display component
│   └── ExportOptions.tsx           # Export buttons
└── public/
    └── og-image.png                # Social preview
```

---

## Pages

### 1. Landing Page (`/`)

**Content:**
- Headline: "HubSpot Sandbox Migration Scanner"
- Subhead: "Scan your portal or compare two environments"

**Two CTAs:**
```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  [Scan Single Portal]     [Compare Two Portals]             │
│                                                             │
│  Inventory your sandbox     See what's different between    │
│  configuration              Production and Sandbox          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

- Brief explainer (3 bullets max)
- Footer: concret.io branding

**No login required** - OAuth is the only auth.

### 2. Single Scan Results (`/scan`)

**Content:**
- Full inventory report
- Export buttons (JSON, GitHub)
- "Scan another portal" link
- CTA banner at bottom

### 3. Compare Flow (`/compare`)

**Step 1:** After first portal connected
- Show preview of first scan
- "Now connect your second portal" button

**Step 2:** After second portal connected
- Full comparison report
- Export buttons (Diff JSON, GitHub)
- "Compare again" link
- CTA banner at bottom

---

## Lead Capture

### Primary Flow (Frictionless)

- No email required to use tool
- Full report shown immediately after scan
- CTA at bottom: "Need help? Contact us"

### Email Capture (Optional)

After scan completes, show option:

```
┌─────────────────────────────────────────────┐
│  📧 Email me this report                    │
│                                             │
│  [email@company.com        ] [Send]         │
│                                             │
│  We'll send the full JSON + PDF summary.    │
│  No spam, just your report.                 │
└─────────────────────────────────────────────┘
```

**What we capture:**
- Email address
- Portal ID
- Complexity rating
- Property/pipeline counts

**Follow-up opportunity:** Can email "Deadline reminder: 2 weeks left" closer to March 16.

---

## Error Handling

| Error | User Message |
|-------|--------------|
| OAuth denied | "Please grant access to scan your portal" |
| Token expired | "Session expired. Please reconnect HubSpot" |
| Rate limited | "HubSpot is busy. Retrying in 5 seconds..." |
| API error | "Couldn't fetch [X]. Partial results shown." |
| No sandbox | "This appears to be a production portal. Scanner works on any portal type." |

---

## Build Breakdown

| Task | Hours |
|------|-------|
| Project setup (Next.js, Vercel) | 0.5 |
| HubSpot OAuth flow (multi-portal) | 2.0 |
| API client + scan logic | 2.0 |
| Single scan report UI | 1.5 |
| Diff algorithm (properties, pipelines, schemas) | 2.0 |
| Comparison report UI | 1.5 |
| Scan result caching (for compare flow) | 1.0 |
| JSON export (single + diff) | 0.5 |
| GitHub export | 1.0 |
| Email capture + send report | 1.0 |
| Error handling + polish | 1.0 |
| Landing page (both flows) | 1.0 |
| **Total** | **16.0** |

---

## Launch Checklist

**Core:**
- [ ] Vercel project created
- [ ] HubSpot OAuth app registered
- [ ] GitHub OAuth app registered
- [ ] Environment variables configured

**Single Scan Flow:**
- [ ] Landing page with both CTAs
- [ ] HubSpot OAuth flow working
- [ ] Single scan returns accurate results
- [ ] Single scan report displays correctly

**Compare Flow:**
- [ ] Multi-portal OAuth working (sequential)
- [ ] First scan caches correctly
- [ ] Second scan triggers diff
- [ ] Diff algorithm accurate (properties, pipelines, schemas)
- [ ] Comparison report displays correctly

**Export & Capture:**
- [ ] JSON export works (single + diff)
- [ ] GitHub export works (single + diff)
- [ ] Email capture + send works

**Polish:**
- [ ] Error states handled
- [ ] CTA links to concret.io
- [ ] OG image for social sharing
- [ ] Blog post updated with tool link

---

## Decisions

| Question | Decision |
|----------|----------|
| Domain | Likely subdomain or separate domain (TBD) |
| GitHub export | ✅ Include in MVP |
| Email capture | ✅ Optional "email me this report" |
| Analytics | Light tracking (scan count, complexity distribution) |
| Environment limit | 2 environments max (covers 95% of use cases) |
| Diff export | ✅ Include in JSON/GitHub export |

---

## Post-Launch (Phase 2 Options)

- Add restore functionality
- Scheduled scan reminders (email before deadline)
- Workflow scan when v4 API stabilizes
- Support >2 environments (if demand exists)
