---
name: macmini-browser-over-ssh
description: Open and lightly automate a browser on the user's Mac mini over SSH, with practical limits for login prompts, AppleScript, and screenshots.
platforms: [macos]
---

# Mac mini browser control over SSH

Use this when the user wants Hermes to interact with a browser on their Mac mini remotely over SSH.

## When to use

- The user says things like:
  - "do this on my Mac mini"
  - "open this site on my Mac"
  - "use my logged-in browser session"
- You need to leverage the user's existing browser profile/session on a remote macOS machine.

## Preconditions

- SSH access to the Mac mini is already working.
- Prefer the user's existing Chrome or Safari session instead of a fresh remote browser session.
- If the site requires login, expect that password manager, Keychain, Touch ID, or saved-password prompts may require local user interaction.

## Reliable actions

### Open a local PDF or document in Preview

Use this when the user says things like "open it on my Mac mini" and the target is a local file path rather than a website.

```bash
ssh -i ~/.ssh/agent/id_ed25519_macmini_hermes -o IdentitiesOnly=yes gil@Gilberts-Mac-mini.local \
  'open -a Preview "/absolute/path/to/file.pdf" && echo OPENED'
```

Notes:
- This worked for opening a OneDrive-hosted insurance PDF on the user's Mac mini.
- Prefer `Preview` for PDFs instead of trying to force a browser open.
- Quote the full path carefully, especially when the path contains spaces, apostrophes, or parentheses.
- If the user is already sitting at the Mac mini, a successful `OPENED` is usually sufficient verification.

### Open a URL in Chrome

```bash
ssh -i ~/.ssh/agent/id_ed25519_macmini_hermes -o IdentitiesOnly=yes gil@Gilberts-Mac-mini.local \
  'open -a "Google Chrome" "https://example.com" && echo OPENED'
```

This is more reliable than trying to drive Chrome with AppleScript immediately.

### Open a URL in Safari

```bash
ssh -i ~/.ssh/agent/id_ed25519_macmini_hermes -o IdentitiesOnly=yes gil@Gilberts-Mac-mini.local \
  'open -a "Safari" "https://example.com" && echo OPENED'
```

### Verify installed browsers

```bash
ssh ... 'osascript -e '\''id of application "Google Chrome"'\'' 2>/dev/null || true; \
         osascript -e '\''id of application "Safari"'\'' 2>/dev/null || true; \
         osascript -e '\''id of application "Microsoft Edge"'\'' 2>/dev/null || true'
```

### Check whether Chrome/Safari processes are running

```bash
ssh ... "ps aux | egrep 'Google Chrome|Safari|Microsoft Edge' | egrep -v 'egrep' || true"
```

## Useful discovery

### Find recently visited course/site URLs from Chrome history

If the browser UI is hard to query directly, Chrome history can help determine whether the user already opened the target site.

```bash
ssh ... "python3 - <<'PY'
import os, sqlite3, tempfile, shutil
p=os.path.expanduser('~/Library/Application Support/Google/Chrome/Default/History')
if os.path.exists(p):
    tmp=tempfile.mktemp()
    shutil.copy2(p,tmp)
    con=sqlite3.connect(tmp)
    cur=con.cursor()
    for row in cur.execute(\"select datetime(last_visit_time/1000000-11644473600,'unixepoch','localtime'), title, url from urls order by last_visit_time desc limit 20\"):
        print(' | '.join(str(x or '') for x in row))
    con.close()
else:
    print('NO_CHROME_HISTORY')
PY"
```

## Important limitations / findings

### Saved-password / Keychain login is usually not remotely completable

Even if the user says the password is saved, Hermes often cannot trigger or accept Chrome autofill, Keychain, Face ID, Touch ID, or local confirmation prompts over plain SSH.

Practical guidance:
- Open the login page for the user.
- Ask the user to locally approve autofill or login.
- Resume once they say "logged in".

### AppleScript browser control may hang or time out over SSH

Trying to enumerate tabs or directly set `URL of active tab of front window` in Chrome via `osascript` can time out in remote/headless contexts.

Observed failure mode:
- SSH command times out after ~30 seconds while sending AppleScript to Chrome.

Preferred fallback:
- use `open -a "Google Chrome" <url>` instead of deeper AppleScript control.

### `screencapture` may fail over headless SSH sessions

Observed failure:

```text
could not create image from display
```

Interpretation:
- the remote SSH session may not have access to the active GUI display/session.
- do not rely on `screencapture` for verification in a headless login context.

Fallbacks:
- ask the user to confirm what they see locally
- use browser history / process checks / file checks instead

## Recommended workflow

1. Verify SSH connectivity.
2. Open the target URL in the user's preferred browser with `open -a`.
3. If login is required, ask the user to approve saved-password/Keychain prompts locally.
4. After login, continue with allowed actions such as:
   - checking for download buttons
   - locating already-downloaded files
   - copying local files to Desktop
5. If visual confirmation is needed, do not assume `screencapture` will work over SSH.

## Pitfalls

- A remote browser opened over SSH may not expose tabs cleanly to AppleScript.
- Saved passwords being present does not mean Hermes can submit them remotely.
- GUI-dependent actions can fail silently or hang.
- For course/video sites, do not promise extraction/downloading unless the content is plainly downloadable and accessible without bypassing protections.

## User messaging template

Use language like:
- "I opened the page on your Mac mini."
- "If Chrome prompts for saved password/Keychain approval, you’ll need to approve that locally."
- "Reply 'logged in' once you’re through, and I’ll continue."
