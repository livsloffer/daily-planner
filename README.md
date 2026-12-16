# Olivia’s Daily Planner

A static website: an assignment tracker, travel logistics with a world map, daily to-dos with a weekly habit tracker, a cleaning schedule, a reading log, a Sunday weekly reset, goals, and a 7‑day Google Calendar view.

- **Assignments and travel** load from `data/assignments.csv` and `data/travel.csv`. After that, your edits (checkboxes, points, new items, countries) are saved in that browser's local storage. When you update a CSV in the repo, change `SEED` near the bottom of `index.html` and every browser reloads both CSVs once.
- **Reset from CSV** (on each page) reloads that section from its CSV, replacing edits made in the browser.
- **Download CSV** saves the current data in the same layout as the CSVs. Commit it back to `data/` to share your edits across devices.
- **2026 Wrapped** reads `data/wrapped/workouts.csv`, `books.csv` and `restaurants.csv` and works out the stats and callouts from them, so editing those files updates the page.
- **To-dos, cleaning, books, weekly reset and goals** are checklists saved in the browser you use. The cleaning lists reset daily, weekly, monthly, every 3 months and yearly; habit and priority boxes reset every Monday.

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
