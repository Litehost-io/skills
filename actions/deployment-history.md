# Deployment History

List versions available under the effective plan. The live version counts toward the limit of 5 versions on Starter, 10 on Pro (including the trial) and 20 on Agency or legacy Scale. The active version comes first. Saved versions follow in descending version order. After rollback, a higher version number may be saved. Read the status field to identify the live version. Restore in dashboard Settings > Versions.

## Endpoint

```
GET /v1/projects/{projectId}/status
```

## Paid plan required

This endpoint is NOT available on the free tier. If the user is on the `free` plan, the API returns `403 FREE_TIER_RESTRICTED`. Direct them to upgrade at https://litehost.io/dashboard.

## Parameters

| Field | Type | Required | Description |
|---|---|---|---|
| projectId | uuid | yes | Path parameter. |

## Example

```bash
curl https://connect.litehost.io/v1/projects/{projectId}/status \
  -H "Authorization: Bearer $LITEHOST_API_KEY"
```

## Success Response (200)

```json
{
  "status": "success",
  "data": [
    {
      "deploymentId": "dep_v1",
      "version": 1,
      "status": "active",
      "sizeBytes": 204800,
      "createdAt": "..."
    },
    {
      "deploymentId": "dep_v2",
      "version": 2,
      "status": "ready",
      "sizeBytes": 198400,
      "createdAt": "..."
    }
  ]
}
```

`status` values: `active` (currently live), `ready` (saved version).

## Error Handling

| Status | Action |
|---|---|
| 401 | Follow `utils/auth.md`. |
| 403 | Free-tier restricted. Requires paid plan. Tell user to upgrade. |
| 404 | Project not found. Verify the ID or list projects. |
