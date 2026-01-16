# Story 06: Landing Page

**Epic:** Single Portal Scan | **Depends on:** 01

## Task

Create landing page with two CTAs for scan and compare flows.

## Implementation

### `src/app/page.tsx`

```tsx
export default function Home() {
  return (
    <main className="min-h-screen flex flex-col items-center justify-center p-8">
      <h1 className="text-4xl font-bold mb-4">
        HubSpot Sandbox Migration Scanner
      </h1>
      <p className="text-xl text-gray-600 mb-8">
        Scan your portal or compare two environments
      </p>

      <div className="flex gap-4 mb-12">
        <a href="/api/auth/hubspot/start?flow=scan"
           className="btn-primary">
          Scan Single Portal
        </a>
        <a href="/api/auth/hubspot/start?flow=compare"
           className="btn-secondary">
          Compare Two Portals
        </a>
      </div>

      <ul className="text-gray-600 space-y-2">
        <li>Inventory all custom properties, pipelines, and schemas</li>
        <li>Get a migration complexity rating</li>
        <li>Export to JSON or GitHub</li>
      </ul>

      <footer className="absolute bottom-4 text-gray-400">
        Built by concret.io
      </footer>
    </main>
  );
}
```

### UI Requirements

- Clean, minimal design
- Two prominent CTAs side by side
- "Scan Single Portal" = primary button
- "Compare Two Portals" = secondary button
- 3 bullet points explaining what the tool does
- Footer with concret.io branding

## Acceptance

- Page loads at `/`
- Both buttons initiate correct OAuth flows
- Responsive on mobile
- Clean, professional appearance
