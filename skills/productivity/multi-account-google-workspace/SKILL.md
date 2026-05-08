---
name: multi-account-google-workspace
description: Connect and operate multiple Gmail/Google Workspace accounts in Hermes by isolating each account into its own HERMES_HOME account directory and OAuth token.
version: 1.0.0
author: Hermes
license: MIT
metadata:
  hermes:
    tags: [Google, Gmail, OAuth, Multi-account, Workspace]
---

# Multi-account Google Workspace

Use this when the user wants more than one Gmail/Google Workspace account connected at the same time. The bundled `google-workspace` setup uses a single `~/.hermes/google_token.json` by default, so a naive re-auth would overwrite the current account. The reliable pattern is to isolate each account in its own account-specific `HERMES_HOME` directory.

## When to use

- User wants 2+ Gmail accounts connected
- One Gmail account is already authenticated and you must not overwrite it
- You need separate cleanup/automation per mailbox

## Core approach

For each additional Gmail account:

1. Create a dedicated account directory under `~/.hermes/accounts/<sanitized_email>/`
2. Copy the existing `google_client_secret.json` into that directory
3. Run the existing Google Workspace setup script with `HERMES_HOME` pointed at that account directory
4. Send the generated auth URL to the user
5. Have the user paste back the final localhost callback URL
6. Exchange the code using the same account-specific `HERMES_HOME`
7. Verify with `--check`

This preserves the original default account while adding new parallel tokens.

## Naming convention

Sanitize the email into a directory name, for example:

- `gtrebyari@gmail.com` -> `~/.hermes/accounts/gtrebyari_gmail_com`
- `conciergewellnessnp@gmail.com` -> `~/.hermes/accounts/conciergewellnessnp_gmail_com`
- `gilbert.julianjr@student.chaminade.edu` -> `~/.hermes/accounts/gilbert_julianjr_student_chaminade_edu`

## Exact workflow

Assume:
- setup script: `~/.hermes/skills/productivity/google-workspace/scripts/setup.py`
- source client secret: `~/.hermes/google_client_secret.json`

### 1. Prepare the account directory

```bash
python3 - <<'PY'
from pathlib import Path
import shutil
base = Path.home()/'.hermes'
acct_home = base/'accounts'/'gtrebyari_gmail_com'
acct_home.mkdir(parents=True, exist_ok=True)
shutil.copy2(base/'google_client_secret.json', acct_home/'google_client_secret.json')
print(acct_home)
PY
```

### 2. Generate the OAuth URL for that account

```bash
python3 - <<'PY'
from pathlib import Path
import os, subprocess
base = Path.home()/'.hermes'
acct_home = base/'accounts'/'gtrebyari_gmail_com'
env = os.environ.copy()
env['HERMES_HOME'] = str(acct_home)
out = subprocess.run(
    ['python3', str(base/'skills'/'productivity'/'google-workspace'/'scripts'/'setup.py'), '--auth-url'],
    capture_output=True, text=True, env=env
)
print(out.stdout.strip())
PY
```

Send that URL to the user and tell them to sign in with the target Gmail account, approve access, then paste back the final localhost callback URL.

### 3. Exchange the callback URL for a token

```bash
python3 - <<'PY'
from pathlib import Path
import os, subprocess
base = Path.home()/'.hermes'
acct_home = base/'accounts'/'gtrebyari_gmail_com'
env = os.environ.copy()
env['HERMES_HOME'] = str(acct_home)
callback_url = 'http://localhost/?state=...&code=...'
out = subprocess.run(
    ['python3', str(base/'skills'/'productivity'/'google-workspace'/'scripts'/'setup.py'), '--auth-code', callback_url],
    capture_output=True, text=True, env=env
)
print(out.stdout)
PY
```

### 4. Verify

```bash
python3 - <<'PY'
from pathlib import Path
import os, subprocess
base = Path.home()/'.hermes'
acct_home = base/'accounts'/'gtrebyari_gmail_com'
env = os.environ.copy()
env['HERMES_HOME'] = str(acct_home)
out = subprocess.run(
    ['python3', str(base/'skills'/'productivity'/'google-workspace'/'scripts'/'setup.py'), '--check'],
    capture_output=True, text=True, env=env
)
print(out.stdout)
PY
```

A successful result looks like:

```text
AUTHENTICATED: Token valid at /Users/.../.hermes/accounts/<account>/google_token.json
```

## Using the account later

For future Gmail API work, point your code at that account’s token file instead of the default token.

Example:

```python
from pathlib import Path
from google.oauth2.credentials import Credentials
from google.auth.transport.requests import Request
from googleapiclient.discovery import build

TOKEN = Path.home()/'.hermes/accounts/gtrebyari_gmail_com/google_token.json'
SCOPES = [
    'https://www.googleapis.com/auth/gmail.readonly',
    'https://www.googleapis.com/auth/gmail.modify',
]
creds = Credentials.from_authorized_user_file(str(TOKEN), SCOPES)
if creds.expired and creds.refresh_token:
    creds.refresh(Request())
service = build('gmail', 'v1', credentials=creds)
profile = service.users().getProfile(userId='me').execute()
print(profile['emailAddress'])
```

