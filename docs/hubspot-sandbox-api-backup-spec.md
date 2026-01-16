# HubSpot Sandbox Configuration Backup - API Reference

**Created:** 2026-01-16  
**Purpose:** Technical API reference for implementing the HubSpot sandbox backup solution  
**Scope:** HubSpot API v3/v4 endpoints, authentication, rate limits, and payload specifications  
**Implementation:** See `hubspot-sandbox-backup-skill-spec.md` for architecture and implementation plan

---

## API Capabilities Matrix

### What CAN Be Backed Up

| Asset Type | API | Endpoint | Method | Status | Notes |
|------------|-----|----------|--------|--------|-------|
| Properties | Properties v3 | `/crm/v3/properties/{objectType}` | GET/POST | Stable | Full schema export |
| Property Groups | Properties v3 | `/crm/v3/properties/{objectType}/groups` | GET/POST | Stable | Grouping metadata |
| Custom Objects | Schemas v3 | `/crm/v3/schemas` | GET/POST | Stable | Schema definitions |
| Custom Object Schema | Schemas v3 | `/crm/v3/schemas/{objectTypeId}` | GET/PATCH | Stable | Individual schema |
| Pipelines | Pipelines v3 | `/crm/v3/pipelines/{objectType}` | GET/POST | Stable | Deal/Ticket/Custom |
| Pipeline Stages | Pipelines v3 | `/crm/v3/pipelines/{objectType}/{pipelineId}/stages` | GET/POST | Stable | Stage definitions |
| Workflows | Automation v4 | `/automation/v4/flows` | GET/POST | **BETA** | Full workflow JSON |
| Single Workflow | Automation v4 | `/automation/v4/flows/{flowId}` | GET/PUT | **BETA** | Individual workflow |
| Association Labels | Associations v4 | `/crm/v4/associations/{fromObject}/{toObject}/labels` | GET/POST | Stable | Custom labels only |
| Association Definitions | Associations v4 | `/crm/v4/associations/definitions/configurations/all` | GET | Stable | User-defined only |

### What CANNOT Be Backed Up

| Asset Type | Reason | Workaround |
|------------|--------|------------|
| Forms | No export/import API for form definitions | Manual recreation or Datawarehouse.io |
| Lists/Segments | Complex filter logic not portable via API | Manual recreation |
| Marketing Emails | No template definition export API | Manual recreation |
| Workflow Folders | Not exposed in v4 API | N/A |
| Workflow Access Controls | Not exposed in v4 API | Manual configuration |
| Workflow Brand/Campaign Labels | Not exposed in v4 API | Manual configuration |
| Connected Apps | Requires OAuth re-authentication | Manual reinstall |
| Private App Tokens | Security - tokens not retrievable | Generate new tokens |
| HubSpot-Defined Properties | Cannot be modified | N/A (system properties) |

---

## Detailed API Specifications

### 1. Properties API (Stable)

**Documentation:** https://developers.hubspot.com/docs/reference/api/crm/properties

**Supported Object Types:**
- `contacts`, `companies`, `deals`, `tickets`
- `products`, `line_items`, `quotes`
- Custom object type IDs (e.g., `2-123456`)

#### Export All Properties for Object Type

```http
GET /crm/v3/properties/{objectType}
Authorization: Bearer {access_token}
```

**Response Structure:**
```json
{
  "results": [
    {
      "name": "my_custom_property",
      "label": "My Custom Property",
      "type": "string",
      "fieldType": "text",
      "description": "Description here",
      "groupName": "contactinformation",
      "options": [],
      "displayOrder": 1,
      "hasUniqueValue": false,
      "hidden": false,
      "formField": true,
      "calculated": false,
      "externalOptions": false,
      "createdAt": "2024-01-15T10:30:00Z",
      "updatedAt": "2024-01-15T10:30:00Z"
    }
  ]
}
```

#### Create Property

```http
POST /crm/v3/properties/{objectType}
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "name": "my_custom_property",
  "label": "My Custom Property",
  "type": "string",
  "fieldType": "text",
  "groupName": "contactinformation",
  "description": "Description here"
}
```

#### Export Property Groups

```http
GET /crm/v3/properties/{objectType}/groups
Authorization: Bearer {access_token}
```

**Response:**
```json
{
  "results": [
    {
      "name": "contactinformation",
      "label": "Contact Information",
      "displayOrder": 0
    }
  ]
}
```

### 2. Custom Objects Schema API (Stable)

**Documentation:** https://developers.hubspot.com/docs/api/crm/crm-custom-objects

