# Olivia’s Daily Planner

A static website: travel logistics with a world map, daily to-dos with a weekly habit tracker, a cleaning schedule, a Sunday weekly reset, goals, a 2026 Wrapped page, and a 7‑day Google Calendar view.

- **Travel** loads from `data/travel.csv`. After that, your edits (new flights, stays, countries) are saved in that browser's local storage. When you update the CSV in the repo, change `SEED` near the bottom of `index.html` and every browser reloads it once.
- **Reset from CSV** reloads the trips from the CSV, replacing edits made in the browser. **Download CSV** saves them in the same layout; commit it back to `data/` to share your edits across devices.
- **2026 Wrapped** reads `data/wrapped/workouts.csv`, `books.csv` and `restaurants.csv` and works out the stats and callouts from them, so editing those files updates the page.
- **To-dos, cleaning, weekly reset and goals** are checklists saved in the browser you use. The cleaning lists reset daily, weekly, monthly, every 3 months and yearly; habit and priority boxes reset every Monday.

## Hosting on GitHub Pages

Settings → Pages → Build and deployment → Source: *Deploy from a branch*, Branch: `main`, folder `/ (root)`. The site appears at `https://livsloffer.github.io/daily-planner/`.

> The site and everything in this repo, including the CSVs, is readable by anyone with the link.

## Connecting Google Calendar

The calendar card calls the Google Calendar API from the browser, signed in with your Google account (read‑only access). It needs an OAuth Client ID:

1. Go to <https://console.cloud.google.com/>, create a project (e.g. *Daily Planner*).
2. **APIs & Services → Library**: enable **Google Calendar API**.
3. **APIs & Services → OAuth consent screen** (Google Auth Platform): user type **External**, fill in the app name and your email. Under **Audience**, add your Google account as a **test user**. Under **Data access**, add the scope `.../auth/calendar.readonly`.
4. **APIs & Services → Credentials → Create credentials → OAuth client ID**: type **Web application**. Under **Authorized JavaScript origins** add:
   - `https://livsloffer.github.io`
   - `http://localhost:8000` (for testing on your computer)
5. Copy the Client ID (ends in `.apps.googleusercontent.com`) into `config.js` as `googleClientId`, then commit and push.

Open the site and press **Connect Google Calendar**. Google sign‑in lasts about an hour per tab; after that the card shows a **Reconnect** button.

## Running locally

Browsers block the CSV and map files when `index.html` is opened directly from disk, so serve the folder:

```
python3 -m http.server 8000
```

Then open <http://localhost:8000>.
