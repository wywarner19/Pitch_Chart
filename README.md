# ⚾ Pitch Chart

An open-source, mobile- and tablet-friendly Progressive Web App (PWA) built for high school and amateur baseball coaching staffs to digitize paper dugout pitching charts—offline-ready, fast between pitches, and zero-build to host.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Why Pitch Chart?

Most amateur and high school baseball programs still chart pitchers on paper clipboards and manually transcribe counts into spreadsheets after games. Commercial analytics platforms are priced for pro or D1 budgets. **Pitch Chart** gives any coaching staff a fast, touch-first dugout tool that works with zero internet connection, calculates process-focused pitching metrics automatically, and exports coach-ready reports immediately after the final out.

## Core Features

- **Touch-First Dugout Charting:** Rapid at-bat entry with running batter count & lineup spot (`1–9`), per-AB pitcher assignment for mid-inning pitching changes, live floating pitch and runs-allowed counters, and an interactive SVG field-zone picker for hits (`1B`/`2B`/`3B`/`HR`), strikeouts (`Frontwards K` / `Backwards K`), groundouts, flyouts/popups, double plays, fielder's choices, and RBI tagging.
- **Automated Pitching Metrics & Goals:**
  - **First-Pitch Strike (`FPS%`)** — Goal: `60%`
  - **`1-0` Win %** & **`1-1` Count / Win %** — Goal: `60%`
  - **3-Pitch Efficiency (`A3P%` — on/out or 2 strikes within 3 pitches)** — Goal: `65%`
  - **Leadoff Out %** — Goal: `85%`
  - **Winning %** — Goal: `75%`
  - **Pitches / AB (`≤ 4`)** & **Free 90s (`BB` + `HBP`)**
- **STR1KE Inning Grading (9-Point System, Goal `4.25/inn`):**
  - **(S)** Shutdown Inning — `+2`
  - **(T)** `≤ 15` pitches — `+1`
  - **(R)** Retire leadoff batter — `+1`
  - **(1)** 1-2-3 inning — `+1`
  - **(K)** Strikeout — `+1` each
  - **(E)** Back-to-back outs — `+1`
- **Offline-First Dugout Mode:** Service Worker (`sw.js`) caches the app shell for zero-signal ballparks; active games, history, and rosters persist in `localStorage` with an automatic sync queue when connectivity returns.
- **Save, Resume & Review Workflow:** Auto-saves active games, supports resuming in-progress games across devices, allows re-entering past innings or editing individual ABs, and runs an automated pre-finalization audit flagging missing results or logical mismatches.
- **Season Stats & Multi-Format Export:**
  - Per-pitcher season rollups, 10-inning STR1KE sparklines, and expandable game logs.
  - **Color-Coded Printable PDF Pitcher Report** (one formatted page per pitcher with Y/N green/red shading, cumulative pitch counts, STR1KE breakdown, and notes).
  - **Spreadsheet Export:** One-tap tab-separated copy for Excel / Google Sheets (per-game and full-season).
  - **JSON Export:** Raw game data download for custom analysis or backups.

## Tech Stack

- **Frontend:** Zero-build Vanilla HTML5, CSS3, ES6+ JavaScript, inline SVG field chart
- **Offline / PWA:** Service Worker (`sw.js`), Web Storage (`localStorage`), iOS Home Screen icon (`apple-touch-icon.png`)
- **Cloud Sync (Optional):** Supabase PostgREST API (`roster` and `games_pitch_chart` tables)
- **Automation:** GitHub Actions scheduled keep-alive workflow (`.github/workflows/keep-alive.yml`)

## Local Development Setup

Pitch Chart is a zero-build static web app—no bundler or `npm install` step is required to run locally.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/wywarner19/Pitch_Chart.git
   cd Pitch_Chart
   ```

2. **Start a local static server** (required for Service Worker registration and clipboard APIs):
   ```bash
   # Using Python 3
   python3 -m http.server 8000

   # Or using Node / npx
   npx serve .
   ```
   Open `http://localhost:8000` in your browser (or via your local network IP on an iPad/tablet).

3. **Optional — Configure Supabase Cloud Sync:**
   - Copy `.env.example` as a reference for your Supabase project URL and public publishable/anon key.
   - Create two tables in Supabase:
     - `roster` (`name text primary key`)
     - `games_pitch_chart` (`id text primary key, data jsonb, opp text, date text, game_result text, finalized boolean, created_at timestamptz default now()`)
   - Enable **Row Level Security (RLS)** on both tables and configure access policies appropriate for your team before deploying publicly.
   - Update `SB_URL` and `SB_KEY` in `index.html` (or clear them to run purely offline with `localStorage`).
   - If using `.github/workflows/keep-alive.yml`, store your Supabase URL and anon key in GitHub Actions Secrets rather than committing keys directly.

## Deployment (Vercel)

Because Pitch Chart is a static PWA with no build step, deploying to Vercel takes under a minute:

1. Push your fork or clone to GitHub.
2. Go to [vercel.com/new](https://vercel.com/new) and import the `Pitch_Chart` repository.
3. Keep the **Framework Preset** as **Other** (no build command needed; output directory is `.`).
4. Click **Deploy** — Vercel serves `index.html` and `sw.js` over HTTPS automatically, enabling "Add to Home Screen" PWA installation on iOS and Android tablets.

Or deploy from the CLI:
```bash
npx vercel
```

## Contributing

Contributions, bug reports, and feature ideas from coaches and developers are welcome! Open an issue to discuss improvements (such as modularizing stat calculations, adding unit tests, CSV export, or Supabase Auth + RLS templates) or submit a pull request.

## License

Licensed under the [MIT License](LICENSE). Copyright © 2026 Wyatt Warner.
