---
name: multi-account-gmail-aggressive-cleanup
description: Triage and clean multiple Gmail accounts using focused searches, bulk actions, and clear account-by-account reporting.
version: 1.1.0
author: Hermes
license: MIT
---

# Multi-Account Gmail Aggressive Cleanup

Use this when the goal is inbox cleanup across more than one Gmail account.

## Approach

- Work one account at a time
- Use the narrowest search query possible
- Summarize counts before destructive actions
- Prefer batch archive/delete only after confirming the target set is correct

## Recommended Flow

1. Identify the target account.
2. Verify the mailbox token and resolved email address before destructive actions.
3. Run focused searches like:
   - unread promotions
   - old notifications
   - large attachment mail
   - automated mail from specific senders
4. Report the count and examples.
5. Group promo results by sender.
6. Apply the requested cleanup action.
7. Confirm the result and move to the next account.

## Query Ideas

- `category:promotions older_than:30d`
- `label:unread older_than:14d`
- `has:attachment older_than:90d`
- `from:noreply@... older_than:30d`
- `category:promotions in:anywhere` when you want to identify repeat senders across Inbox/Trash/Spam

## Rules

- Say which account is being modified
- Avoid broad blind deletion without a query preview
- For Gmail-only tasks, prefer lighter Gmail tooling when available
- Keep results compact: counts, query used, action taken, and exceptions
- If cleanup reveals a file-sharing follow-up (e.g. sending a policy PDF), hand off to the Google Workspace attachment workflow rather than trying to force it into the cleanup flow
- If the user says "block it" and the current Gmail tooling only supports message label changes, treat `SPAM` as the block-equivalent for repeat senders
- If a mailbox auth token is revoked, do not keep retrying the cleanup blindly; report the skipped mailbox and continue with the others
