# NationForge Community – Wiki

Welcome to the NationForge Community Edition wiki. Here you'll find release notes, feature documentation and technical references.

## Release Notes

| Version | Date | Highlights |
|---------|------|------------|
| [v1.26.0](v1.26.0-Release-Notes) | May 18, 2026 | Public changelog, five-language support, audit log fix |
| [v1.25.0](v1.25.0-Release-Notes) | May 17, 2026 | Google Calendar, Facebook Events, Zapier/Make integrations |
| [v1.24.0](v1.24.0-Release-Notes) | May 17, 2026 | Outgoing webhooks (12 event types, HMAC-signed) |
| [v1.23.0](v1.23.0-Release-Notes) | May 17, 2026 | Multilingual help (DE / RO / SK) |
| [v1.22.0](v1.22.0-Release-Notes) | May 16, 2026 | Email open & click tracking |
| [v1.21.0](v1.21.0-Release-Notes) | May 16, 2026 | One-click unsubscribe landing page |
| [v1.20.0](v1.20.0-Release-Notes) | May 16, 2026 | Automated drip / sequence campaigns |
| [v1.19.0](v1.19.0-Release-Notes) | May 16, 2026 | Campaign audience segmentation |
| [v1.18.0](v1.18.0-Release-Notes) | May 16, 2026 | Email template library |
| [v1.17.0](v1.17.0-Release-Notes) | May 16, 2026 | Donation export (CSV, XLSX, PDF) |
| [v1.16.0](v1.16.0-Release-Notes) | May 16, 2026 | Public online donation form & Stripe/Barion |
| [v1.15.0](v1.15.0-Release-Notes) | May 16, 2026 | Task comments, file attachments & Gantt view |
| [v1.14.0](v1.14.0-Release-Notes) | May 16, 2026 | German, Romanian & Slovak language packs |
| [v1.13.0](v1.13.0-Release-Notes) | May 12, 2026 | Event QR check-in & waitlist management |
| [v1.12.0](v1.12.0-Release-Notes) | May 10, 2026 | Flag icons, advanced filters, duplicate detection, lead scoring |
| [v1.11.0](v1.11.0-Release-Notes) | May 8, 2026 | Email campaign fixes, Dashboard TypeError, Resend integration |

## Feature Documentation

### Menu

| Page | Description |
|------|-------------|
| [01 – Dashboard](01-Dashboard) | Stat cards, Chart.js charts and activity overview |
| [02 – Contacts](02-Contacts) | CRM — contacts database, statuses, filters, import/export, lead scoring |
| [03 – Groups](03-Groups) | Groups, member management, chat, file sharing, group calendar |
| [04 – Files & Calendar](04-Files-and-Calendar) | Group-level file storage and group calendar |
| [05 – Events](05-Events) | Event management, public registration, QR check-in, waitlist |

### Organizer

| Page | Description |
|------|-------------|
| [06 – Donations](06-Donations) | Donation records, public donation form, export, Stripe/Barion |
| [07 – Projects](07-Projects) | Project & task management, comments, Gantt view |
| [08 – Tasks](08-Tasks) | Team to-do list — priorities, assignees, due dates, status workflow |
| [09 – Email Campaigns](09-Email-Campaigns) | Bulk email, Markdown editor, open & click tracking, unsubscribe |
| [10 – Drip Campaigns](10-Drip-Campaigns) | Automated email sequences, triggers, enrollment management |

### Administration

| Page | Description |
|------|-------------|
| [11 – Users](11-Users) | User management, roles, invitations |
| [12 – Audit Log](12-Audit-Log) | Full action history — who did what and when |
| [13 – Settings](13-Settings) | App configuration, branding, SMTP, payment gateways |
| [14 – Changelog Page](14-Changelog-Page) | In-app version history feature |
| [15 – Manage Help](15-Manage-Help) | Help article editor — HU / EN / DE / RO / SK |
| [16 – Language Switcher](16-Language-Switcher) | UI language selection, locale architecture |
| [17 – Integrations](17-Integrations) | Google Calendar / iCal, Facebook Events, Zapier & Make |

## Quick Start

```bash
# Clone and install
git clone https://github.com/programozas-kft/nationforge-community.git
cd nationforge-community
composer install && npm install

# Configure
cp .env.example .env
php artisan key:generate
# Edit .env: DB_DATABASE, DB_USERNAME, DB_PASSWORD

# Run
php artisan migrate --seed
php artisan storage:link
npm run build

# Create first admin user
php artisan tinker
# >>> $u = User::create(['name'=>'Admin','email'=>'admin@example.com','password'=>bcrypt('password')]);
# >>> $u->assignRole('super-admin');
```

## Links

- [GitHub Repository](https://github.com/programozas-kft/nationforge-community)
- [Report a Bug](https://github.com/programozas-kft/nationforge-community/issues)
- [NationForge Pro](https://github.com/programozas-kft/nationforge-pro)
- Contact: [programozas.kft@gmail.com](mailto:programozas.kft@gmail.com)
