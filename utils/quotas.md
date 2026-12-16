# Quota Handling

ALWAYS call `GET /v1/user` and check both limits before creating or restoring a project:

- `data.quota.projects` — active (non-archived) project count vs limit
- `data.quota.storage` — published upload bytes across non-archived projects vs limit

If `unlimited` is `true` for a resource, skip that check. Archived projects do NOT count toward either limit.

## Replacing a file

Only the live upload of each non-archived project counts toward storage. This includes paused links. Saved versions take no quota. A replacement uses the existing project slot. Compute projected bytes as published bytes minus the outgoing live upload plus the incoming upload. A ZIP counts at its uploaded size. If a size is unknown, let the API check the limit.

A 5 MB file can replace another 5 MB file on a Free account with no other published content. Use the dashboard on Free. API replacement requires Starter or higher.

## When a limit is reached

- For `PROJECT_LIMIT_REACHED`, explain the current project count. Offer replacement only if the user wants to change the content at an existing URL.
- For `STORAGE_LIMIT_REACHED`, explain the projected size and suggest a smaller file. Deleting history cannot free quota.
- If more capacity is needed, discuss archiving an unused project or changing plans. Connect archiving requires a paid plan. Confirm which link may go offline before archiving anything.
