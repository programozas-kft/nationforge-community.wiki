# Events

The Events module manages all organised programmes, from small meetups to large rallies and online webinars.

## Create an Event

Click **New Event** and fill in:
- Event name and type (Meetup, Rally, Webinar, Fundraiser, Volunteer, Conference)
- Start and end date/time
- Venue (city, address) or toggle **Online** with an optional join URL
- Capacity limit and ticket price
- **Waitlist enabled** — when checked, visitors can join a queue if the event fills up
- Description

## Edit / Delete

Click the event row in the table to edit. Deletion requires confirmation.

---

## Public Registration Page

Every **published** event automatically gets a public registration page accessible without login.

**URL:** `/e/{event-slug}`

**Registration fields:** Full name · Email · Phone · Number of guests · Notes

After registration the visitor is redirected to a confirmation page and receives a confirmation email.

**View registrants:** The **Public Registrations** table on the admin Event detail page shows all registrants with name, email, phone, guest count, check-in time, and registration timestamp.

---

## QR Code Check-In _(v1.13.0)_

Every registration generates a unique QR code that the attendee can use to check in at the venue.

### Personal Ticket Page

After a successful registration a **"View my ticket"** button appears on the confirmation page. The ticket URL is:

```
/e/ticket/{token}
```

The ticket shows the QR code, event details, attendee name, and guest count. The page is print-friendly.

### Admin Scanner Page

On the event detail page click the **QR Scanner** button (above the registrations table).

| Feature | Details |
|---|---|
| Camera scanning | Uses `html5-qrcode` (CDN); supports front and rear cameras |
| Feedback | ✅ Success · ⚠️ Already checked in · ❌ Unknown token |
| Manual input | Paste or type the token if a camera is unavailable |
| List | Right-hand column shows all registrants with their check-in status |

### Manual Toggle

Each row in the registrations table has a **Check in** / **Undo** button for manual management.

### Statistics Bar

Above the registrations table:
- **Total registrations**
- **Checked in** (green)
- **Not yet arrived** (amber)

---

## Waitlist Management _(v1.13.0)_

Enable the **Waitlist enabled** option on the event edit page (requires a capacity limit).

### How It Works

| Stage | What Happens |
|---|---|
| Event full + waitlist on | Public page shows a yellow "Join the waiting list" form with current queue length |
| Sign-up | Entry added to waitlist with a position number; confirmation email sent |
| Admin deletes a registration | First waitlisted entry auto-promoted; "Spot available" email sent with ticket link |
| Manual promote | Admin clicks **Promote** on any waitlist entry (if a spot is free) |
| Remove from waitlist | Admin clicks **×**; positions automatically reordered |

### Waitlist Section (Admin)

Shown on the event detail page below the registrations table. Columns: Position · Name · Email · Guests · Registered · Actions.

### Emails

| Email | Trigger | Content |
|---|---|---|
| Waitlist confirmation | Sign-up | Queue position, event details |
| Spot available | Promotion | Event details, link to personal ticket page |

---

## Volunteer Shifts

On the admin Event detail page you can add volunteer shifts:
- Set shift name, start/end time
- Sign up internal members (people in the system)
- Mark attendance per person

---

## Internal RSVP

Members registered in the system can RSVP to events with Going / Maybe / Not Going status. Shown in the **Internal RSVP** table on the event detail page.

---

![Events](https://raw.githubusercontent.com/programozas-kft/nationforge-community/main/public/img/sugo/esemenyek.png)
