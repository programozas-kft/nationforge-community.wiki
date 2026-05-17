# Email Campaigns

The **Email Campaigns** module lets you compose and send bulk emails (newsletters) to contacts, groups or saved filter segments.

## Creating a Campaign

| Field | Notes |
|-------|-------|
| Subject | Email subject line |
| Sender name | Displayed "From" name |
| Recipients | All contacts, one or more groups, or a saved segment |
| Content | Markdown editor â€” supports headings, lists, bold, images, links |
| Schedule | Send immediately or schedule for a future date/time |

## Personalisation Tokens

| Token | Replaced with |
|-------|--------------|
| `{{name}}` | Recipient's full name |
| `{{email}}` | Recipient's email address |

## Open & Click Tracking

Since **v1.22.0**, every sent email contains an invisible tracking pixel and all external links are rewritten through a redirect proxy.

| Metric | Description |
|--------|-------------|
| **Opens** | Number of recipients who opened the email (image loading required) |
| **Open rate** | Opens Ă· sent Ă— 100 % |
| **Clicks** | Number of recipients who clicked at least one link |

Statistics appear in the campaign list in real time.

## Unsubscribe

Every campaign email includes an **Unsubscribe** link automatically. Contacts who unsubscribe are excluded from all future campaigns. Re-subscribing is available via the unsubscribe page.

## Campaign Statuses

| Status | Meaning |
|--------|---------|
| Draft | Not yet sent |
| Scheduled | Queued for future delivery |
| Sending | Currently being dispatched |
| Sent | Delivery complete |

## Navigation

`Admin â†’ Email Campaigns`

## Related

- [Drip Campaigns](10-Drip-Campaigns) â€” automated multi-step email sequences
- [Contacts](02-Contacts) â€” recipient management
- [Audit Log](12-Audit-Log) â€” send events are logged
