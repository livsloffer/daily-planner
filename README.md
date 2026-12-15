# Olivia’s Daily Planner

A personal dashboard in pink satin: a sidebar of pages for Home, Calendar, Cleaning, Finances, Travel, Birthdays & gifts, Wishlist, Life admin, Books, Journal, Weekly reset and Goals. Each page is built from checklists, with a weekly habit tracker, cleaning lists that reset daily, weekly, monthly, each season and yearly, packing lists, a reading log and a one-line-a-day journal.

- **Your edits are saved in the browser** you use (local storage), so each device keeps its own copy.
- **Google Calendar** shows on Home (today and the next 2 weeks) and on the Calendar page (a week at a time).

## Hosting on GitHub Pages

Settings → Pages → Build and deployment → Source: *Deploy from a branch*, Branch: `main`, folder `/ (root)`. The site appears at `https://livsloffer.github.io/daily-planner/`.

> The site and everything in this repo is readable by anyone with the link. What you type into the planner stays in your browser and is not committed here.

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

Google sign-in doesn't work when `index.html` is opened directly from disk, so serve the folder:

```
python3 -m http.server 8000
```

Then open <http://localhost:8000>.
