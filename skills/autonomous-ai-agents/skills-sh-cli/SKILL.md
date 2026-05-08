---
name: skills-sh-cli
description: Use the `npx skills` CLI to search, install, and inspect third-party agent skills from skills.sh. Use when a user asks to find/install external skills packages or when `npx skills add` becomes interactive and needs non-interactive flags.
---

# skills.sh CLI

Use this skill when working with the external `skills` npm package / skills.sh ecosystem.

## What it does
- Search published skills
- Install a specific skill from `owner/repo@skill`
- Avoid interactive prompts during install
- Inspect the installed skill files locally

## Core commands

### Search
```bash
npx skills find "<query>"
```

Examples:
```bash
npx skills find "paper writing"
npx skills find "academic writing"
```

### Install a specific skill
Interactive form:
```bash
npx skills add owner/repo@skill
```

Non-interactive form (preferred for automation/agents):
```bash
npx skills add owner/repo@skill --yes --global
```

## Important experiential finding
`npx skills add owner/repo@skill` can stop in an interactive agent-selection menu even after the skill is resolved.

When that happens, rerun with:
```bash
--yes --global
```

This bypasses prompts and installs to the universal skills location automatically.

## Expected install result
Installed skills typically land under:
```bash
~/.agents/skills/<skill-name>
```

After install, inspect contents with file tools or equivalent. Common files include:
- `SKILL.md`
- `references/`
- `assets/`
- `scripts/`

## Recommended workflow
1. Search:
   ```bash
   npx skills find "<query>"
   ```
2. Pick a specific package identifier:
   ```text
   owner/repo@skill
   ```
3. Install non-interactively:
   ```bash
   npx skills add owner/repo@skill --yes --global
   ```
4. Inspect installed files under `~/.agents/skills/<skill-name>`.
5. Summarize what the skill can do before using it.

## Safety / trust note
The installer warns that skills run with full agent permissions. Mention this to the user when relevant and encourage reviewing the installed files before use.

## Example
Install paper-writing:
```bash
npx skills add vishalsachdev/claude-code-skills@paper-writing --yes --global
```

Then inspect:
- `~/.agents/skills/paper-writing/SKILL.md`
- templates/assets
- helper scripts
