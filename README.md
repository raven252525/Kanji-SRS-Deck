# Koto Offline SRS (Anki Mode)

A standalone, offline-capable Progressive Web App (PWA) for studying Japanese vocabulary, grammar patterns, and register drills using an Anki-style spaced-repetition scheduler. Built as a single-file `index.html` paired with a navigation-fallback `sw.js` service worker, designed for iOS Safari / Home Screen use and static hosting (such as Netlify).

## What Was Built & Fixed Across Sessions

- **Dataset & Import Compatibility**
  - Validated and mapped Kaishi 1.5k (`kaishi_1500.json`) fields (`meaning`, `back`, `english`, `fields["Word Meaning"]`, `word`, `reading`, example sentences) and automatically skipped `Welcome to Kaishi` intro cards.
  - Added support for both raw Kaishi JSON arrays and structured backup exports (`{ version, exportedAt, settings, cards }`), plus legacy `localStorage` migration (`koto_srs_anki_v1`, `koto_srs_v3`, `kotonoha_srs_state`, `kotonoha-srs`).
- **Anki-Parity Scheduling Engine**
  - Implemented a local 4:00 AM daily rollover (`ankiDayIndex` and DST-safe `dueAtForAnkiDay`) instead of raw 24-hour clock comparisons.
  - Modeled queues `0` (New), `1` (Learning), `2` (Review), and `3` (Relearning) with configurable learning/relearning steps (default `1m 10m` and `10m`), graduating/easy intervals, interval modifier, max interval, lapse multiplier, and tiered fuzzing.
  - Added in-session learning delays with a configurable Learn Ahead limit (default `20m`), live interval previews on `Again` / `Hard` / `Good` / `Easy`, optional sibling burying by `word` until the next 4:00 AM rollover, and one-tap Undo.
  - Made leech handling configurable (defaulting to tagging at 8 lapses rather than auto-suspending).
- **Queue Math, UI & Manual Review Controls**
  - Separated `New` (capped per day) from `Learn` and `Due` counts so the home screen no longer inflates due totals with unstarted deck cards.
  - Replaced the clipped mobile hero layout with a responsive grid/flex layout and an interactive mascot card that cycles study tips and modes.
  - Added a Reviewed tab with search and filters (`Reviewed`, `Lapses > 0`, `Leeches`, `Suspended`) plus per-card Suspend/Unsuspend and Reset to New actions.
  - Added a Shift Future dueAt to Now resync utility to handle backups whose timestamps sit ahead of the device clock.
- **Offline PWA & Deployment**
  - Paired `index.html` with `sw.js` for offline navigation fallback and cache updates, surfaced Service Worker registration and online/offline status in the UI, and documented mobile ZIP/Git workflows for deploying without AI builder credits.

## Repository Layout

- `index.html` — Self-contained UI, `localStorage` persistence (`koto_srs_anki_v2`), importer/exporter, review inspector, and Anki scheduler.
- `sw.js` — Service worker for offline caching and navigation fallback.
- `kotonoha-srs-backup-*.json` — Local backup exports preserving `reps`, `lapses`, `ease`, `intervalDays`, `queue`, `dueAt`, `suspended`, and settings.

## Quick Start

1. Deploy `index.html` and `sw.js` together at the site root (via Git push or a zipped static deploy).
2. Open the app once on Wi-Fi / cellular in iOS Safari (or Home Screen PWA) so `sw.js` activates, then verify cold loads in Airplane Mode.
3. Go to Import to load a backup JSON or `kaishi_1500.json`, set daily new/review caps, and tune steps or leech behavior.
