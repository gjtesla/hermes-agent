# Repeat sender promo cleanup

Session-learned playbook for Gmail promo cleanup across accounts.

## Reliable pattern

- Search broadly first: `category:promotions in:anywhere`
- Group results by sender
- Treat *repeat senders* as persistent promo sources
- Treat *one-off senders* as disposable promos

## Action mapping

- Repeat sender promos -> move to `SPAM`
- One-off promos -> move to `TRASH`
- Remove from `INBOX` at the same time

## Important Gmail API limitation

The current Gmail toolset exposes message label modification, not a true sender-block action.
For this environment, *Spam is the closest practical block-equivalent*.

## Safety / workflow notes

- Verify the mailbox token before destructive cleanup
- If a mailbox token is revoked, skip it and report the account rather than failing the whole run
- Use `gmail.users().getProfile(userId='me')` to confirm the mailbox identity before modifying anything

## Good report shape

- email address
- promo messages scanned
- repeat senders found
- messages moved to Spam
- messages moved to Trash
- remaining promo inbox count
- skipped accounts / auth failures
