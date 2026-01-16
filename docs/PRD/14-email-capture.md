# Story 14: Email Capture

**Epic:** Polish & Launch | **Depends on:** 07

## Task

Optional email capture to send report to user.

## Implementation

### Email Service

Use Resend (free tier: 3000 emails/month):
```bash
npm install resend
```

### `src/app/api/email/route.ts`

```typescript
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

export async function POST(request: NextRequest) {
  const { email, scanResult, type } = await request.json();

  const subject = type === 'diff'
    ? `HubSpot Environment Comparison - ${scanResult.meta.portalA.name} vs ${scanResult.meta.portalB.name}`
    : `HubSpot Scan Report - ${scanResult.meta.portalName}`;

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

  // Log for follow-up opportunity
  console.log('Email captured:', {
    email,
    portalId: scanResult.meta.portalId,
    complexity: scanResult.summary.complexity,
  });

  return NextResponse.json({ success: true });
}
```

### UI Component

```tsx
function EmailCapture({ scanResult, type }) {
  const [email, setEmail] = useState('');
  const [sent, setSent] = useState(false);

  if (sent) {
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
        />
        <button onClick={handleSend} className="btn-primary">
          Send
        </button>
      </div>
      <p className="text-sm text-gray-500 mt-2">
        We'll send the full JSON report. No spam, just your report.
      </p>
    </div>
  );
}
```

## Data Captured

For follow-up opportunity:
- Email address
- Portal ID
- Complexity rating
- Property/pipeline counts
- Scan timestamp

## Acceptance

- Email input is optional (not blocking)
- Report sends with JSON attachment
- Success confirmation shown
- Email validates before sending
- Clear "no spam" messaging
