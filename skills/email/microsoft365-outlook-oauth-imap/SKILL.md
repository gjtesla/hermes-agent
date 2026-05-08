---
name: microsoft365-outlook-oauth-imap
description: Connect a Microsoft 365 business mailbox to Hermes using Microsoft Entra app registration plus OAuth2 for Outlook IMAP/SMTP scopes.
version: 1.0.0
author: Hermes
license: MIT
metadata:
  hermes:
    tags: [Outlook, Microsoft 365, Entra, OAuth2, IMAP, SMTP, Email]
---

# Microsoft 365 Outlook OAuth via Entra + IMAP

Use this when a Microsoft 365 business mailbox needs Hermes access and basic IMAP username/password login fails.

## When to use

- The mailbox is a Microsoft 365 / Office 365 business account
- IMAP login with password fails
- You need OAuth-based mailbox access for IMAP/SMTP-style automation
- The user can sign into Microsoft Entra admin center or get tenant admin consent

## What worked in practice

A working setup required all of these:

1. Microsoft Entra app registration
2. Supported account type: single tenant / organizational directory only
3. Authentication:
   - redirect URI `http://localhost`
   - platform: mobile and desktop applications
   - `Allow public client flows = Yes`
4. API permissions with admin consent:
   - `offline_access`
   - `openid`
   - `email`
   - `IMAP.AccessAsUser.All`
   - `SMTP.Send`
   - optionally `User.Read`
5. Use the tenant-specific authorize URL, not a generic consumer flow
6. Exchange the localhost callback URL using PKCE

## Important findings

- If Microsoft shows `AADSTS500113: No reply address is registered for the application`, the redirect URI is missing. Add `http://localhost` under Authentication.
- If Microsoft shows a duplicate redirect URI error, that usually means `http://localhost` is already present; stop re-adding it and move on.
- If the token exchange says the request must contain `client_assertion` or `client_secret`, the app is not behaving like a public client yet. Re-check `Allow public client flows = Yes` and save again.
- Do not mix multiple resource audiences in one token exchange scope set. Outlook IMAP/SMTP scopes and Microsoft Graph scopes should not be combined casually in the same token request.
- A token with audience `outlook.office.com` can work for Outlook mail access even if a Microsoft Graph `/me` test fails with `Invalid audience`.

## Entra setup steps

1. Go to `https://entra.microsoft.com/`
2. Open `App registrations`
3. Create `New registration`
4. Recommended values:
   - Name: `Hermes Outlook Access`
   - Supported account types: `Accounts in this organizational directory only`
5. Open the new app
6. Save:
   - Application (client) ID
   - Directory (tenant) ID
7. Open `Authentication`
8. Add redirect URI:
   - platform: `Mobile and desktop applications`
   - URI: `http://localhost`
9. In Authentication settings, set `Allow public client flows = Yes`
10. Open `API permissions`
11. Add Microsoft permissions / delegated permissions:
   - `offline_access`
   - `openid`
   - `email`
   - `IMAP.AccessAsUser.All`
   - `SMTP.Send`
   - optionally `User.Read`
12. Click `Grant admin consent`

## Hermes-side PKCE flow

Store a pending OAuth session in a dedicated account directory, for example:

- `~/.hermes/accounts/gil_aloha_cc_com/microsoft_oauth_pending.json`
- `~/.hermes/accounts/gil_aloha_cc_com/microsoft_token.json`

Generate a PKCE authorize URL with:
- tenant-specific authorize endpoint: `https://login.microsoftonline.com/<tenant_id>/oauth2/v2.0/authorize`
- response type `code`
- redirect URI `http://localhost`
- response mode `query`
- scopes for Outlook mail access, for example:
  - `openid`
  - `email`
  - `offline_access`
  - `https://outlook.office.com/IMAP.AccessAsUser.All`
  - `https://outlook.office.com/SMTP.Send`

Have the user log in, then paste the full final localhost URL back.

Exchange the code at:

- `https://login.microsoftonline.com/<tenant_id>/oauth2/v2.0/token`

using:
- `client_id`
- `grant_type=authorization_code`
- `code`
- `redirect_uri=http://localhost`
- `code_verifier`

Do not assume a client secret is needed if the app is configured as a public client.

## Minimal Python outline

```python
import base64, hashlib, json, secrets, urllib.parse, requests
from pathlib import Path

client_id = '...'
tenant_id = '...'
redirect_uri = 'http://localhost'
scopes = [
    'openid',
    'email',
    'offline_access',
    'https://outlook.office.com/IMAP.AccessAsUser.All',
    'https://outlook.office.com/SMTP.Send',
]

code_verifier = base64.urlsafe_b64encode(secrets.token_bytes(48)).decode().rstrip('=')
code_challenge = base64.urlsafe_b64encode(hashlib.sha256(code_verifier.encode()).digest()).decode().rstrip('=')
state = secrets.token_urlsafe(24)

params = {
    'client_id': client_id,
    'response_type': 'code',
    'redirect_uri': redirect_uri,
    'response_mode': 'query',
    'scope': ' '.join(scopes),
    'state': state,
    'code_challenge': code_challenge,
    'code_challenge_method': 'S256',
}
auth_url = f'https://login.microsoftonline.com/{tenant_id}/oauth2/v2.0/authorize?' + urllib.parse.urlencode(params)
print(auth_url)

# later, after localhost callback URL is pasted back:
resp = requests.post(
    f'https://login.microsoftonline.com/{tenant_id}/oauth2/v2.0/token',
    data={
        'client_id': client_id,
        'grant_type': 'authorization_code',
        'code': code,
        'redirect_uri': redirect_uri,
        'code_verifier': code_verifier,
    },
)
print(resp.json())
```

