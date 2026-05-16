# NationForge Community – Wiki

Welcome to the NationForge Community Edition wiki. Here you'll find release notes, feature documentation and technical references.

## Release Notes

| Version | Date | Highlights |
|---|---|---|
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

| Page | Description |
|---|---|
| [Dashboard](Dashboard) | Dashboard overview, stat cards and Chart.js charts |
| [Contacts](Contacts) | CRM — contacts database, statuses, filters, import/export |
| [Events](Events) | Events management, registration, QR check-in, waitlist |
| [Groups](Groups) | Groups, chat, file sharing, group calendar |
| [Donations](Donations) | Donation records, public form, export, Stripe/Barion |
| [Projects](Projects) | Project & task management, comments, Gantt view |
| [Users](Users) | User management, roles, invitations, audit log |
| [Settings](Settings) | App configuration, branding, mail, payment |
| [Manage Help](Manage-Help) | Help article editor |
| [Changelog Page](Changelog-Page) | In-app changelog feature |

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
