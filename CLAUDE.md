# dws505

Static pages for dws505.com (Cloudflare Pages, deploys from `main` about a
minute after a push). Each page is one self-contained `.html` file served at
its extensionless path, e.g. `teams.html` → `dws505.com/teams`.

## Best practices for pages

### Translate every page for Korean readers too

Most of the alliance reads English or Korean, and many players read only
Korean. Every player-facing page ships in both languages.

- **Keep all UI text in one string table per language** (`STR.en` / `STR.ko`)
  and render through it. No hard-coded English in markup or templates; static
  markup uses `data-i18n` / `data-i18n-ph` / `data-i18n-aria` keys.
- **Pick the language before the page renders**, in a `<head>` script:
  1. a choice saved in `localStorage` wins;
  2. otherwise Korean if the browser's language list includes Korean **but not
     English**;
  3. otherwise English.
- **Offer a visible switch** in the header (`한국어` / `English`), remembered
  per browser. Set `<html lang>` to the active language.
- **Never translate player names, alliance tags or other game identifiers.**
  Mark them `translate="no"` so browser auto-translate leaves them alone too.
- **Use the in-game Korean terms** for factions, events and roles where they
  exist, and have a Korean-reading R4 proofread new Korean text before the
  page is shared.

`teams.html` is the reference implementation.
