---
name: efax-downloader
description: Run the Aloha eFax downloader on the Mac mini, retrieve new faxes, and process them into the expected OneDrive intake flow.
version: 1.0.0
author: Hermes
license: MIT
---

# eFax Downloader

Use this skill for the Mac mini eFax downloader project in `server-automation-workspace`.

## Main Path

- Project: `/Users/gil/Documents/Projects/server-automation-workspace/Fax downloader`

## Primary Commands

Run downloader:

```bash
cd '/Users/gil/Documents/Projects/server-automation-workspace/Fax downloader' && npm run download
```

Dry-run processing:

```bash
cd '/Users/gil/Documents/Projects/server-automation-workspace/Fax downloader' && npm run process:dry
```

Process against the main OneDrive source:

```bash
cd '/Users/gil/Documents/Projects/server-automation-workspace/Fax downloader' && npm run process -- --source "$HOME/Library/CloudStorage/OneDrive-AlohaCareConnectionsLLC/ADMIN's files - 5. Patient Referrals (fax)/00 New Downloads"
```

## What To Check

- Whether new faxes were downloaded successfully
- Whether OCR/processing ran cleanly
- Whether output landed in the expected intake folders
- Whether login/captcha/manual-auth steps blocked the run

## Operating Rules

- Prefer `process:dry` before destructive or bulk processing changes
- Keep command output concise; summarize counts, failures, and destination paths
- If browser auth is required, say exactly what needs user intervention
- If debugging, inspect the specific script or failing command rather than re-reading the whole repo
- Prefer the fast path: `EFAX_BROWSER_MODE="cdp"` with an already-open browser session, which reuses an existing eFax tab when available instead of reopening everything from scratch
- See `references/fast-path-browser.md` for the session-tested browser startup shortcut.
