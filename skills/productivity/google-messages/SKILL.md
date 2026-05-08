---
name: google-messages
description: Send text messages through the dedicated Google Messages web bridge on this Mac. Use when the user wants Hermes to text someone via the logged-in Google Messages browser session instead of Twilio or iMessage.
platforms: [macos]
---

# Google Messages

Use the local Google Messages browser bridge in this workspace:

- Launcher: `/Users/gil/Documents/Projects/server-automation-workspace/hermes-messages-launch.sh`
- Sender: `/Users/gil/Documents/Projects/server-automation-workspace/hermes-google-messages-send.js`

This bridge uses the dedicated Chrome profile at:

- `/Users/gil/Library/Application Support/HermesMessagesChromeProfile`

## When to Use

- The user asks Hermes to send a text via Google Messages
- The user wants to text from the paired Android phone/session in Google Messages for web
- Hermes should use the logged-in dedicated browser instead of native Hermes SMS

## Rules

1. Confirm recipient and message content before actually sending unless the user has already clearly specified both.
2. Prefer a dry run first when testing or when you are not sure the contact match is correct.
3. Use `--restart-browser` when reliability matters, because the bridge needs Chrome started with remote debugging.
4. Do not send bulk messages without explicit approval.
5. If the browser bridge fails, explain the failure and suggest retrying with `--restart-browser`.

## Commands

Dry run:

```bash
node "/Users/gil/Documents/Projects/server-automation-workspace/hermes-google-messages-send.js" \
  --target "NAME OR PHONE" \
  --message "MESSAGE TEXT" \
  --dry-run \
  --restart-browser
```

Actual send:

```bash
node "/Users/gil/Documents/Projects/server-automation-workspace/hermes-google-messages-send.js" \
  --target "NAME OR PHONE" \
  --message "MESSAGE TEXT" \
  --restart-browser
```

## Recommended Workflow

1. If the user is testing, run a dry run first.
2. If the dry run succeeds and the user wants delivery, rerun without `--dry-run`.
3. If the actual send fails even though the dry run succeeded, check the exact error:
   - if the send button click times out with a Playwright error like `locator.click: Timeout 30000ms exceeded` and the message text is visibly composed in the thread, the Google Messages UI may have a hidden/non-clickable send button even though the composer is focused.
   - relaunch the dedicated browser with:
     ```bash
     bash "/Users/gil/Documents/Projects/server-automation-workspace/hermes-messages-launch.sh"
     ```
   - then retry with a dry run first
   - if `--restart-browser` keeps failing after relaunch, try the dry run and real send again **without** `--restart-browser`; this recovered a flaky session in practice.
   - if the compose box has focus and the typed message is visible, pressing `Enter` from the composer can succeed even when clicking the send button fails. The current sender script has been patched to use this fallback automatically.
4. Report whether the bridge prepared the message or actually sent it.

## Notes

- This is browser automation, not native Hermes SMS support.
- Contact matching depends on Google Messages web UI and may need a retry if the wrong conversation is selected.
- A successful dry run does not guarantee the real send will complete on the first attempt.
- In practice there are two distinct failure modes:
  - `page.waitForFunction: Timeout 60000ms exceeded.` while the dry run still works, or while trying to resolve/open a conversation.
  - `locator.click: Timeout 30000ms exceeded.` for `button[data-e2e-send-text-button]` even though the typed message is visibly present in the conversation.
- When the second case happens, the send button may exist in the DOM but not be visible/clickable. If the composer is focused, sending via keyboard `Enter` can work; the local sender script now falls back to this automatically.
- When the first case happens for a specific contact or group (for example a group thread like `siblings`), the most reliable recovery is to have the user manually open that exact conversation in the dedicated Google Messages window, then retry.
- If the bridge or watcher cannot read messages, inspect the current CDP page state (for example via `curl http://127.0.0.1:9223/json/list` or a Playwright page dump). If the active Messages page is `https://messages.google.com/web/unableToConnect` or the title/body says `Google Messages for web: Trying to connect` / `Can't connect to your phone`, the issue is not a selector bug — the browser session is disconnected from the phone.
- In that disconnected state, do not claim you can read or send texts. Tell the user to reopen Google Messages on the phone, make sure the phone has Wi‑Fi or mobile data, toggle connectivity or reopen the app, and then retry. `Refresh` / `Use here` in the web UI may not recover it if the phone itself is unreachable.
- Relaunching the dedicated Hermes Messages browser and retrying the dry run + send sequence can still recover some flaky sessions.
- If repeated sends time out, tell the user to check that the dedicated Google Messages Chrome window is open, paired, fully loaded, and showing the intended conversation before retrying.
