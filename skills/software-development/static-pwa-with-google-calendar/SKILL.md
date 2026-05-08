---
name: static-pwa-with-google-calendar
description: Upgrade a simple local HTML/CSS/JS app into an installable PWA with a mini calendar UI and Google Calendar sync via a tiny Python server.
version: 1.0.0
author: Hermes
license: MIT
metadata:
  hermes:
    tags: [PWA, Google Calendar, local app, JavaScript, Python, mobile, Android]
---

# Static PWA with Google Calendar Sync

Use this when a user has a simple local web app (plain HTML/CSS/JS) and wants:
- Android installability without building a native app first
- a mini calendar/dashboard in the UI
- sync from local app data into Google Calendar
- minimal backend changes

## When to use

Best for apps that already run as static files or a tiny local server and store data in `localStorage`.

Examples:
- workout log
- habit tracker
- meal tracker
- study log
- medication/admin checklist

## Approach

1. Keep the app frontend-first.
2. Store primary user data in `localStorage`.
3. Add a small Python HTTP server only for privileged actions like Google Calendar API calls.
4. Convert the app to a PWA with `manifest.json` + `sw.js`.
5. Expose a small JSON API from the local server for calendar status and sync.

## Implementation steps

### 1. Upgrade data model safely

If the app already has a `localStorage` key, do not break old users.

Pattern:
- introduce a new storage key like `app-name:v2`
- read legacy key as fallback
- normalize old entries into the new shape

Example additions:
- `bodyGroup`
- `calendarSync`
- selected date / month state in memory only

### 2. Add mini calendar UI in the app shell

Good pattern:
- main content on the left
- sticky sidebar/calendar card on the right
- calendar shows month label, prev/next buttons, weekday row, clickable day cells
- mark days with data using a dot and highlighted background
- clicking a date updates a detail panel below the calendar

Useful detail panel sections:
- selected day label
- totals (sets/reps or similar)
- category/body group summary
- per-item summary list
- sync button
- link to synced calendar event if available

### 3. Derive a day summary from raw entries

Instead of storing duplicate summary objects, compute them from entries.

Recommended helper output:
- `entries`
- `setCount` / total count
- `totalReps` or other daily aggregates
- `bodyGroups` / categories used that day
- display title like `Workout - Chest + Arms`
- multiline description suitable for Google Calendar event body

### 4. Add Google Calendar sync through a tiny local Python server

Do not call Google Calendar directly from browser JS when reusing the local machine's existing Hermes auth token.

Preferred server pattern:
- use `http.server.SimpleHTTPRequestHandler` subclass
- keep static file serving
- add JSON endpoints like:
  - `GET /api/calendar/status`
  - `POST /api/calendar/sync`

Token/auth pattern:
- use `~/.hermes/google_token.json`
- scopes: `https://www.googleapis.com/auth/calendar`
- load via `google.oauth2.credentials.Credentials`
- refresh via `google.auth.transport.requests.Request`
- build service via `googleapiclient.discovery.build('calendar', 'v3', credentials=creds)`

Event pattern that worked well:
- create/update all-day events
- `summary`: title derived from category/body group
- `description`: multiline daily breakdown
- `start: {date: YYYY-MM-DD}`
- `end: {date: next_day}`
- if prior event ID exists locally, try update first; if missing/deleted, create new event

Store returned metadata locally per day:
- `eventId`
- `htmlLink`
- `syncedAt`
- `summary`
- `status`

### 5. Make the app installable on Android as a PWA

Required files:
- `manifest.json`
- `sw.js`
- icons (at least 192 and 512)

Manifest minimum:
- `name`
- `short_name`
- `start_url`
- `display: standalone`
- `background_color`
- `theme_color`
- icons

Service worker minimum:
- precache app shell files
- cache-first for local static assets
- fallback to `index.html`

Front-end install UX:
- listen for `beforeinstallprompt`
- stash the event
- show a custom `Install app` button only when available
- otherwise show manual Chrome install instructions

## Validation checklist

After changes:
1. run `python3 -m py_compile server.py`
2. run `node --check app.js`
3. start the server on a free port
4. open in browser
5. verify no JS console errors
6. log a sample item
7. verify calendar day highlights
8. click the day and verify detail panel contents
9. verify Google Calendar auth status endpoint returns connected/authenticated
10. avoid actually creating test calendar events unless desired by the user

## Port conflict finding

A local app may fail because the old server or another process already owns the default port.

Useful flow:
- check listener with `lsof -iTCP:8000 -sTCP:LISTEN -n -P`
- if occupied, either stop the old project server or move to another port like `8123`
- report the live URL clearly to the user

## Pitfalls

- Browser-side Google API calls are the wrong tool here if you already have a local OAuth token available through Hermes.
- Do not overwrite user calendar data blindly; store event IDs locally and update matching events when possible.
- Do not test by creating real calendar events unless the user wants that.
- PWA install button will often stay hidden on desktop/local test flows; still provide manual Android instructions.
- `manifest.json` and `sw.js` usually need a real HTTP server, not `file://`.
- If upgrading storage schema, preserve old entries by loading legacy keys and normalizing them.

## Good fit vs. native app

Start with PWA when the user says “make it an Android app I can install.”
This is usually the fastest path and often satisfies the real need.
Only move to Capacitor/React Native/native APK packaging if they specifically want:
- Play Store deployment
- native plugins/background services
- offline DB beyond `localStorage`
- camera/filesystem integrations beyond browser capability

## User-facing explanation

A good concise explanation is:
- “I made it installable as an Android app-like PWA now.”
- “Open it in Chrome on Android and tap Install app.”
- “If you want, I can also turn it into a real APK next.”
