---
name: mac-performance-diagnosis-over-ssh
description: Diagnose a slow macOS machine remotely over SSH, identify the biggest CPU/memory offenders, and separate real bottlenecks from stale background-account artifacts.
platforms: [macos]
---

# Diagnose slow Mac over SSH

Use this when a user says a Mac or Mac mini feels slow and you have SSH access. This workflow is for quick triage first, then focused follow-up on the biggest offenders.

## When to use

- "Can you speed up my Mac mini?"
- "Remote diagnose my Mac over SSH"
- "What is using all my CPU / memory?"
- "Why is OneDrive / OrbStack / Chrome making my Mac slow?"

## Goals

1. Verify SSH access works.
2. Collect a fast health snapshot: hardware, uptime, storage, CPU, memory, thermal status.
3. Identify the top offenders for CPU and memory.
4. Re-sample over time to catch transient peaks.
5. Validate whether a suspected app is doing real work or just has stale account/config artifacts.

## Step 1: verify SSH access

Prefer any known dedicated identity file. Example:

```bash
ssh -i ~/.ssh/agent/id_ed25519_macmini_hermes -o IdentitiesOnly=yes -o ConnectTimeout=5 gil@192.168.4.106 'echo SSH_OK && whoami && hostname'
```

Notes:
- `.local` hostnames may resolve, but direct LAN IP is often more reliable.
- `BatchMode=yes` may fail even when SSH is healthy if passwordless auth is not configured for the default key.
- If a dedicated key exists, explicitly pass `-i` and `-o IdentitiesOnly=yes`.

## Step 2: collect a baseline health snapshot

Run a compact but broad snapshot first:

```bash
hostname
sw_vers
uptime
df -h /
vm_stat | head -n 20
ps -Ao pid,ppid,%cpu,%mem,rss,etime,comm | sort -k3 -nr | head -n 15
ps -Ao pid,ppid,%cpu,%mem,rss,etime,comm | sort -k4 -nr | head -n 15
launchctl list | head -n 30
pmset -g therm 2>/dev/null || true
pmset -g batt 2>/dev/null || true
mdutil -sa 2>/dev/null || true
sysctl -n machdep.cpu.brand_string 2>/dev/null || true
sysctl -n hw.memsize 2>/dev/null || true
memory_pressure | sed -n '1,120p'
```

What to look for:
- Storage nearly full? If not, deprioritize disk.
- Thermal warnings? If none, deprioritize heat/throttling.
- `memory_pressure` and compressor/swap stats: useful for long-running memory strain.
- Very large `%CPU` or `%MEM` offenders in `ps` output.

## Step 3: common high-impact offenders

In real-world Mac triage, these are often major contributors:
- OrbStack Helper / VM manager (`OrbStack Helper vmgr`)
- OneDrive
- Google Chrome renderers / many Chrome processes
- `WindowServer`
- `fileproviderd`
- `mdworker_shared`
- Finder (when indexing / file-provider activity is busy)

Interpretation tips:
- On macOS, a process can exceed 100% CPU because it can use more than one core.
- A machine can feel slow even when total CPU is not near 100%, if one or two apps are continuously busy and memory is compressed/swapping.

## Step 4: monitor over time to catch peaks

A single snapshot can miss the real culprit. Re-sample several times over 1–3 minutes.

Preferred remote pattern:

```bash
for i in {1..6}; do
  echo "CPU_LINE_START"
  top -l 1 | grep 'CPU usage'
  echo "PS_START"
  ps -Ao pid,%cpu,%mem,comm | sort -k2 -nr | head -n 8
  sleep 10
done
```

Then summarize:
- worst total CPU moment
- top 3–5 processes during that moment
- whether the same offender appears repeatedly

Important pitfall:
- Avoid parsing the first post-header line from `top -l 1 -n 8 | head -n 20` if you pipe through `head`; the top visible process can end up being your own helper command (`head`, `sed`, etc.), which is misleading.
- For offender ranking, prefer `ps -Ao pid,%cpu,%mem,comm | sort -k2 -nr | head`.
- Use `top` mainly for the overall CPU line and memory summary.

## Step 5: app-specific follow-up

### OrbStack

Check OrbStack-specific processes:

```bash
ps -ax -o pid,ppid,%cpu,%mem,etime,command | grep -i OrbStack | grep -v grep | sort -k3 -nr
```