#### Export All Custom Object Schemas

```http
GET /crm/v3/schemas
Authorization: Bearer {access_token}
```

**Response Structure:**
```json
{
  "results": [
    {
      "id": "2-123456",
      "objectTypeId": "2-123456",
      "name": "cars",
      "labels": {
        "singular": "Car",
        "plural": "Cars"
      },
      "primaryDisplayProperty": "car_name",
      "secondaryDisplayProperties": ["make", "model"],
      "searchableProperties": ["car_name", "vin"],
      "requiredProperties": ["car_name"],
      "properties": [
        {
          "name": "car_name",
          "label": "Car Name",
          "type": "string",
          "fieldType": "text"
        }
      ],
      "associatedObjects": ["CONTACT", "COMPANY"],
      "createdAt": "2024-01-15T10:30:00Z",
      "updatedAt": "2024-01-15T10:30:00Z"
    }
  ]
}
```

#### Create Custom Object Schema

```http
POST /crm/v3/schemas
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "name": "cars",
  "labels": {
    "singular": "Car",
    "plural": "Cars"
  },
  "primaryDisplayProperty": "car_name",
  "requiredProperties": ["car_name"],
  "properties": [
    {
      "name": "car_name",
      "label": "Car Name",
      "type": "string",
      "fieldType": "text"
    }
  ],
  "associatedObjects": ["CONTACT"]
}
```

### 3. Pipelines API (Stable)

**Documentation:** https://developers.hubspot.com/docs/reference/api/crm/pipelines

**Supported Object Types:**
- `deals`, `tickets`
- Custom object type IDs

#### Export All Pipelines

```http
GET /crm/v3/pipelines/{objectType}
Authorization: Bearer {access_token}
```

**Response Structure:**
```json
{
  "results": [
    {
      "id": "default",
      "label": "Sales Pipeline",
      "displayOrder": 0,
      "stages": [
        {
          "id": "appointmentscheduled",
          "label": "Appointment Scheduled",
          "displayOrder": 0,
          "metadata": {
            "probability": "0.2",
            "ticketState": "OPEN"
          }
        },
        {
          "id": "closedwon",
          "label": "Closed Won",
          "displayOrder": 5,
          "metadata": {
            "probability": "1.0",
            "ticketState": "CLOSED"
          }
        }
      ],
      "createdAt": "2024-01-15T10:30:00Z",
      "updatedAt": "2024-01-15T10:30:00Z"
    }
  ]
}
```

#### Create Pipeline

```http
POST /crm/v3/pipelines/{objectType}
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "label": "Enterprise Sales",
  "displayOrder": 1,
  "stages": [
    {
      "label": "Discovery",
      "displayOrder": 0,
      "metadata": {
        "probability": "0.1"
      }
    }
  ]
}
```

### 4. Workflows API v4 (PUBLIC BETA)

**Documentation:** https://developers.hubspot.com/docs/guides/api/automation/workflows-v4

**Required Scope:** `automation`

> **WARNING:** This API is in public beta. Endpoints and response formats may change.

#### Export All Workflows (Summary)

```http
GET /automation/v4/flows
Authorization: Bearer {access_token}
```

**Response (summary only):**
```json
{
  "results": [
    {
      "id": "619727002",
      "isEnabled": true,
      "objectTypeId": "0-1",
      "revisionId": "1"
    }
  ]
}
```

#### Export Single Workflow (Full Definition)

```http
GET /automation/v4/flows/{flowId}
Authorization: Bearer {access_token}
```

**Response (full workflow JSON):**
```json
{
  "id": "619727002",
  "revisionId": "1",
  "name": "Lead Nurture Sequence",
  "isEnabled": false,
  "objectTypeId": "0-1",
  "enrollmentCriteria": {
    "type": "FILTER_BRANCH",
    "filterBranch": {
      "filterBranchType": "OR",
      "filters": [...]
    }
  },
  "actions": [
    {
      "actionTypeId": "DELAY",
      "fields": {...}
    },
    {
      "actionTypeId": "SEND_EMAIL",
      "fields": {...}
    }
  ]
}
```

#### Batch Read Multiple Workflows

```http
POST /automation/v4/flows/batch/read
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "inputs": [
    { "flowId": "619727002", "type": "FLOW_ID" },
    { "flowId": "617969780", "type": "FLOW_ID" }
  ]
}
```

#### Create/Update Workflow

```http
PUT /automation/v4/flows/{flowId}
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "revisionId": "2",
  "name": "Lead Nurture Sequence",
  "isEnabled": false,
  ...
}
```

