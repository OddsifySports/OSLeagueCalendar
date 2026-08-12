# Oddsify League Calendar

A single-page reference showing the 2026–27 season windows for every league
Oddsify Intel tracks: **MLB · NBA · NCAAB · EPL · UCL · MLS · USLC**.

Includes a 12-month coverage grid (regular season / playoffs / championship
per month) and a season-window card for each league.

## Local dev

```bash
npm install
npm start
```

Opens on `http://localhost:3000` (or `$PORT` if set).

## Deploy — Railway

This repo includes `railway.json` and a `start` script, so Railway's default
Nixpacks builder will pick it up automatically.

**Option A — connect the GitHub repo (recommended, auto-deploys on push):**
1. Push this repo to GitHub (see below).
2. In the Railway dashboard: New Project → Deploy from GitHub repo → select
   this repo.
3. Railway detects Node, runs `npm install`, then `npm start`. No other
   config needed.

**Option B — Railway CLI:**
```bash
npm i -g @railway/cli
railway login
railway init
railway up
```

## Deploy — GitHub Pages (alternative, no server needed)

Since this is a static file, GitHub Pages works too:
1. Push to GitHub.
2. Repo Settings → Pages → Source: `main` branch, `/ (root)`.
3. Site publishes at `https://<org>.github.io/<repo>/`.
