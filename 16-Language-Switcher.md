# Language Switcher

NationForge supports **five UI languages**. The language switcher lets every user instantly change the interface language.

## Available Languages

| Code | Language | Flag |
|------|----------|------|
| `hu` | Hungarian | đź‡­đź‡ş (default) |
| `en` | English | đź‡¬đź‡§ |
| `de` | German | đź‡©đź‡Ş |
| `ro` | Romanian | đź‡·đź‡´ |
| `sk` | Slovak | đź‡¸đź‡° |

## Where to Switch

- **Admin sidebar** â€” flag icons at the bottom of the navigation
- **Help guide sidebar** â€” flag row at the bottom of the help panel

Clicking a flag calls `GET /locale/{locale}`, which stores the chosen locale in the session and redirects back. The change takes effect immediately â€” no page reload required beyond the redirect.

## Help Documentation Languages

Since **v1.23.0**, the built-in help guide (`/admin/sugo`) is fully translated in all five languages. Each help article has separate `title_*` and `content_*` database columns per locale. If a translation is missing, the system falls back to Hungarian.

## Adding a New Language

1. Add a new locale folder under `resources/lang/`
2. Copy and translate the PHP language files
3. Add the locale to the switcher list in the sidebar view and the help guide view
4. Add `title_xx` / `content_xx` columns to `help_articles` via migration
5. Update `HelpArticle::$fillable` and `HelpController` validation

## Navigation

Language switcher is available in the admin sidebar (bottom) and in the help guide sidebar.

## Related

- [Manage Help](15-Manage-Help) â€” editing help article translations
- [Settings](13-Settings) â€” default language configuration
