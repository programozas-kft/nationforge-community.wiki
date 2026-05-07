# Events

The Events module manages all organised programmes.

## Create an Event

Click **New Event** and fill in:
- Event name and type
- Start and end date/time
- Venue (city, address) or toggle Online
- Description and other details

## Edit / Delete

Click the event row in the table to edit. Deletion requires confirmation and is permanent.

## Public Registration Page

Every **published** event automatically gets a public registration page accessible without login.

**How to access:**
- Click the **Public page** button on the admin Event detail page
- Direct URL: `/e/{event-slug}`

**What visitors see:**
- Event name, type, date, venue and description
- Capacity bar (if a limit is set); form replaced with a notice when full

**Registration fields:** Full name · Email · Phone · Number of guests · Note

After registration the visitor is redirected to a confirmation page.

**View registrants:** The **Public Registrations** table on the admin Event detail page shows all registrants with name, email, phone, guest count and registration timestamp.

---

![Events](https://raw.githubusercontent.com/programozas-kft/nationforge-community/main/public/img/sugo/esemenyek.png)