If `OrbStack Helper vmgr` is hot, explain:
- It is OrbStack’s backend VM manager.
- It handles the Linux VM/container engine, shared filesystem, and networking.
- High CPU usually means active VM/container work, file-sharing churn, or OrbStack background misbehavior.

Check whether Docker/OrbStack is actively serving workloads before suggesting shutdown:

```bash
if [ -S ~/.orbstack/run/docker.sock ] || command -v docker >/dev/null 2>&1; then
  DOCKER_HOST=unix://${HOME}/.orbstack/run/docker.sock docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}' 2>/dev/null || echo docker-unavailable
else
  echo no-docker-cli-or-socket
fi
```

### OneDrive

Check process, logs, and account state:

```bash
ps -Ao pid,%cpu,%mem,comm | grep OneDrive
lsof -p <pid> | head -n 40
find ~/Library/Logs -iname '*OneDrive*' -type f | head -n 20
find ~/Library/Application\ Support/OneDrive/settings -maxdepth 1 -type d -not -path '*/settings' -exec basename {} \;
for f in \
  ~/Library/Application\ Support/OneDrive/settings/Personal/uploads.txt \
  ~/Library/Application\ Support/OneDrive/settings/Personal/downloads3.txt \
  ~/Library/Application\ Support/OneDrive/settings/Business1/uploads.txt \
  ~/Library/Application\ Support/OneDrive/settings/Business1/downloads3.txt \
  ~/Library/Application\ Support/OneDrive/settings/Business2/uploads.txt \
  ~/Library/Application\ Support/OneDrive/settings/Business2/downloads3.txt; do
  echo "--- $f"
  [ -f "$f" ] && { wc -l "$f"; tail -n 10 "$f"; } || echo missing
done
```

Interpretation tips:
- Multiple OneDrive settings folders do NOT guarantee the same number of active accounts.
- A leftover `Business2` folder can be stale if it has little state, blank IDs, or missing queue files.
- Empty `uploads.txt` / `downloads3.txt` means CPU may be from scanning/reindexing, app updating/restarting, File Provider / placeholder reconciliation, or a stuck account state — not necessarily active transfers.
- Recent restart/update log entries can explain temporary CPU spikes.

Useful config check:

```bash
sed -n '1,120p' ~/Library/Application\ Support/OneDrive/settings/Business1/global.ini 2>/dev/null || true
sed -n '1,120p' ~/Library/Application\ Support/OneDrive/settings/Business2/global.ini 2>/dev/null || true
sed -n '1,120p' ~/Library/Application\ Support/OneDrive/settings/Personal/global.ini 2>/dev/null || true
```

A blank or skeletal profile may be a ghost config rather than a real third account.

## Step 6: explain findings in plain English

Keep it practical:
- Say what is NOT the problem (for example storage or thermal throttling) so the user can stop worrying about those.
- Name the top 1–2 offenders clearly.
- Distinguish between:
  - system-wide CPU usage
  - per-process CPU usage
  - memory pressure / compressor / swap history

Example framing:
- "Your Mac isn’t maxed out overall right this second, but OneDrive and OrbStack are the hottest recurring offenders."
- "Storage is fine; the slowdown is more likely from background sync/VM activity than disk capacity."

## Step 7: recommend the fastest wins first

Typical safe recommendations:
1. Quit or pause the top offender if the user is not actively using it.
   - Pause OneDrive sync.
   - Quit OrbStack if containers/VMs are not needed right now.
2. Restart the Mac after quitting the heavy background apps.
3. Reduce Chrome tabs / renderer load.
4. Re-check CPU after cleanup.

## Pitfalls

- Do not assume multiple OneDrive settings directories mean multiple active accounts.
- Do not overstate total CPU usage from one hot process; report both total CPU and per-process peaks.
- Do not rely on `top` process rows if your pipeline includes `head`/`sed`; you can accidentally report your own helper command as the top process.
- High historical swap/compression does not prove the Mac is currently out of memory; use it as evidence of recurring pressure, not as a standalone conclusion.

## Deliverable template

Report back with:
- machine model / RAM
- uptime
- free storage
- current overall CPU usage
- worst CPU spike observed during monitoring
- top offenders with names + approximate %CPU
- likely root cause in plain English
- 1–3 safest next actions