## IMAP auth pattern

Once you have an Outlook access token, IMAP auth can use XOAUTH2 against:

- host: `outlook.office365.com`
- port: `993`

Pattern:

```python
import imaplib

def xoauth2(user, token):
    return f'user={user}\x01auth=Bearer {token}\x01\x01'

m = imaplib.IMAP4_SSL('outlook.office365.com', 993)
m.authenticate('XOAUTH2', lambda x: xoauth2('user@domain.com', access_token).encode())
```

## Good verification steps

- Confirm token exchange returns `access_token` and `refresh_token`
- Save token JSON under a dedicated account directory
- Test IMAP XOAUTH2 login
- List mailboxes with `LIST`
- Avoid using Microsoft Graph as the only success check when the token is for Outlook scopes

## Outlook cleanup / sorting findings

### Reliable IMAP folder automation

Practical findings from Outlook mailbox cleanup automation:

- Folder names with spaces can fail on `CREATE` with `BAD [Command Argument Error. 12]` even when selecting built-in folders with quotes works. For custom folders created over IMAP, prefer simple underscore names like:
  - `System_Alerts_eFax`
  - `Payers_AlohaCare`
  - `Business_Internal_AlohaCC`
  - `Personal_General`
- For moving messages, `COPY` + `STORE +FLAGS (\\Deleted)` + `EXPUNGE` one-by-one is slow but reliable. Bulk move semantics and `UID MOVE` can be inconsistent enough to leave messages behind or produce misleading counts.
- Refresh the Outlook OAuth token before later IMAP sessions. Reusing an older saved access token can produce `AuthFailed:LogonDenied-None-OAuthLog:AuthExc_Auth Failed` even though the refresh token is still valid.
- A good cleanup pattern is:
  1. create/verify destination folders
  2. rebucket misfiled mail from broad legacy folders into more specific folders
  3. sort current `INBOX` by exact sender/domain rules
  4. move any remaining inbox mail into a catch-all folder like `Personal_General`
  5. separately move stale code/reset mail older than a threshold into `Deleted Items`

### Best immediate-arrival sorting method

Hermes can poll every few hours and clean aggressively, but true immediate sorting is better done with native Outlook Rules in Outlook Web / Exchange.

Recommended pattern:
- Use Outlook Rules for instant sender/domain-based moves on arrival
- Keep Hermes cron cleanup as a backstop for rebucketing, stale alert deletion, and reporting

Suggested Outlook rule order (specific before broad, with “stop processing more rules” when available):
- `message@inbound.efax.com` -> `System_Alerts_eFax`
- security/reset senders (`noreply@hsag.com`, `notifications@administep.com`, `noreply-aconline@alohacare.org`, `donotreply@azahcccs.gov`, Microsoft account-security senders) -> `System_Alerts_Codes`
- `officeally.com` -> `Vendors_OfficeAlly`
- Adobe senders -> `Vendors_Adobe`
- `alohacare.org` -> `Payers_AlohaCare`
- `uhc.com` -> `Payers_UHC`
- `dhs.hawaii.gov` -> `Payers_DHS_Hawaii`
- `administep.com` -> `Payers_AdminisTEP`
- `comties.com` -> `Compliance_Comties`
- `aloha-cc.com` / `sharepointonline.com` / Intuit workforce mail -> `Business_Internal_AlohaCC`
- known care-home external contacts -> `Business_Internal_CareHome`

## Common pitfalls

- Wrong page: users often land in tenant overview instead of the app registration itself
- Wrong authentication page: make sure changes are inside the specific app, not global tenant authentication methods
- Missing admin consent
- Mixing Graph and Outlook scopes in one request
- Assuming a Graph API 401 means Outlook auth failed; it can simply be the wrong audience
- Trying to make Hermes polling behave like true push-time Outlook sorting; use native Outlook Rules for immediate arrival handling
- Using custom folder names with spaces during IMAP automation; prefer underscore names for reliability
- Hermes browser automation and the user's visible local browser session are separate. A remote browser tool may open Outlook sign-in but will not inherit the user's existing Microsoft login cookies from their local browser.
- Launching a visible local Camoufox window can help the user complete sign-in on their machine, but Hermes still cannot directly "see" or control that GUI without an explicit automation script wired to that local browser instance.
- For Outlook Rules setup, the practical approach is often: use Outlook Web in the user's own visible browser for rule creation, and keep Hermes IMAP cleanup as the 4-hour backstop.
