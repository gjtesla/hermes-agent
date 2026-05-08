---
name: google-messages-browser-bridge
description: Use the user's dedicated Google Messages web bridge on macOS to dry-run and send texts through the paired browser session.
platforms: [macos]
---

# Google Messages Browser Bridge

Use when the user wants Hermes to send a text through the dedicated Google Messages web browser session instead of Twilio or iMessage.

## Bridge paths

Observed current paths:
- Launcher: `/Users/gil/Documents/Projects/server-automation-workspace/hermes-messages-launch.sh`
- Sender: `/Users/gil/Documents/Projects/server-automation-workspace/hermes-google-messages-send.js`
- Chrome profile: `/Users/gil/Library/Application Support/HermesMessagesChromeProfile`

## Workflow

1. Confirm the recipient and message unless the user already gave both clearly.
2. Prefer a dry run first, especially if contact matching may be ambiguous.
3. Use `--restart-browser` for reliability because the bridge expects Chrome with remote debugging.
4. If dry run succeeds, rerun without `--dry-run` to actually send.
5. If the send fails or times out, relaunch/retry with `--restart-browser` and tell the user the message was not sent unless the actual send step succeeds.

## Commands

Dry run:

```bash
node "/Users/gil/Documents/New project/hermes-google-messages-send.js" \
  --target "NAME OR PHONE" \
  --message "MESSAGE TEXT" \
  --dry-run \
  --restart-browser
```

Actual send:

```bash
node "/Users/gil/Documents/New project/hermes-google-messages-send.js" \
  --target "NAME OR PHONE" \
  --message "MESSAGE TEXT" \
  --restart-browser
```

## Notes

- This is browser automation, not a native SMS API.
- Google Messages web can be flaky; a dry run may succeed while the final send times out.
- After a timeout, have the user bring the Google Messages window forward and confirm it is paired and responsive before retrying.
- Report clearly whether the bridge only prepared the message or actually sent it.
