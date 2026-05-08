# Fast-path browser startup

Session-tested improvements for the eFax downloader browser flow.

## Fast path

- Prefer `EFAX_BROWSER_MODE="cdp"` when an already-open browser session is available.
- Reuse the existing eFax tab instead of opening a fresh browser window if one is already present.
- Avoid close-all / duplicate-open browser startup loops when the goal is simply to reach the login or inbox page.

## Why it matters

The slower startup pattern was spending time on browser churn rather than the fax workflow itself.
The fast path reduces overhead and makes the downloader feel responsive again.

## Verification

- Confirm the browser lands on the expected eFax page.
- Confirm login/captcha still works when manual intervention is required.
- If the tab already exists in CDP mode, reuse it rather than relaunching.
