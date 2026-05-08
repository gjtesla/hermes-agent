# Vault Selection and Sync Notes

## Live finding

The active synced Obsidian vault in this environment is:

- `/Users/gil/Library/CloudStorage/OneDrive-Personal/Knowledge`

Obsidian's vault registry currently marks this vault open. The older local vault at `/Users/gil/Documents/Obsidian Vault` still exists and has stale journal files, but it is not the authoritative synced journal vault unless the registry changes.

## Daily note path observed in the synced vault

- `Journal/YYYY/YYYY-MM/YYYY-MM-DD Weekday.md`
- Example: `Journal/2026/2026-05/2026-05-07 Thursday.md`

## Template note observed

The synced vault also contains a system template at:

- `System/Templates/Daily Note Template.md`

The template shell may appear blank in Obsidian when a client is showing the template/system note instead of the populated daily note. If a user says the note looks empty or the wrong content is showing, verify the exact on-disk file in the synced vault before assuming sync failure.
