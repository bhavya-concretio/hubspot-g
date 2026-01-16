# Story 15: CTA & Branding

**Epic:** Polish & Launch | **Depends on:** 07, 10

## Task

Add CTA banners and branding across all pages.

## Implementation

### CTA Banner Component

```tsx
function CTABanner({ variant = 'default' }) {
  const messages = {
    default: 'Migration looks complex? We can help.',
    compare: 'Need help syncing these environments?',
  };

  return (
    <div className="bg-gray-900 text-white p-6 text-center mt-8">
      <p className="text-lg mb-2">{messages[variant]}</p>
      <a
        href="https://concret.io/hubspot-migration"
        target="_blank"
        rel="noopener noreferrer"
        className="text-blue-400 hover:underline"
      >
        → concret.io/hubspot-migration
      </a>
    </div>
  );
}
```

### Placement

- Bottom of `/scan` page (single scan results)
- Bottom of `/compare` page (comparison results)
- Use `variant="compare"` on compare page

### OG Image

Create `public/og-image.png`:
- 1200x630px
- "HubSpot Sandbox Migration Scanner"
- "Scan your portal or compare environments"
- concret.io branding

### Metadata

```tsx
// src/app/layout.tsx
export const metadata = {
  title: 'HubSpot Sandbox Migration Scanner',
  description: 'Free tool to scan HubSpot portals and compare environments for migration readiness.',
  openGraph: {
    title: 'HubSpot Sandbox Migration Scanner',
    description: 'Scan your portal or compare two environments',
    images: ['/og-image.png'],
  },
  twitter: {
    card: 'summary_large_image',
  },
};
```

### Footer

```tsx
function Footer() {
  return (
    <footer className="text-center text-gray-500 py-4 mt-auto">
      Built by <a href="https://concret.io" className="underline">concret.io</a>
    </footer>
  );
}
```

## Acceptance

- CTA banner visible on all report pages
- Links open in new tab
- OG image shows correctly in social previews
- Footer on all pages
- Consistent branding throughout
