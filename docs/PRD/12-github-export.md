# Story 12: GitHub Export

**Epic:** Export Features | **Depends on:** 11

## Task

Commit scan/diff results to user's GitHub repository.

## Prerequisites

1. Create GitHub OAuth app at https://github.com/settings/developers
2. Callback URL: `{APP_URL}/api/auth/github`
3. Scopes needed: `repo` (to write files)

## Implementation

### `src/app/api/auth/github/route.ts`

```typescript
// OAuth callback for GitHub
// 1. Exchange code for access token
// 2. Store in session alongside HubSpot token
// 3. Redirect back to report page
```

### `src/app/api/export/github/route.ts`

```typescript
import { Octokit } from '@octokit/rest';

export async function POST(request: NextRequest) {
  const { repo, data, type } = await request.json();
  const session = await getSession();

  if (!session?.githubToken) {
    return NextResponse.json({ error: 'Not authenticated with GitHub' }, { status: 401 });
  }

  const octokit = new Octokit({ auth: session.githubToken });
  const [owner, repoName] = repo.split('/');

  const filename = type === 'diff'
    ? `hubspot-diff-${Date.now()}.json`
    : `hubspot-scan-${data.meta.portalId}-${Date.now()}.json`;

  const content = Buffer.from(JSON.stringify(data, null, 2)).toString('base64');

  await octokit.repos.createOrUpdateFileContents({
    owner,
    repo: repoName,
    path: `hubspot-backups/${filename}`,
    message: `HubSpot ${type === 'diff' ? 'comparison' : 'scan'} backup`,
    content,
  });

  return NextResponse.json({ success: true, path: `hubspot-backups/${filename}` });
}
```

### UI Component

```tsx
function GitHubExportButton({ data, type }) {
  const [repos, setRepos] = useState([]);
  const [selectedRepo, setSelectedRepo] = useState('');

  // 1. Check if GitHub connected
  // 2. If not, show "Connect GitHub" button → OAuth
  // 3. If connected, fetch user's repos
  // 4. Show repo selector dropdown
  // 5. "Export to GitHub" button commits file
}
```

## Acceptance

- Can OAuth with GitHub
- Can list user's repositories
- Can commit scan/diff to selected repo
- File appears in `hubspot-backups/` folder
- Commit message is descriptive
