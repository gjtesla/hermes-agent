# Login stall and browser fronting

Observed on the Mac mini fax downloader run:

- `npm run download` opens eFax in the existing Chrome session.
- It can stall at manual captcha/login and wait indefinitely for user action.
- To make the page visible again, bring Chrome to the front on the Mac mini:

```bash
ssh -i ~/.ssh/agent/id_ed25519_macmini_hermes -o IdentitiesOnly=yes gil@Gilberts-Mac-mini.local \
  'open -a "Google Chrome" && osascript -e "tell application \"Google Chrome\" to activate" && echo ACTIVATED'
```

Notes:
- The command only fronted the browser; it did not bypass the login/captcha.
- After fronting, ask the user to finish login locally, then resume the downloader.