**Known Limitations:**
- Custom code action steps may not be fully exportable/importable
- Workflow must be created as disabled (`isEnabled: false`)
- `revisionId` must be incremented on updates

### 5. Associations API v4 (Stable)

**Documentation:** https://developers.hubspot.com/docs/api-reference/crm-associations-v4/guide

#### Export Custom Association Labels

```http
GET /crm/v4/associations/{fromObjectType}/{toObjectType}/labels
Authorization: Bearer {access_token}
```

**Response:**
```json
{
  "results": [
    {
      "category": "USER_DEFINED",
      "typeId": 35,
      "label": "Primary Contact"
    },
    {
      "category": "USER_DEFINED",
      "typeId": 36,
      "label": "Billing Contact"
    }
  ]
}
```

#### Export All User-Defined Association Schemas

```http
GET /crm/v4/associations/definitions/configurations/all
Authorization: Bearer {access_token}
```

> **Note:** This endpoint only returns user-defined labels. HubSpot system labels (CONTACT_TO_COMPANY, etc.) are not included.

---

## Authentication

### OAuth 2.0 (Recommended for Production)

**Required Scopes:**
- `crm.schemas.read` - Read custom object schemas
- `crm.schemas.write` - Create/update custom object schemas
- `crm.objects.custom.read` - Read custom object records
- `crm.objects.custom.write` - Create custom object records
- `automation` - Read/write workflows (v4 API)

### Private App Access Token (Simpler for Development)

1. Go to HubSpot Settings > Integrations > Private Apps
2. Create app with required scopes
3. Copy access token

```bash
export HUBSPOT_ACCESS_TOKEN="pat-na1-xxxxxxxx"
```

---

## Recommended File Structure for Git Backup

```
hubspot-config-backup/
├── README.md
├── config.json                    # Portal ID, backup metadata
├── properties/
│   ├── contacts.json
│   ├── companies.json
│   ├── deals.json
│   ├── tickets.json
│   └── custom/
│       └── 2-123456.json          # Custom object properties
├── schemas/
│   └── custom-objects.json        # All custom object schemas
├── pipelines/
│   ├── deals.json
│   ├── tickets.json
│   └── custom/
│       └── 2-123456.json          # Custom object pipelines
├── workflows/
│   ├── index.json                 # Workflow summary list
│   └── flows/
│       ├── 619727002.json         # Individual workflow definitions
│       └── 617969780.json
├── associations/
│   ├── labels/
│   │   ├── contacts-companies.json
│   │   └── contacts-deals.json
│   └── definitions.json           # All user-defined association schemas
└── metadata/
    ├── export-log.json            # Timestamp, portal ID, user
    └── schema-version.json        # Track API versions used
```

---

## Agent Skill Architecture

### Skill Capabilities

```yaml
skill_name: hubspot-sandbox-backup
version: 1.0.0
description: Export and restore HubSpot CRM configuration to/from git

capabilities:
  - export_properties
  - export_schemas
  - export_pipelines
  - export_workflows
  - export_associations
  - restore_properties
  - restore_schemas
  - restore_pipelines
  - restore_workflows
  - restore_associations
  - diff_configurations
  - validate_backup

inputs:
  - hubspot_access_token (required)
  - portal_id (required)
  - output_directory (default: ./hubspot-backup)
  - object_types (default: all)

outputs:
  - JSON files per asset type
  - Export log with timestamps
  - Validation report
```

### Example Skill Commands

```bash
# Export all configuration
/hubspot-backup export --portal=sandbox --output=./backup

# Export specific object types
/hubspot-backup export --types=properties,pipelines

# Restore to new sandbox
/hubspot-backup restore --portal=new-sandbox --input=./backup

# Diff two configurations
/hubspot-backup diff --source=./backup-v1 --target=./backup-v2

# Validate backup completeness
/hubspot-backup validate --input=./backup
```

### Workflow for Sandbox Refresh

```
1. [Export] Backup current sandbox configuration to git
   └── /hubspot-backup export --portal=sandbox

2. [Git] Commit and tag the backup
   └── git commit -m "Sandbox backup before refresh"
   └── git tag sandbox-backup-2026-01-16

3. [HubSpot UI] Delete sandbox and create new one
   └── Settings > Sandboxes > Delete > Build new standard sandbox

4. [Restore] Apply configuration to new sandbox
   └── /hubspot-backup restore --portal=new-sandbox --input=./backup

5. [Validate] Verify restoration
   └── /hubspot-backup validate --portal=new-sandbox --expected=./backup

6. [Manual] Reconnect private apps, reinstall public apps
```

