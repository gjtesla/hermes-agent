---
name: google-messages-telegram-bridge
description: Monitor unread Google Messages from the dedicated browser session and relay notifications to Telegram, with quick-reply support using the latest unread thread.
platforms: [macos]
---

# Google Messages Telegram Bridge

Use this when the user wants Hermes to watch Google Messages for unread conversations and surface them in Telegram so they can text from Telegram with Hermes acting as the bridge.

## Workspace

Project files live in:

- `/Users/gil/Documents/Projects/server-automation-workspace/hermes-google-messages-send.js`
- `/Users/gil/Documents/Projects/server-automation-workspace/hermes-google-messages-watch.js`
- `/Users/gil/Documents/Projects/server-automation-workspace/hermes-google-messages-reply.js`
- `/Users/gil/Documents/Projects/server-automation-workspace/hermes-google-messages-last-messages.js`
- `/Users/gil/Documents/Projects/server-automation-workspace/hermes-google-messages-focus.py`
- `/Users/gil/Documents/Projects/server-automation-workspace/hermes-google-messages-telegram-notify.py`
- `/Users/gil/Documents/Projects/server-automation-workspace/hermes-messages-launch.sh`

Chrome profile:

- `/Users/gil/Library/Application Support/HermesMessagesChromeProfile`

Persistent state/logs:

- watch state: `/Users/gil/.hermes/google-messages-bridge/watch-state.json`
- bridge config: `/Users/gil/.hermes/google-messages-bridge/config.json`
- poller logs:
  - `/Users/gil/.hermes/google-messages-bridge/poller.log`
  - `/Users/gil/.hermes/google-messages-bridge/poller.err.log`
- optional LaunchAgent plist path if you revisit launchd later:
  - `/Users/gil/Library/LaunchAgents/com.hermes.google-messages-telegram-bridge.plist`

## What the bridge does

1. Reuses the dedicated Google Messages Chrome app running on CDP port `9223`.
2. Detects unread conversations by checking for Google Messages unread CSS markers like:
   - `.text-content.unread`
   - `.list-item-info.unread`
   - bold conversation name/snippet fallback (`font-weight >= 600`)
3. Stores the latest unread thread in the watch-state JSON file.
4. Sends Telegram notifications only for reply-style unread conversations by default — i.e. the latest message is from them and one of the preceding few visible messages is from you.
5. Lets Hermes send a quick reply back to the latest unread thread when the user says something like `reply: On my way`.

## Commands

### Inspect unread state

```bash
cd /Users/gil/Documents/Projects/server-automation-workspace
node ./hermes-google-messages-watch.js --json
```

### Dry-run quick reply to the latest unread thread

```bash
cd /Users/gil/Documents/Projects/server-automation-workspace
node ./hermes-google-messages-reply.js --message "On my way" --dry-run
```

### Real quick reply to the latest unread thread

```bash
cd /Users/gil/Documents/Projects/server-automation-workspace
node ./hermes-google-messages-reply.js --message "On my way"
```

### Real reply to a specific target

```bash
cd /Users/gil/Documents/Projects/server-automation-workspace
node ./hermes-google-messages-reply.js --target "Babe" --message "On my way"
```

### Fetch the last 5 visible messages from the current/latest thread

```bash
cd /Users/gil/Documents/Projects/server-automation-workspace
node ./hermes-google-messages-last-messages.js --count 5
```

JSON form:

```bash
cd /Users/gil/Documents/Projects/server-automation-workspace
node ./hermes-google-messages-last-messages.js --count 5 --json
```

### Show or change reply-focus config

Show current config:

```bash
cd /Users/gil/Documents/Projects/server-automation-workspace
python3 ./hermes-google-messages-focus.py show
```

Focus on one person:

```bash
cd /Users/gil/Documents/Projects/server-automation-workspace
python3 ./hermes-google-messages-focus.py set "Babe"
```

Clear focus:

```bash
cd /Users/gil/Documents/Projects/server-automation-workspace
python3 ./hermes-google-messages-focus.py clear
```

Change poll interval:

```bash
cd /Users/gil/Documents/Projects/server-automation-workspace
python3 ./hermes-google-messages-focus.py interval 20
```

### Dry-run Telegram notifier

```bash
cd /Users/gil/Documents/Projects/server-automation-workspace
HERMES_MESSAGES_DRY_RUN=1 python3 ./hermes-google-messages-telegram-notify.py
```

## Background poller workflow

The most reliable currently working setup is a long-running shell poller started from Hermes/the terminal context:

```bash
cd /Users/gil/Documents/Projects/server-automation-workspace
bash ./hermes-google-messages-telegram-poller.sh
```

That poller:

- now defaults to every 20 seconds
- posts notifications to Telegram chat id `8129929063` by default
- loads Telegram bot credentials from env vars or `~/.hermes/.env`
- defaults to response-only mode via `HERMES_MESSAGES_ONLY_RESPONSES=1`
- defaults to 1:1 conversations only via `HERMES_MESSAGES_ONLY_DIRECT=1`
- defaults to a 12-hour reply window via `HERMES_MESSAGES_REPLY_WINDOW_HOURS=12`
- checks the last few visible thread messages and only alerts when the newest message is from them and a recent prior message was from you
- can optionally focus on one contact by setting `HERMES_MESSAGES_FOCUS_NAME` in `~/.hermes/google-messages-bridge/config.json`
- logs to `~/.hermes/google-messages-bridge/poller.log`

## LaunchAgent pitfall

A LaunchAgent attempt was created but hit macOS privacy/TCC issues when launchd tried to read scripts under `~/Documents/Projects/...`:

```text
Operation not permitted
```

So for now prefer the shell poller unless the bridge scripts are relocated outside a protected folder or launchd/TCC permissions are adjusted.

## Expected Telegram UX

- Hermes posts a concise notification when a new unread Google Messages conversation appears or when the unread snippet changes.
- Hermes includes a reminder that `reply: <message>` will default to the latest unread thread.
- If the user wants a specific contact instead, use the normal Google Messages send flow with an explicit target.

## Important limitations

- This is still browser automation against Google Messages for web, not a native SMS API.
- The current notification target defaults to Telegram Home chat `8129929063`, not necessarily the exact current Telegram thread.
- The quick-reply shortcut uses the latest unread conversation from the watch state file. If multiple unread threads exist, it may not be the one the user intended. In that case, send with an explicit target.
- The last-message extractor depends on the currently opened/redirected Google Messages thread; Google Messages can sometimes redirect from a stored unread href to whatever thread the UI currently resolves first, so always verify the returned thread name before summarizing.
- Google Messages DOM/CSS can change, so if unread detection stops working, re-check the selectors and patch the watcher/extractor.

## Verification

1. `node ./hermes-google-messages-watch.js --json` shows unread conversations.
2. `node ./hermes-google-messages-reply.js --message "Test" --dry-run` prepares a draft for the latest unread thread.
3. `launchctl list | grep com.hermes.google-messages-telegram-bridge` shows the agent loaded.
4. A Telegram startup/notification message reaches chat `8129929063`.
