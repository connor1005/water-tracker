# Hydration Duel

A lightweight, two-player Progressive Web App (PWA) for tracking daily water intake and competing head-to-head. Built to run at zero cost with a static frontend on GitHub Pages and a serverless SQLite backend on Cloudflare Workers + D1.

**Live App:** [water.connor-ingram.com](https://water.connor-ingram.com)

## Features

- **Fair Percentage-Based Scoring:** Ranks the daily lead by percentage of each player's personal daily ounce goal rather than raw volume.
- **Fast Mobile Logging:** One-tap preset buttons (`+8 oz`, `+16 oz`, `+24 oz`, `+32 oz`), a custom amount slider (`1–48 oz`), and one-tap **Undo Last**.
- **Cross-Device Sync:** Shared state backed by Cloudflare D1 with local-date (`YYYY-MM-DD`) tracking to prevent UTC midnight rollover issues.
- **Zero-Friction Auth:** Protected by a single shared secret token (`X-App-Token`) stored in `localStorage` after first-time setup.
- **iOS Home Screen Ready:** Standalone PWA manifest and dark-mode mobile UI designed to launch full-screen without Safari chrome.

## Tech Stack

- **Frontend:** Vanilla HTML, CSS, and JavaScript hosted on GitHub Pages
- **Backend:** Cloudflare Workers (REST API)
- **Database:** Cloudflare D1 (SQLite)
- **DNS & Routing:** Custom subdomains (`water.connor-ingram.com` and `water-api.connor-ingram.com`) via Cloudflare

## Repository Structure

```text
water-tracker/
├── index.html      # Single-file mobile UI, styles, and API client
├── manifest.json   # PWA manifest for standalone Home Screen launch
├── icon.png        # 512x512 app icon
└── README.md
```

*(The Cloudflare Worker, `wrangler.toml`, and `schema.sql` live in a separate local `water-api/` directory.)*

## API Endpoints

All requests require the `X-App-Token` header matching the Worker's `APP_TOKEN` secret.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/today?date=YYYY-MM-DD` | Returns both players' daily totals, percentages, goals, and latest log IDs. |
| `POST` | `/api/log` | Logs a new entry (`{ user_id, amount_oz, logged_date }`). |
| `DELETE` | `/api/log/:id` | Deletes a specific log entry (used for Undo). |

## Setup & Deployment

### Backend (Cloudflare Workers + D1)

1. Install Wrangler and authenticate:
   ```bash
   npm install wrangler --save-dev
   npx wrangler login
   ```
2. Create the D1 database and add the returned `database_id` to `wrangler.toml`:
   ```bash
   npx wrangler d1 create water-db
   ```
3. Apply the schema and seed player profiles:
   ```bash
   npx wrangler d1 execute water-db --remote --file=schema.sql
   ```
4. Set the shared API token and deploy:
   ```bash
   npx wrangler secret put APP_TOKEN
   npx wrangler deploy
   ```

### Frontend (GitHub Pages)

1. Point `API_BASE` in `index.html` to your deployed Worker URL.
2. Push to `main` and enable **Settings → Pages → Deploy from a branch (`main` / root)**.
3. *(Optional)* Add a `CNAME` record in Cloudflare pointing your subdomain to `<username>.github.io` and set the custom domain in GitHub Pages settings.

## Installing on iOS

1. Open `https://water.connor-ingram.com` in **Safari**.
2. Tap **Share → Add to Home Screen** (ensure **Open as Web App** is toggled on).
3. Launch from your Home Screen, enter the shared token once, and select your player profile.
