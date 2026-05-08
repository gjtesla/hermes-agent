---
name: remote-repo-sync-via-format-patch
description: Move committed changes from a remote machine to GitHub when the remote repo has broken GitHub auth but the current environment is authenticated.
---

# When to use
Use this when:
- a repo lives on a remote machine accessed over SSH
- the remote machine can edit and commit locally
- `git push` or `git fetch` fails on the remote because GitHub auth/token is broken
- the current Hermes environment has working GitHub auth and can push instead

Typical symptom on the remote machine:

```text
fatal: could not read Username for 'https://github.com': Device not configured
```

or `gh auth status` reports an invalid token.

# Core idea
Do the work and local commit on the remote machine, export the commit as an email patch with `git format-patch`, then apply and push that patch from the authenticated local environment.

This avoids redoing the work manually and does not require fixing remote auth before saving progress.

# Workflow

## 1) Inspect the remote repo first
Over SSH, confirm the repo state:

```bash
cd /path/to/repo
git status --short
git remote -v
git branch --show-current
git log -1 --oneline
```

Also check GitHub CLI auth if relevant:

```bash
gh auth status
```

If the remote token is invalid, continue with the patch-transfer workflow.

## 2) Commit changes on the remote machine
Still on the remote machine:

```bash
git add <files>
git commit -m "Your commit message"
```

Important:
- commit locally on the remote first so the change set is frozen
- if `git push` fails, keep the local commit hash
- if you did the editing in the current Hermes environment instead of directly on the remote, copy the changed files back to the remote repo first (for example with `scp` over the same SSH identity you use for `ssh`), then run the remote tests/checks there before committing. That keeps the authoritative local commit in the remote working repo, which is what you will export with `git format-patch`.
- When copying edited files back to the remote with `scp`, target the exact repo-relative destination path for each file. Do **not** pass multiple source files to `scp` with only the repo root as the destination directory unless you intentionally want them all flattened into the top level. In practice, that mistake creates stray untracked files like `Button3.OnSelect.powerfx` or `power-apps.md` at the repo root instead of updating `powerapps/formulas/...` or `docs/...`.
- After any `scp` copy-back, immediately run `git status --short` on the remote before testing/committing. If you see unexpected `??` files at the repo root, remove them first and re-copy to the exact intended paths.

## 3) Export the remote commit as a patch
From the authenticated local environment, pull the patch over SSH:

```bash
ssh -i ~/.ssh/agent/id_ed25519_macmini_hermes -o IdentitiesOnly=yes user@remote-host \
  'cd /path/to/repo && git format-patch -1 --stdout <remote_commit_sha>' > latest.patch
```

Notes:
- use the exact remote commit SHA you just created
- `git format-patch -1 --stdout` preserves author, message, and diff cleanly
- if you do not need to keep a patch file, you can stream the patch straight into `git am` in the authenticated relay clone:

```bash
ssh -i ~/.ssh/agent/id_ed25519_macmini_hermes -o IdentitiesOnly=yes user@remote-host \
  'cd /path/to/repo && git format-patch -1 --stdout <remote_commit_sha>' | \
  git -C "$workdir/repo" am
```

This direct pipe is fast and worked cleanly in practice for one-commit relay pushes.

## 4) Clone the GitHub repo locally with working auth
Use a clean temp directory locally:

```bash
workdir=$(mktemp -d)
git clone https://github.com/OWNER/REPO.git "$workdir/repo"
```

Avoid destructive `rm -rf` when possible; `mktemp -d` is cleaner and less likely to trigger approval friction.

## 5) Apply the patch locally and push

```bash
cd "$workdir/repo"
git am ../latest.patch
git push origin main
```

Adjust the branch if not `main`.

Expected outcome:
- remote commit is recreated locally as a new commit SHA
- GitHub receives the change even though the remote could not push directly

## 6) Verify success
Locally:

```bash
git log -1 --oneline
gh repo view OWNER/REPO --json defaultBranchRef
```

