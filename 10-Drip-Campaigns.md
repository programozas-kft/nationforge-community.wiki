# Drip Campaigns

**Drip campaigns** (automated email sequences) send a pre-defined series of emails to enrolled contacts at set intervals â€” without any manual intervention after setup.

## How It Works

1. Create a drip campaign and define its steps
2. Each step has a subject, sender, HTML/Markdown content and a **delay in days** from the previous step
3. Enrol contacts manually or via a trigger
4. The `drip:process` Artisan command runs every 15 minutes, finds due enrollments and sends the next step automatically

## Triggers

| Trigger | When contacts are enrolled |
|---------|---------------------------|
| Manual | Admin clicks "Enrol" on a contact or group |
| Group join | Contact is added to a specific group |
| Tag added | A specific tag is applied to a contact |

## Campaign Steps

| Field | Notes |
|-------|-------|
| Position | Step order (1, 2, 3 â€¦) |
| Delay (days) | Days after the previous step (Step 1: days after enrolment) |
| Subject | Email subject |
| Sender name | Displayed "From" name |
| Content | HTML / Markdown |

## Enrollment Statuses

| Status | Meaning |
|--------|---------|
| Active | Enrolled and receiving steps |
| Completed | All steps sent |
| Cancelled | Manually removed or contact unsubscribed |

## Statistics (per campaign)

| Card | Description |
|------|-------------|
| Active enrollments | Currently enrolled contacts |
| Completed | Contacts who received all steps |
| Cancelled | Removed enrollments |
| Total steps sent | Aggregate email count |

Individual send records include `opened_at` and `clicked_at` tracking (since v1.22.0).

## Managing Enrollments

- View all enrolled contacts in the campaign detail page
- Remove a single contact from a campaign (sets status to Cancelled)
- Pause / resume the entire campaign with one click

## Navigation

`Admin â†’ Drip Campaigns`

## Related

- [Email Campaigns](09-Email-Campaigns) â€” one-off bulk emails
- [Contacts](02-Contacts) â€” recipient management
- [Audit Log](12-Audit-Log) â€” enrolment events are logged
