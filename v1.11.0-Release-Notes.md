# v1.11.0 — Email Campaign Fixes, Dashboard TypeError Fix, Resend Integration

**Kiadás dátuma:** 2026-05-08
**Tag:** `v1.11.0`
**Commit:** `36faaba`

---

## Összefoglalás

Ez a kiadás egy email kampány modul hibajavítás csomagot, egy Windows-specifikus Dashboard TypeError javítást és a Resend email integráció beállítását tartalmazza.

---

## Változások

### Email kampány modul — hibajavítás csomag (Pro)

**Érintett fájl:** `app/Http/Controllers/Admin/CampaignController.php`

| Hiba | Javítás |
|---|---|
| `where('newsletter', true)` — nem létező oszlop | `where('is_subscribed', true)` |
| `pluck('email', 'name')` — nem létező `name` oszlop | `get()->pluck('email', 'full_name')` |
| `catch (\Exception $e)` — unused változó | `catch (\Exception)` |
| Utolsó `update()` hívás védtelen | `try/catch` fallback `['status' => 'sent']` |

**Érintett fájl:** `resources/views/admin/campaigns/index.blade.php`

- Modal CSS osztály javítás: `nf-modal-backdrop` → `nf-overlay`
- Piszkozat kampányoknál a fogadók száma megjelenik (`$subscriberCount`)

**Érintett fájl:** `app/Mail/CampaignMail.php`

- `envelope()`: explicit `from: new Address($fromEmail, $fromName)` — csonkított feladó cím javítva

---

### Migrációk

| Fájl | Leírás |
|---|---|
| `2026_05_08_193736_add_failed_count_to_email_campaigns_table.php` | `failed_count` oszlop hozzáadása |
| `2026_05_08_202935_add_failed_status_to_email_campaigns_table.php` | `failed` ENUM érték hozzáadása |
| `2026_05_08_190846_create_email_campaigns_table.php` | **Törölve** — duplikált migráció (Forge deployment fix) |

---

### Dashboard TypeError javítás

**Érintett fájlok:** `resources/views/dashboard.blade.php`, `resources/views/livewire/layout/navigation.blade.php`

**Gyökérok:** Windows fájlrendszer case-insensitive → `__("Dashboard")` → `lang/hu/dashboard.php` teljes PHP tömb → `htmlspecialchars(): array given` TypeError

**Javítás:** `__("Dashboard")` → `__("nav.dashboard")` mindkét fájlban

---

### Resend email integráció

**Érintett fájl:** `config/services.php`

```php
// Előtte
'resend' => ['key' => env('RESEND_API_KEY')],

// Utána
'resend' => ['key' => env('RESEND_KEY')],
```

**.env beállítások:**
```
MAIL_MAILER=resend
RESEND_KEY=re_xxxxxxxxxx
MAIL_FROM_ADDRESS=noreply@sajatdomain.hu
MAIL_FROM_NAME="NationForge"
```

---

### Dokumentáció

- `changelog.blade.php`: v1.11.0 bejegyzés (7 elem, kétnyelvű HU/EN)
- `README.md`: Email Campaigns (Pro) feature szekció; roadmap item kipipálva
- `database/seeders/HelpArticleEmailCampaignSeeder.php`: kétnyelvű súgó cikk

---

## Kapcsolódó

- Issue: [#14](https://github.com/programozas-kft/nationforge-community/issues/14)
- Tag: [v1.11.0](https://github.com/programozas-kft/nationforge-community/releases/tag/v1.11.0)