## Important findings

- The default Google Workspace skill is effectively single-account unless you isolate `HERMES_HOME`.
- Re-running auth in the default `~/.hermes` directory risks overwriting the active token.
- Before any multi-account Gmail cleanup, run a quick per-account health check and confirm the resolved mailbox identity with `gmail.users().getProfile(userId='me')`.
- If a token is revoked, skip that account and report it rather than assuming the whole automation failed.
- For Gmail attachment retrieval, use the account-specific `HERMES_HOME` for the mailbox that actually owns the message before downloading or saving anything to OneDrive.
- The same OAuth client secret can be reused for multiple Google accounts, as long as each target account is allowed by the Google OAuth app configuration.
- If Google says the user does not have access to the app and mentions testing/unverified state, add the target Gmail account as a **Test user** in Google Cloud Console -> Google Auth Platform -> Audience.
- The user may paste an error page URL instead of the final localhost callback URL. The valid callback must contain `code=`.
- A practical automation boundary: you can fully automate token health checks, refresh attempts, and fresh auth-link generation, but you cannot bypass Google's browser consent when a refresh token has been revoked. The user still must open the link, approve access, and return the final localhost callback URL.
- Once the user pastes that localhost callback URL, the rest can be automated immediately: run the same account-specific `setup.py --auth-code "FULL_LOCALHOST_URL"` with that account's `HERMES_HOME`, then verify with `--check` and confirm the resolved mailbox identity with `gmail.users().getProfile(userId='me')`.

## Local token monitor + callback-completion helper

A practical low-friction pattern is to keep a local script under `~/.hermes/scripts/` that does two jobs:

1. periodic token-health checks for all configured Google account homes
2. one-shot completion of a pasted OAuth callback URL for a specific account label

Example script path used successfully:
- `~/.hermes/scripts/revalidate_email_tokens.py`

Recommended behavior for that helper script:
- maintain a list/map of account labels -> email -> account-specific `HERMES_HOME`
- run `setup.py --check` with each account's `HERMES_HOME`
- inspect `google_token.json` scopes to distinguish `ok`, `reauth_needed`, and `underscoped`
- when a token is broken or underscoped, auto-generate a fresh `--auth-url`
- support a mode like:
  - `python3 ~/.hermes/scripts/revalidate_email_tokens.py --complete-google-label gtrebyari --callback-url 'http://localhost/?code=...'`
- after exchanging the callback, verify the resolved mailbox identity with Gmail `users().getProfile(userId='me')`

Why this is useful:
- it removes repeated manual shell work after the user pastes the localhost callback URL
- it centralizes token health for multiple accounts
- it makes cron-based monitoring easy

Recommended cron pattern:
- run the helper every few hours
- report which accounts are OK vs. which need reauth
- include fresh `reauth_url` values in the report when an account needs user action

Important practical finding:
- the user-consent click in Google cannot be automated away legitimately, but everything after the callback paste can be automated reliably.
- validating the resolved Gmail address after callback exchange is important, because the OAuth flow can succeed for the wrong signed-in Google account if the user picks the wrong one in the browser.

## Troubleshooting

### Error: token exchange says scope changed

Example symptom:
- `ERROR: Token exchange failed: Scope has changed from ... to ...`

What this usually means in practice:
- The user completed an older OAuth link after a newer `--auth-url` had already been generated
- Or the pasted callback URL came from a stale browser tab/session and no longer matches the current pending PKCE/state data

Reliable fix:
1. Run `--auth-url` again for that specific account directory
2. Send only the newest link to the user
3. Make sure the user signs in with the correct target Google account
4. Have the user paste the full final `http://localhost/...` callback URL immediately after approval
5. Exchange that callback without generating another auth URL in between

Notes:
- The callback `state=` should match the current `google_oauth_pending.json` for that account
- If the returned callback scope list is missing expected scopes, treat it as stale/wrong-session and restart with a fresh auth URL rather than retrying the old code repeatedly

### Error: developer hasn’t given you access / app is being tested

Fix:
- Sign into Google Cloud Console with the OAuth app owner account
- Open Google Auth Platform
- Select the correct project
- Go to `Audience`
- Add the target Gmail account under `Test users`
- Retry the auth flow

### Error: invalid_scope when trying to inspect the connected account

Do not add unrelated identity scopes to an existing token unless the token was granted them. A reliable mailbox identity check is:

```python
gmail.users().getProfile(userId='me').execute()['emailAddress']
```

instead of trying to force extra `userinfo.email` scopes onto an already-issued Gmail token.

## Good use cases

- Connect personal + business + school Gmail accounts simultaneously
- Build per-mailbox cleanup jobs without cross-account confusion
- Preserve one default Gmail while adding more accounts safely