On the remote machine, you can still inspect the local repo:

```bash
cd /path/to/repo
git status --short
git log -1 --oneline
```

If remote auth is still broken, `git fetch` / `git push` may still fail there. That is expected.

# Important findings
- The remote and GitHub commit SHAs will differ after `git am`; that is normal.
- This workflow is best for committed changes. If the remote has uncommitted work, commit it first.
- The remote repo will remain unable to sync normally until GitHub auth is repaired.
- `gh auth status` is a fast way to confirm whether the remote problem is invalid auth versus a repo/config issue.
- On a remote Mac, `git push` over HTTPS may fail with `fatal: could not read Username for 'https://github.com': Device not configured` because the saved `gh` token is invalid.
- On a remote Mac, `git push` over SSH may instead fail with `git@github.com: Permission denied (publickey).` That means the remote URL is already SSH-based but the machine's SSH key is not authorized in GitHub yet.
- Switching the remote to SSH can be worth doing for long-term recovery, but verify both steps separately:
  1. trust GitHub's host key, e.g. `ssh-keyscan github.com >> ~/.ssh/known_hosts`
  2. test auth with `ssh -T git@github.com`
- If SSH then fails with `Permission denied (publickey)`, the machine's SSH key is not authorized in GitHub yet. In that case, document the public key and exact recovery commands for the user, then keep using the patch-transfer workflow until the key is added.
- A very practical nuance: the remote repo's local `main` can diverge from GitHub `main` after earlier patch relays, because each `git am` on the authenticated machine creates a fresh commit SHA. Do not assume matching SHAs/history between remote and GitHub before exporting the next patch.
- Because of that divergence, remote-only counters like `git rev-list --left-right --count origin/main...HEAD` can look surprising or stale if the remote machine cannot fetch successfully. Treat them as local hints only, not proof of GitHub state.
- Even when histories have diverged this way, exporting just the newest remote commit with `git format-patch -1 --stdout <sha>` and applying it on top of a fresh clone of GitHub `main` usually works fine, as long as the diff still applies cleanly.
- After pushing, verify with `git ls-remote origin refs/heads/<branch>` in the authenticated clone; this gives an exact remote branch SHA without relying on web UI or local assumptions.
- If you are doing multiple relay passes in one session, you do not need to reclone GitHub every time. You can keep one clean authenticated relay clone, apply each new remote single-commit patch with `git am` in sequence, and push after each one. This worked cleanly across back-to-back patch relays as long as each patch was exported from a committed remote change and applied onto an up-to-date relay clone.
- It is useful to set `git config user.name` and `git config user.email` on the remote repo after the first local commit if Git warns about guessed identity; this makes subsequent remote commits cleaner.

## Optional remote-auth repair note
If the remote needs future self-service syncing, leave a short repo note such as `docs/<machine>-github-auth.md` with:
- the remote machine public key (`~/.ssh/id_ed25519.pub` or the actual key in use)
- the current remote URL
- test commands: `ssh -T git@github.com`, `git fetch origin`, `git push origin <branch>`
- fallback command to switch back to HTTPS if needed

# Good reporting pattern
Tell the user explicitly:
- remote local commit SHA
- pushed GitHub commit SHA
- whether remote auth is still broken
- whether the repo contents made it safely to GitHub despite the auth failure
- whether the remote working tree is clean after the local commit (for example `git status --short` is empty)

A very practical verification sequence after a relay push is:

```bash
# on the remote repo
git rev-parse HEAD
git status --short

# in the authenticated relay clone
git rev-parse HEAD
git log -1 --oneline
```

This gives you the exact remote-local SHA, the exact GitHub-pushed SHA, and confirmation that the authoritative remote repo is not still carrying uncommitted changes.

# Pitfalls
- Do not assume `git push` failed because the repo is wrong; check `gh auth status` on the remote.
- Do not lose the remote commit hash before exporting the patch.
- If the local clone already has conflicting work, use a fresh temp clone.
- If the repo branch is not `main`, push to the correct branch.
