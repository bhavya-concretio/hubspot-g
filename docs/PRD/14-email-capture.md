# Story 14: Email Capture

**Epic:** Polish & Launch | **Depends on:** 07

## Task

Optional email capture to send report to user. Store lead data in Vercel KV for follow-up.

## Implementation

### `src/app/api/email/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { Resend } from 'resend';
import { kv } from '@vercel/kv';

const resend = new Resend(process.env.RESEND_API_KEY);

export async function POST(request: NextRequest) {
  const { email, scanResult, type } = await request.json();

  // Validate email
  if (!email || !email.includes('@')) {
    return NextResponse.json({ error: 'Invalid email' }, { status: 400 });
  }

  const subject = type === 'diff'
    ? `HubSpot Environment Comparison - ${scanResult.meta.portalA.name} vs ${scanResult.meta.portalB.name}`
    : `HubSpot Scan Report - ${scanResult.meta.portalName}`;

  // Send email with report
  await resend.emails.send({
    from: 'HubSpot Scanner <scanner@concret.io>',
    to: email,
    subject,
    html: generateEmailHTML(scanResult, type),
    attachments: [{
      filename: 'report.json',
      content: Buffer.from(JSON.stringify(scanResult, null, 2)),
    }],
  });

  // Store lead data in Vercel KV for follow-up
  const leadId = `lead:${Date.now()}`;
  const leadData = {
    email,
    portalId: type === 'diff' ? scanResult.meta.portalA.id : scanResult.meta.portalId,
    complexity: type === 'diff' ? null : scanResult.summary.complexity,
    totalProperties: type === 'diff' ? null : scanResult.summary.totalProperties,
    type,
    capturedAt: new Date().toISOString(),
  };

  await kv.set(leadId, JSON.stringify(leadData));
  // Also add to a list for easy retrieval
  await kv.lpush('leads', leadId);

  return NextResponse.json({ success: true });
}

function generateEmailHTML(scanResult: any, type: string): string {
  if (type === 'diff') {
    return `
      <h1>HubSpot Environment Comparison</h1>
      <p>Comparing ${scanResult.meta.portalA.name} and ${scanResult.meta.portalB.name}</p>
      <p>Total differences: ${scanResult.summary.totalDifferences}</p>
      <p>See attached JSON for full details.</p>
      <hr>
      <p>Need help syncing? <a href="https://concret.io/hubspot-migration">Contact us</a></p>
    `;
  }

  return `
    <h1>HubSpot Scan Report</h1>
    <p>Portal: ${scanResult.meta.portalName} (${scanResult.meta.portalId})</p>
    <h2>Summary</h2>
    <ul>
      <li>Complexity: ${scanResult.summary.complexity.toUpperCase()}</li>
      <li>Custom Properties: ${scanResult.summary.totalProperties}</li>
      <li>Pipelines: ${scanResult.summary.totalPipelines}</li>
      <li>Custom Objects: ${scanResult.summary.totalCustomObjects}</li>
    </ul>
    <p>See attached JSON for full details.</p>
    <hr>
    <p>Migration looks complex? <a href="https://concret.io/hubspot-migration">We can help</a></p>
  `;
}
```

### UI Component

```tsx
'use client';

import { useState } from 'react';

export function EmailCapture({ scanResult, type }: { scanResult: any; type: 'scan' | 'diff' }) {
  const [email, setEmail] = useState('');
  const [status, setStatus] = useState<'idle' | 'sending' | 'sent' | 'error'>('idle');

  const handleSend = async () => {
    if (!email || !email.includes('@')) return;

    setStatus('sending');
    try {
      const res = await fetch('/api/email', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email, scanResult, type }),
      });

      if (res.ok) {
        setStatus('sent');
      } else {
        setStatus('error');
      }
    } catch {
      setStatus('error');
    }
  };

  if (status === 'sent') {
    return <p className="text-green-600">Report sent to {email}</p>;
  }

  return (
    <div className="border p-4 rounded bg-gray-50">
      <p className="font-medium mb-2">Email me this report</p>
      <div className="flex gap-2">
        <input
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          placeholder="email@company.com"
          className="flex-1 border rounded px-3 py-2"
          disabled={status === 'sending'}
        />
        <button
          onClick={handleSend}
          disabled={status === 'sending' || !email}
          className="btn-primary disabled:opacity-50"
        >
          {status === 'sending' ? 'Sending...' : 'Send'}
        </button>
      </div>
      {status === 'error' && (
        <p className="text-red-600 text-sm mt-2">Failed to send. Please try again.</p>
      )}
      <p className="text-sm text-gray-500 mt-2">
        We'll send the full JSON report. No spam, just your report.
      </p>
    </div>
  );
}
```

## Data Captured (stored in Vercel KV)

| Field | Purpose |
|-------|---------|
| email | Follow-up contact |
| portalId | Identify customer |
| complexity | Qualify lead |
| totalProperties | Understand scope |
| capturedAt | Timing for deadline reminder |

## Acceptance

- Email input is optional (not blocking)
- Report sends with JSON attachment
- Lead data persisted in Vercel KV
- Success/error states shown
- Email validates before sending
- Clear "no spam" messaging