---

## Implementation Notes

### Rate Limits

| Tier | Limit | Daily Cap |
|------|-------|-----------|
| Professional | 100 requests/10 seconds | 650,000 |
| Enterprise | 100 requests/10 seconds | 1,000,000 |

**Recommendation:** Implement exponential backoff and respect `Retry-After` headers.

### Error Handling

Common errors to handle:
- `401 Unauthorized` - Token expired or invalid scope
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Object/property doesn't exist
- `409 Conflict` - Property name already exists (on restore)
- `429 Too Many Requests` - Rate limited

### Restore Order (Dependencies)

When restoring, follow this order to handle dependencies:

1. **Property Groups** - Must exist before properties reference them
2. **Properties** - Standard objects first, then custom
3. **Custom Object Schemas** - Creates the object type
4. **Custom Object Properties** - Additional properties for custom objects
5. **Pipelines** - Depends on object types existing
6. **Association Labels** - Depends on both object types existing
7. **Workflows** - Last, may reference all of the above

### Idempotency Considerations

- **Properties:** Check if exists before creating (use `name` as key)
- **Pipelines:** Check if label matches before creating
- **Workflows:** Use PUT for updates, track by `id`
- **Schemas:** Cannot delete, only update (careful with this)

---

## Known Limitations & Caveats

### Workflows v4 API (Beta)

1. **Custom code steps** - Code content may not be fully preserved
2. **Referenced assets** - Email templates, lists referenced by ID (must exist in target)
3. **Enrollment triggers** - Some trigger types may have portability issues
4. **API stability** - Endpoints may change during beta

### Properties

1. **Calculated properties** - Formulas may reference other properties by name
2. **External options** - Properties using external option sources need reconfiguration
3. **HubSpot-defined** - Cannot create/modify system properties

### Custom Objects

1. **Object limits** - Enterprise: 10 custom objects max
2. **Property limits** - 1,000 properties per object max
3. **Cannot delete schemas** - Only archive (affects naming)

### General

1. **Portal IDs differ** - New sandbox = new Portal ID (breaks hardcoded references)
2. **Timestamps reset** - `createdAt` will reflect restore time, not original
3. **No transaction support** - Partial failures possible during restore

---

## Alternative: Commercial Solutions

If building custom tooling is impractical:

### Datawarehouse.io Portal Migration Toolkit

- **URL:** https://datawarehouse.io/product/hubspot-developer-sandbox-portal-migration-toolkit/
- **Features:** Schema replication, data migration, portal sync
- **Certification:** HubSpot certified, SOC 2 compliant
- **Use case:** Teams without developer resources

### HubSpot Native (Partial)

- **Deploy to Production:** Handles new assets sandbox → production
- **Sync from Production:** Initial setup only, no resync
- **Limitations:** One-way, no version control, no full backup

---

## References

### Official Documentation

- [Properties API](https://developers.hubspot.com/docs/reference/api/crm/properties)
- [Custom Objects API](https://developers.hubspot.com/docs/api/crm/crm-custom-objects)
- [Pipelines API](https://developers.hubspot.com/docs/reference/api/crm/pipelines)
- [Automation v4 API](https://developers.hubspot.com/docs/guides/api/automation/workflows-v4)
- [Associations v4 API](https://developers.hubspot.com/docs/api-reference/crm-associations-v4/guide)
- [Deploy to Production](https://knowledge.hubspot.com/account-management/deploy-sandbox-changes-to-production)
- [Assets Eligible for Deployment](https://knowledge.hubspot.com/account-management/assets-eligible-to-be-deployed-to-production)

### Community Resources

- [HubSpot Community: CI/CD for HubSpot CRM](https://community.hubspot.com/t5/APIs-Integrations/Configuration-deployment-automation-CI-CD-for-Hubspot-CRM/m-p/501662)
- [HubSpot Community: Workflow API Limitations](https://community.hubspot.com/t5/APIs-Integrations/Add-code-into-workflow-step-using-API/m-p/991237)
- [GitHub: HubSpot-Workflow-API-GPT](https://github.com/oliv-j/HubSpot-Workflow-API-GPT)

### HubSpot Changelog

- [Legacy Sandboxes Sunset Announcement](https://developers.hubspot.com/changelog/legacy-standard-sandboxes-sunset-whats-changing-how-to-prepare-faq)
- [December 2025 Developer Rollup](https://developers.hubspot.com/changelog/december-2025-developer-rollup)
