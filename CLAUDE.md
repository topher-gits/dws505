# dws505

Static pages for dws505.com (Cloudflare Pages, deploys from `main` about a
minute after a push). Each page is one self-contained `.html` file served at
its extensionless path, e.g. `teams.html` → `dws505.com/teams`.

## This repo is public

Anything committed here is public on GitHub forever, including the history and
any branch that gets pushed. Never commit identifying or private data:
- real names, emails, phone numbers, or account or OAuth IDs (not even in test
  fixtures or seed data);
- links to or IDs of the alliance's Google Sheets;
- R4-only notes about players (second accounts, who relays orders for whom,
  attendance excuses).

In-game names and what a page deliberately shows players are fine. Private
working data lives in `../darkwar` (local only, no remote) or in the sheets.
Check `git diff --cached` for these before every commit.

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

## Publishing

- **Branch:** commit and push straight to `main`.
- **Deploy:** Cloudflare deploys it on its own. Don't poll or wait for it; say
  it'll be live in a minute or two.
- **Preview:** for a local check, use `python -m http.server 8137` from this
  folder, then open `http://localhost:8137/teams.html`. Add `?v=N` to dodge the
  cache.

## teams.html: the ACL war teams

One page, two views:
- **Players** (default): each team's lead, squads and co-leads.
- **R4 planning** (toggle, or `?view=plan`): squad balance, factions, languages
  and attendance.

There's no build step: **edit `teams.html` directly.**

- **Data:** the data is the `const DATA = [ ... ]` block, one player per line.
  Change a player by editing their line.

  | Key | Meaning |
  |---|---|
  | `t` | team, 1–4 |
  | `s` | squad, 1–2 |
  | `r` | role: `L` team lead (in squad 1), `S` squad co-lead, `M` member |
  | `n` | name (exactly as in game) |
  | `cp` | main APC combat power, in millions |
  | `i` | industry level |
  | `f` | faction: `F` fighters, `S` shooters, `R` riders, `""` unknown |
  | `l` | language codes, e.g. `["EN","KO"]` |
  | `a` | attendance: `Y` both events, `M` some, `N` none, `?` no answer |
  | `x` | note (shown in the R4 view only) |
  | `z` | UTC offset |
  | `rt` | local time of the 02:00 UTC server reset |

- **Date:** bump `const UPDATED = "YYYY-MM-DD"` whenever the data changes.
- **Order:** keep the lines sorted by team, squad, role (L, S, M), then CP
  (highest first).
- **Teams and squads:** they come from the data alone. Each squad needs exactly
  one `S`, and each team one `L`.
- **Text:** new UI text goes in both `STR.en` and `STR.ko`.
- **Source of truth:** the R4s' Google Sheets. See `../darkwar/CLAUDE.md` →
  "ACL team planning" for which sheet holds what, and keep the sheet's Team
  Draft tab in step with this file.
