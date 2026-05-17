# Integrations

NationForge can connect to three types of external services from the **Integrations** page (left sidebar → Integrations).

![Integrations page screenshot](/img/sugo/integraciok.png)

---

## Google Calendar / iCal Sync

NationForge exposes all published events as a standard **iCal feed** (RFC 5545). Any calendar application that supports iCal can subscribe to it — the events stay in sync automatically.

### iCal Feed URL

The feed is available at:

```
https://your-domain.com/events.ics
```

This URL is shown on the Integrations page with a **Copy** button.

### Adding to Google Calendar

1. On the Integrations page, click **Copy** next to the iCal feed URL
2. Open [Google Calendar](https://calendar.google.com)
3. Click **Other calendars** → **+** → **From URL**
4. Paste the URL and click **Add calendar**
5. The calendar appears immediately; Google refreshes it every **12–24 hours**

> **Tip:** The blue **"Open in Google Calendar"** button on the Integrations page performs steps 2–4 automatically, with the URL pre-filled.

### Compatibility

The iCal feed works with any RFC 5545-compliant calendar application:

| App | How to subscribe |
|-----|-----------------|
| **Google Calendar** | Other calendars → From URL |
| **Apple Calendar** | File → New Calendar Subscription |
| **Microsoft Outlook** | Add calendar → From Internet |
| **Thunderbird** | New Calendar → On the Network |

### What the Feed Contains

- All events with **status: Published**
- Events from the **last 6 months** onward
- Fields: title, start/end time, description, location, online URL
- Standard `UID` per event so updates don't create duplicates

---

## Facebook Events

Publish NationForge events directly to a **Facebook Page** via the Graph API.

### Configuration

On the Integrations page, fill in:

| Field | Description |
|-------|-------------|
| **Facebook Page ID** | The numeric ID of your Facebook Page (e.g. `123456789012345`) |
| **Page Access Token** | A long-lived token from the Graph API Explorer |

Click **Save Settings**. Once configured, a green "Facebook integration configured" badge appears.

### Publishing an Event

1. Open any published event in NationForge
2. Click the **Publish to Facebook** button in the top action bar
3. The event is created on your Facebook Page via Graph API v19.0

> If the integration is not configured, the button displays an error and redirects you to the Integrations settings page.

### Getting a Page Access Token

1. Go to [developers.facebook.com](https://developers.facebook.com) and create an app
2. Add the **Facebook Login for Business** product
3. Open the **Graph API Explorer**
4. Select your Facebook Page from the dropdown
5. Click **Generate Access Token**
6. Grant the required permissions: `pages_manage_events`, `pages_read_engagement`
7. Copy the generated token and paste it into NationForge

> **Note:** Free Page Access Tokens expire after ~60 days. For a permanent token, use the Token Debugger to extend it or set up a system user.

---

## Zapier & Make (Integromat)

NationForge's **outgoing webhook** system (introduced in v1.24.0) is the foundation for both Zapier and Make integrations. No additional setup is required beyond creating a webhook — both platforms accept standard HTTP POST webhooks.

### How It Works

```
NationForge event occurs
        ↓
NationForge sends HTTP POST to your webhook URL
        ↓
Zapier / Make receives the payload
        ↓
Your automation runs (email, Google Sheets, Slack, etc.)
```

The payload is a JSON object signed with HMAC-SHA256 (`X-NationForge-Signature` header).

### Setting Up Zapier

1. Go to [zapier.com](https://zapier.com) and create a new **Zap**
2. Choose trigger: **Webhooks by Zapier** → **Catch Hook**
3. Copy the webhook URL Zapier provides
4. In NationForge → **Webhooks** → create a new webhook:
   - **URL:** paste the Zapier URL
   - **Events:** select the event types you want (e.g. `contact.created`)
   - **Active:** toggle on
5. Click **Send Test** in Zapier to verify the connection
6. Configure your Zap action (Gmail, Google Sheets, Slack, etc.)
7. Turn the Zap on

### Setting Up Make (Integromat)

1. Go to [make.com](https://make.com) and create a new **Scenario**
2. Add first module: **Webhooks** → **Custom Webhook**
3. Click **Add** to create a new webhook — copy the provided URL
4. In NationForge → **Webhooks** → create a new webhook with that URL
5. In Make, click **Run once** to listen for a test payload
6. Trigger an event in NationForge (e.g. create a contact)
7. Make captures the structure — continue building your scenario
8. Activate the scenario

### Available Event Types

| Event Type | Triggered When |
|------------|---------------|
| `contact.created` | A new contact is added |
| `contact.updated` | A contact record is edited |
| `contact.deleted` | A contact is deleted |
| `event.created` | A new event is created |
| `event.registration` | Someone registers for an event |
| `donation.created` | A new donation is recorded |
| `campaign.sent` | An email campaign is sent |
| `task.created` | A new task is created |
| `task.completed` | A task is marked as done |
| `drip.enrolled` | A contact is enrolled in a drip campaign |
| `group.created` | A new group is created |
| `group.deleted` | A group is deleted |

### Webhook Payload Format

```json
{
  "event": "contact.created",
  "timestamp": "2026-05-17T10:30:00+00:00",
  "data": {
    "id": 42,
    "first_name": "John",
    "last_name": "Doe",
    "email": "john@example.com",
    ...
  }
}
```

### Managing Webhooks

All webhooks (including those used with Zapier/Make) are managed from the **Webhooks** page in the left sidebar:

- View delivery status per webhook
- See per-attempt HTTP response codes and bodies
- Manually retry failed deliveries
- Toggle webhooks on/off without deleting them

---

## See Also

- [01 – Dashboard](01-Dashboard)
- [13 – Settings](13-Settings) — SMTP, branding, payment gateway
- [v1.25.0 Release Notes](v1.25.0-Release-Notes) — when these integrations were introduced
- [v1.24.0 Release Notes](v1.24.0-Release-Notes) — outgoing webhook system
