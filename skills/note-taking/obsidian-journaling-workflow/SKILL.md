---
name: obsidian-journaling-workflow
description: "Use when capturing conversation activity, user requests, files, or generated artifacts into an Obsidian journal so the note stays complete and organized by the right session section."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [obsidian, journaling, notes, daily-notes, transcript-capture]
    related_skills: [hermes-agent, ocr-and-documents]
---

# Obsidian Journaling Workflow

## Overview

Use this skill when the user wants chat activity preserved in Obsidian, especially when requests, actions, attached files, and generated outputs should be reflected in the same day’s journal note. The goal is not to dump raw transcript noise, but to leave a faithful, useful record in the correct daily note and correct section.

This skill is especially important for users who treat Hermes conversations as part work log, part journal, and expect the note to be updated continuously rather than only at the end.

## When to Use

- The user says to log, journal, transfer, sync, or file the conversation into Obsidian.
- The user wants "everything" they do or ask captured in notes.
- The task includes attachments, screenshots, PDFs, generated files, or status updates that should be reflected in the journal.
- The user refers to a named session area such as Hermes-Coding, Daily Coding, journaling, scheduling, or another recurring note section.

Do not use this skill for:
- One-off note drafts the user only wants in chat.
- Temporary scratch summaries that should not be persisted.
- Sensitive secrets that should not be copied into notes.

## Core Rules

1. **Capture both asks and actions.** Record what the user asked for and what Hermes actually did.
2. **Use the same-day note unless the user says otherwise.** Default to the journal note for the current local date relevant to the workflow.
3. **File under the appropriate session section.** Match the chat or workflow context rather than forcing everything into one generic heading.
4. **Include relevant artifacts.** Mention attachments, created files, edited files, and important output locations.
5. **Prefer concise factual bullets over full raw transcript dumps.** Preserve meaning, decisions, and results.
6. **Exclude secrets and ephemeral noise.** Never journal credentials, tokens, or long irrelevant debug spam.

## Section Resolution

Resolve the destination section before writing:

1. Identify the active context:
   - Hermes-Coding chat -> Daily Coding / Hermes-Coding section.
   - Hermes-Journaling or scheduling-focused chat -> journaling/scheduling section used by that note.
   - Another named workflow -> closest matching existing heading in the daily note.
2. If the note already has the relevant heading, append there.
3. If it does not, create a clearly named heading that matches the established session/workflow.
4. Preserve the user’s existing note style when possible.

## Daily Note Path

Common convention:

- `Journal/YYYY-MM-DD.md`

Active synced-vault convention observed in this environment:

- `/Users/gil/Library/CloudStorage/OneDrive-Personal/Knowledge`
- daily notes live at `Journal/YYYY/YYYY-MM/YYYY-MM-DD Weekday.md`
- example: `Journal/2026/2026-05/2026-05-07 Thursday.md`

The older local vault at `/Users/gil/Documents/Obsidian Vault` still exists, but it is not the open synced vault. Treat it as stale unless Obsidian's vault registry says otherwise.

Typical structure:

- H1 title with the date
- Session-specific subsections beneath it
- Bullet entries for actions, requests, outcomes, and file references

If the vault or note pattern is already known from memory or the repo, use that instead of asking.

## Vault Selection and Sync Verification

When the user reports that Obsidian looks blank, stale, or out of sync:

1. Verify the exact on-disk note path in the active synced vault, not just the local vault.
2. Check for template/system notes that can be mistaken for the real daily note.
3. Confirm the same daily note exists in the synced vault path the user actually opens on Android or another client.
4. Re-read the saved file after writing to ensure the content landed in the correct file.

Do not assume the Mac mini local vault is the authoritative source if the user’s visible client is synced through OneDrive or another external path.

## What to Capture

For each relevant exchange, include the minimum useful set:

- User request or instruction
- Key clarifications or workflow preferences
- Actions performed by Hermes
- Files read, created, edited, moved, or delivered
- Important findings, decisions, and final outcomes
- Any follow-up state the user will care about later

For attachments and generated artifacts, add:

- Filename
- Short description of what it was used for
- Saved path or destination if meaningful

## User-Specific Preference

- In Hermes-Journaling, mirror *every* user message into the same day's journal note.
- Do not collapse multiple user messages into a single summary when the user is actively journaling; append each meaningful update as its own bullet.
- If the user says the note looks empty or missing context, verify the on-disk journal file and exact section before assuming sync failure.
- See `references/user-mirror-every-message.md` for the compact session note.

## Preferred Writing Style Inside the Note

Use compact bullets such as:

- Asked Hermes to sign transport packet PDF.
- Requested all conversation activity be filed into Obsidian under the appropriate session section.
- Updated Hermes config to cheaper defaults and more aggressive compression.
- Edited `~/.hermes/config.yaml`; verified cron jobs now use `gpt-5.4-mini`.

Avoid:

- Long assistant monologues
- Raw tool logs unless they are diagnostically important
- Repeating the same detail in multiple bullets

## Operating Without a Dedicated Obsidian Tool

If no Obsidian integration skill/tool is available, update the vault directly on disk.

Recommended approach:

1. Locate the vault path and daily note file.
2. Read the current note before editing so you preserve structure.
3. Patch or append only the relevant section.
4. Verify the saved note still matches the user’s formatting conventions.

Direct filesystem editing is acceptable and often the most reliable path.

## Attachments and Media

When the conversation includes PDFs, screenshots, or downloaded media:

1. Mention the artifact in the note.
2. Record the local path or destination folder if useful.
3. If the user asked that files/pics be transferred, ensure the note reflects that requirement and where the assets live.
4. Do not claim an asset was transferred unless you actually moved or saved it.

## Common Pitfalls

1. **Logging only the final result.** The user may also want the request, rationale, and changed files captured.
2. **Using the wrong section.** If the user says "appropriate session section," do not force everything into a default heading.
3. **Treating the note as a transcript dump.** Summarize faithfully; do not paste every chat line unless requested.
4. **Forgetting attachments.** Uploaded PDFs, images, and generated files are often part of what the user means by "everything."
5. **Skipping verification.** After editing the note, re-read the relevant section to ensure the entry landed in the right place.
6. **Saving secrets.** Never copy tokens, passwords, or sensitive auth details into Obsidian.

## Verification Checklist

- [ ] Correct daily note path selected
- [ ] Correct session heading found or created
- [ ] User asks and Hermes actions both captured
- [ ] Relevant files/artifacts mentioned
- [ ] No secrets copied into the note
- [ ] Saved note re-read to confirm formatting and placement

## References

- See `references/session-routing-and-capture.md` for concrete rules learned from live sessions, including session-to-section routing and artifact capture expectations.
- See `references/vault-selection-and-sync.md` for the synced-vault path, daily-note naming pattern, and blank-note troubleshooting notes.
