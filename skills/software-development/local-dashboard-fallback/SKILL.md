---
name: local-dashboard-fallback
description: Build a local dashboard for generated artifacts, verify the server independently, and add a standalone HTML fallback when browser/UI access is unreliable.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [Dashboard, Local-Web, Static-HTML, macOS, Fallback]
---

# Local Dashboard + Standalone Fallback

Use this when you generate reports/JSON/CSV locally and the user wants a website or dashboard on their machine, especially on macOS where opening the browser/UI may be flaky or blocked.

## When to use

- User wants to “view it on a website” for local artifacts
- You can run a local HTTP server, but browser launch/open commands are unreliable
- The dashboard works via curl/browser tools, but the user still says it does not load
- You need a reliable backup that opens directly from Finder without localhost/network access

## Core pattern

1. Build the dashboard as normal
   - Keep site assets in a `site/` folder
   - Serve them with a small Python HTTP server
   - Expose latest output files via a lightweight manifest JSON

2. Verify the server separately from the user’s browser
   - Use `curl http://127.0.0.1:<port>`
   - Check API endpoints such as `/api/status`
   - Use browser tools (`browser_navigate`, `browser_snapshot`, `browser_console`) against localhost to confirm rendering
   - Do not assume “website not loading” means the app is broken

3. If browser/UI access is still unreliable, generate a standalone HTML export
   - Read the latest JSON outputs directly
   - Inline the rendered content into a single `dashboard-latest.html`
   - Save it under the project’s output directory
   - Open and reveal that file in Finder
   - Create a one-click launcher like `open-dashboard.command`

4. Prefer the standalone file as the user-facing fallback
   - It removes dependency on localhost, LAN, JS fetches, and browser security weirdness
   - It is often the most reliable option on remote-controlled Macs or limited UI sessions

## Recommended file layout

- `serve_dashboard.py` — tiny local HTTP server
- `site/index.html` — main dashboard shell
- `site/app.js` — fetches manifest/data and renders UI
- `site/styles.css` — dashboard styles
- `output/dashboard-latest.html` — standalone export fallback
- `open-dashboard.command` — one-click opener for Finder/macOS users

## Practical steps

### A. Local server

- Bind to localhost first for safety; add LAN binding only if needed
- Provide an `/api/status` endpoint that reports:
  - latest files
  - generated timestamp
  - current run state
- Optionally provide `/api/run` to trigger a refresh/scrape

### B. Verification checklist

Before telling the user the site is broken, verify:

1. `curl` returns HTML from `/`
2. `curl` returns JSON from `/api/status`
3. `curl` returns latest manifest/data JSON
4. Browser tools can render the page with no JS errors

If all four pass, the issue is likely browser launch/access, not the dashboard implementation.

### C. Standalone fallback export

Generate a single HTML file by:

1. Reading latest `summary-*.json`, `posts-*.json`, `comments-*.json`
2. Escaping text safely for HTML
3. Rendering key sections directly into the file:
   - run summary
   - top themes
   - top subreddits
   - frequent terms
   - evidence snippets
   - post/comment previews
4. Saving as `output/dashboard-latest.html`
5. Opening it with `open <file>` and revealing it with `open -R <file>`

## macOS-specific notes

- `open http://...` may hang or be blocked in some environments even when the server is healthy
- If browser launch commands are flaky, switch quickly to the standalone HTML approach
- Finder-revealed files are easier for users to trust and open than localhost URLs

## Public access escalation

If the user wants the dashboard reachable from any browser, try a public tunnel only after confirming localhost works.

Recommended order:

1. Verify the app locally first
   - `curl http://127.0.0.1:<port>`
   - `curl http://127.0.0.1:<port>/api/status`
   - browser tools against localhost

2. Prefer Cloudflare quick tunnels when available
   - Install if needed: `brew install cloudflared`
   - Start: `cloudflared tunnel --url http://127.0.0.1:<port> --no-autoupdate`
   - Watch stdout for a `https://...trycloudflare.com` URL
   - Keep the tunnel process alive in the background after capturing the URL
   - Verify the public URL with browser tools before handing it to the user

3. Treat other quick tunnels as less reliable fallbacks
   - `localhost.run` may return a hostname that still fails for users
   - `localtunnel` / `loca.lt` can return `503 Tunnel Unavailable`
   - Do not trust a claimed public URL until you verify it yourself

4. Keep the standalone HTML fallback even after publishing a public URL
   - Public tunnels are temporary and brittle
   - The single-file export is still the most reliable rescue path if the tunnel dies

## User communication pattern

If the user says the site is not loading:

- confirm whether the server is actually healthy via curl/browser tools
- explain that the app is responding but browser access may be the problem
- provide the standalone file path immediately
- open and reveal the file for them

## Pitfalls

- Don’t rely only on background-process logs; the server can be healthy with empty logs
- Don’t keep retrying browser-launch commands after the environment blocks them
- Don’t leave the user dependent on localhost when a static HTML export will solve the problem faster

## Success criteria

- User can access the latest results either through localhost/LAN or by opening a single HTML file
- Latest data is reflected in the dashboard/export
- There is a repeatable one-click way to open the results next time
