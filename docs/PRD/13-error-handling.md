# Story 13: Error Handling

**Epic:** Polish & Launch | **Depends on:** 07, 10

## Task

Handle all error states with user-friendly messages.

## Error States

| Error | Detection | User Message |
|-------|-----------|--------------|
| OAuth denied | Callback has `error` param | "Please grant access to scan your portal" |
| Token expired | 401 from HubSpot API | "Session expired. Please reconnect HubSpot" |
| Rate limited | 429 from HubSpot API | "HubSpot is busy. Retrying in 5 seconds..." |
| API error | 4xx/5xx from API | "Couldn't fetch {resource}. Partial results shown." |
| Network error | Fetch throws | "Network error. Please check your connection." |
| No properties | Empty scan result | "No custom properties found in this portal." |

## Implementation

### `src/lib/errors.ts`

```typescript
export class HubSpotError extends Error {
  constructor(
    public code: 'OAUTH_DENIED' | 'TOKEN_EXPIRED' | 'RATE_LIMITED' | 'API_ERROR' | 'NETWORK_ERROR',
    public userMessage: string,
    public retryable: boolean = false
  ) {
    super(userMessage);
  }
}

export const ERROR_MESSAGES = {
  OAUTH_DENIED: 'Please grant access to scan your portal',
  TOKEN_EXPIRED: 'Session expired. Please reconnect HubSpot',
  RATE_LIMITED: 'HubSpot is busy. Retrying in 5 seconds...',
  API_ERROR: "Couldn't fetch data. Partial results shown.",
  NETWORK_ERROR: 'Network error. Please check your connection.',
};
```

### Rate Limit Retry

```typescript
async function fetchWithRetry<T>(fn: () => Promise<T>, maxRetries = 3): Promise<T> {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (err) {
      if (err instanceof HubSpotError && err.code === 'RATE_LIMITED' && i < maxRetries - 1) {
        await new Promise(r => setTimeout(r, 5000));
        continue;
      }
      throw err;
    }
  }
  throw new HubSpotError('RATE_LIMITED', ERROR_MESSAGES.RATE_LIMITED);
}
```

### Error UI Component

```tsx
function ErrorBanner({ error }: { error: HubSpotError }) {
  return (
    <div className="bg-red-50 border border-red-200 p-4 rounded">
      <p className="text-red-800">{error.userMessage}</p>
      {error.retryable && (
        <button onClick={() => window.location.reload()}>
          Try Again
        </button>
      )}
    </div>
  );
}
```

## Acceptance

- All error states show user-friendly messages
- Rate limiting auto-retries with visible feedback
- Partial results shown when some APIs fail
- "Try Again" option for retryable errors
- No technical jargon shown to users
