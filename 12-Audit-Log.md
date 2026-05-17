# Audit Log

The **Audit Log** records every significant action performed in the system, providing full traceability for compliance and debugging.

## What Is Logged

| Category | Examples |
|----------|---------|
| Contacts | Created, updated, deleted, imported |
| Groups | Created, members added / removed |
| Events | Created, registrations, check-ins |
| Campaigns | Sent, scheduled, cancelled |
| Drip campaigns | Enrolled, steps sent, cancelled |
| Users | Invited, role changed, deactivated |
| Settings | Any configuration change |
| Auth | Login, logout, failed login attempts |

## Log Entry Fields

| Field | Description |
|-------|-------------|
| User | Who performed the action |
| Action | Type of action (created / updated / deleted / â€¦) |
| Model | Which entity was affected (Contact, Event, â€¦) |
| Record ID | The ID of the affected record |
| Changes | JSON diff â€” old value â†’ new value |
| IP address | Requester's IP |
| Timestamp | Exact date and time |

## Filtering

- Filter by **user**, **action type** or **date range**
- Results are paginated and sorted newest-first

## Exporting

The log can be exported to CSV for external audits or compliance reports.

## Navigation

`Admin â†’ Audit Log`

## Technical Notes

- Implemented via `App\Models\AuditLog` with `created_at` cast to `datetime` (no auto-timestamps)
- Logged automatically in controllers and model observers â€” no manual instrumentation needed per feature

## Related

- [Users](11-Users) â€” user management and roles
- [Settings](13-Settings) â€” system configuration changes appear in the log
