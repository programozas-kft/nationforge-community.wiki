# Contacts

The Contacts module is the full CRM for managing people and organizations.

## Add a Contact

Click **New Contact**. The modal lets you fill in: name, email, phone, city, status, source and notes. A profile photo can also be uploaded.

## Edit a Contact

Click any row in the table — the editor opens immediately with the current data. Click the **View** (eye) button to open the full detail page.

## Statuses

| Status | Meaning |
|---|---|
| **Prospect** | Potential future member, not yet contacted |
| **Member** | Active organizational member |
| **Supporter** | Sympathizer, not yet a member |
| **Donor** | Financially supporting person |
| **Volunteer** | Active volunteer |
| **VIP** | Priority contact |
| **Inactive** | Currently not active |

## Newsletter

The subscription checkbox shows who receives email communications. Only contacts with `is_subscribed = true` receive campaign emails.

---

## Import & Export

The **Export ▾** dropdown and **Import** button are in the top-right corner of the contacts list.

- **Export CSV** — UTF-8 BOM, semicolon-delimited, opens directly in Excel
- **Export Excel (XLSX)** — bold header row
- **Import** — CSV or XLSX, maps columns by header name, skips existing email addresses

---

## Advanced Filters & Saved Presets

Click **Filter ▾** to open the filter panel. Available filters:

| Filter | Description |
|---|---|
| Search | Searches name, email, phone |
| Status | Multi-select chips |
| City / Source | Partial match |
| Newsletter | Subscribed / Not subscribed / All |
| Group | Contacts in a specific group |
| Registered (from / to) | Date range |
| Stage | Lead pipeline stage |
| Min. score | Minimum star rating |

**Save a filter set:** Set your filters → click **Save** → give it a name. Reload any saved filter from the **Saved filters** dropdown. Presets are per-user.

---

## Duplicate Detection & Merge

Click the **Duplicates** button (top of the contacts list) to open `/admin/people/duplicates`.

The system matches duplicates by:
- Identical **email address**
- Identical **phone number**
- Identical **full name** (case-insensitive)

Each pair shows the match reason as a badge. To merge:
1. Click **Merge** on the pair card
2. Choose which profile to **keep**
3. Confirm

Empty fields are auto-filled from the other profile. Donations, RSVPs and group memberships are transferred. The duplicate is soft-deleted (recoverable).

---

## Activity Log

On any contact's detail page the **Activity log** section lets you record interactions:

| Type | Icon |
|---|---|
| Phone call | Phone |
| Email | Envelope |
| Meeting | Calendar |
| Note | Pen |
| Task | Checklist |
| SMS | Chat bubble |
| Other | Dot |

Each entry stores the type, notes, timestamp and the recording user. Entries are shown as a colour-coded vertical timeline. Delete any entry with the trash icon.

---

## Lead Scoring (Contact Intake / Evaluation)

On the contact detail page, the **Contact intake / Evaluation** card (left column) lets you set:

**Pipeline stage:**

| Stage | Description |
|---|---|
| New Lead | Just added, not yet reached out |
| Contacted | Reached out / responded |
| Qualified | Identified as potential member / supporter |
| Proposal Sent | Sent a proposal or invitation |
| Converted | Joined / donated / became a volunteer |
| Lost | Not interested / declined |

**Score (1–5 stars):**

| Stars | Label |
|---|---|
| ★ | Cold |
| ★★ | Lukewarm |
| ★★★ | Interested |
| ★★★★ | Hot |
| ★★★★★ | Very hot |

Filter the contacts list by **Stage** and **Min. score** to find the best leads instantly.

---

![Contacts](https://raw.githubusercontent.com/programozas-kft/nationforge-community/main/public/img/sugo/kapcsolatok.png)
