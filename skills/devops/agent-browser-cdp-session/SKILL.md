---
name: agent-browser-cdp-session
description: Connect to an existing Chrome/agent-browser CDP session, inspect the endpoint, and recover from stale tab/frame issues.
---

# When to use
Use this when:
- a project says it uses CDP mode
- `agent-browser` is already running and you want to reuse the live browser session
- Playwright or another automation script needs the current DevTools websocket URL
- navigation fails with errors like `Frame has been detached`

# Core idea
A CDP session is an existing Chrome/Chromium browser exposed over the Chrome DevTools Protocol.
In this environment, the quickest way to discover the live endpoint is:

```bash
agent-browser get cdp-url
```

Observed output shape:

```text
ws://127.0.0.1:65275/devtools/browser/<id>
```

That websocket URL can be used directly by Playwright `chromium.connectOverCDP(...)` or by `agent-browser connect <url>` / `agent-browser --cdp <port> ...`.

# Fast commands

## 1. Discover the current CDP endpoint

```bash
agent-browser get cdp-url
```

## 2. Connect with agent-browser by full websocket URL

```bash
agent-browser connect ws://127.0.0.1:65275/devtools/browser/<id>
```

## 3. Connect with agent-browser by port

```bash
agent-browser --cdp 65275 snapshot
```

## 4. Connect from Playwright code

```js
const { chromium } = require("playwright");
const browser = await chromium.connectOverCDP(endpoint);
const context = browser.contexts()[0] || await browser.newContext();
```

# Reliable workflow

1. Get the endpoint:
   - `agent-browser get cdp-url`
2. Confirm the browser session is actually alive.
3. If using Playwright, connect with `chromium.connectOverCDP(endpoint)`.
4. Prefer a fresh tab/page in CDP mode instead of reusing a random existing tab.
5. Navigate only after bringing the new page to front if the workflow depends on the visible browser.

# Important practical finding
When CDP automation reuses an already-open tab, the tab/frame can be unstable.
Observed failure:

```text
Message Center navigation stalled: page.goto: Frame has been detached.
Login navigation stalled: page.goto: Frame has been detached.
```

A better pattern in CDP mode is:
- connect to the existing browser
- create a fresh page with `context.newPage()`
- if navigation still fails with a recoverable frame-detached/tab-closed error, close that tab and open another fresh one
- retry navigation on the fresh tab

# Recovery pattern for frame-detached CDP issues

Use logic like:

```js
function isRecoverableNavigationError(error) {
  const message = String((error && error.message) || "").toLowerCase();
  return (
    message.includes("frame has been detached") ||
    message.includes("target page, context or browser has been closed") ||
    message.includes("execution context was destroyed")
  );
}

async function replaceBrokenPage(page, context) {
  await page.close().catch(() => {});
  const nextPage = await context.newPage();
  await nextPage.bringToFront().catch(() => {});
  return nextPage;
}
```

# Fax-downloader-specific finding
For the user's fax downloader on the Mac mini:
- `EFAX_BROWSER_MODE="cdp"`
- endpoint discovery via `agent-browser get cdp-url` worked
- the failing path was reusing an attached tab that produced `Frame has been detached`
- opening a fresh page in CDP mode fixed the navigation stall
- after the patch, the downloader reached the inbox scan and reported processed rows / no new rows normally

# Verification
A healthy CDP connection usually allows one of these to work:

```bash
agent-browser --cdp 65275 snapshot
agent-browser --cdp 65275 get url
agent-browser --cdp 65275 console
```

For code workflows, success means:
- `connectOverCDP(...)` returns a browser
- you can get or create a context
- a fresh page navigates without frame-detached errors

# Pitfalls
- Reusing an arbitrary existing tab is much less stable than opening a fresh tab.
- CDP can attach to a browser whose visible tab is mid-redirect, stale, or already closing.
- `Frame has been detached` often means the tab itself is the problem, not the credentials.
- A live websocket URL does not guarantee the currently selected page is safe to reuse.
- If a script times out and leaves a lock file, verify the process PID before deleting the lock.

# Good user-facing summary
- "I found the live CDP websocket with `agent-browser get cdp-url`."
- "The issue was the attached tab/session, not the account credentials."
- "Opening a fresh page in the existing CDP browser fixed the frame-detached navigation failure."