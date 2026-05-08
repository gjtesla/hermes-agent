---
name: mac-remote-login-ssh
description: Enable and verify SSH/Remote Login on macOS, including the Full Disk Access workaround when systemsetup is blocked.
platforms: [macos]
---

# macOS Remote Login / SSH setup

Use this when the user wants Hermes to enable SSH access on a Mac (for example a Mac mini) so the machine can be controlled remotely.

## When to use

- The user says things like:
  - "set up SSH on my Mac"
  - "can you enable remote login"
  - "can you control my Mac mini"
- You need to discover the machine's reachable hostname/IPs and verify SSH service state.

## Key finding

On recent macOS setups, this command may fail even with sudo:

```bash
sudo /usr/sbin/systemsetup -setremotelogin on
```

with:

```text
Turning Remote Login on or off requires Full Disk Access privileges.
```

When that happens, you can still enable the SSH daemon directly with `launchctl`.

## Workflow

### 1) Discover current identity and candidate addresses

```bash
whoami && scutil --get LocalHostName && hostname
ifconfig | awk '/inet / && $2 != "127.0.0.1" {print $2}'
```

Useful outputs:
- username
- Bonjour hostname like `My-Mac-mini.local`
- LAN IPs
- possible Tailscale IPs (often `100.x.y.z`)

### 2) Check normal Remote Login status first

```bash
systemsetup -getremotelogin
```

If it says admin access is required, retry with sudo if credentials are available:

```bash
sudo /usr/sbin/systemsetup -getremotelogin
```

### 3) Try the standard enable path

```bash
sudo /usr/sbin/systemsetup -setremotelogin on
```

If it succeeds, continue to verification.

### 4) Full Disk Access workaround: enable OpenSSH directly

If `systemsetup` fails with the Full Disk Access error, use these commands:

```bash
sudo launchctl enable system/com.openssh.sshd
sudo launchctl bootstrap system /System/Library/LaunchDaemons/ssh.plist
sudo launchctl kickstart -k system/com.openssh.sshd
```

These may print little or no output; that is okay.

### 5) Verify service registration/state

```bash
sudo launchctl print system/com.openssh.sshd | sed -n '1,80p'
```

Good signs:
- `path = /System/Library/LaunchDaemons/ssh.plist`
- `service name = ssh`
- socket listeners are present

Important nuance:
- `lsof -iTCP:22` may still show nothing because `sshd` can be socket-activated / on-demand.
- `state = not running` in `launchctl print` does not necessarily mean SSH is disabled; it may just not have an active session yet.

### 6) Verify network reachability and give the user the likely login commands

Check whether SSH is actually listening on the network stack:

```bash
netstat -an | grep '\.22 ' || true
```

Good sign:
- `tcp4  *.22  LISTEN`
- `tcp6  *.22  LISTEN`

Then prefer all likely reachable addresses:

```bash
ssh <user>@<LocalHostName>.local
ssh <user>@<lan-ip>
ssh <user>@<tailscale-ip>
```

Examples:

```bash
ssh gil@Gilberts-Mac-mini.local
ssh gil@192.168.4.106
ssh gil@100.90.20.30
```

Important practical finding for phone clients:
- `.local` hostname resolution can be flaky from mobile SSH apps even when SSH itself is working.
- When helping a user connect from a phone, prefer the active LAN IP first, then Tailscale if available.
- Remind them the phone must be on the same Wi‑Fi/LAN unless they are using Tailscale or another remote network path.

## Troubleshooting

### `systemsetup` says Full Disk Access is required

Use the `launchctl` workaround above.

### `lsof -iTCP:22` shows nothing

Do not assume failure. Check `launchctl print system/com.openssh.sshd` for registered ssh sockets. macOS may start `sshd` only when a connection arrives.

### Local test with `ssh user@127.0.0.1` fails

That may simply mean auth is not set up for non-interactive login from the current session. It does not prove the daemon is disabled.

### Multiple IPs appear

Report the hostname plus all plausible LAN/Tailscale addresses and tell the user to try them in order.

For mobile clients, recommend this order:
1. active LAN IP from the primary interface (often `en0`)
2. second LAN IP if present
3. `.local` hostname
4. Tailscale IP (`100.x.y.z`) if both devices use Tailscale

### Need passwordless SSH for Hermes or local automation

If the user wants Hermes itself to control the Mac over SSH, create a dedicated keypair and append the public key to `~/.ssh/authorized_keys`:

```bash
mkdir -p ~/.ssh/agent && chmod 700 ~/.ssh ~/.ssh/agent
ssh-keygen -t ed25519 -N '' -f ~/.ssh/agent/id_ed25519_macmini_hermes -C 'hermes-macmini'
cat ~/.ssh/agent/id_ed25519_macmini_hermes.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

Then verify with an explicit identity file:

```bash
ssh -i ~/.ssh/agent/id_ed25519_macmini_hermes -o IdentitiesOnly=yes <user>@127.0.0.1 'echo SSH_OK && whoami && hostname'
```

This is a good fallback when editing `~/.ssh/config` is undesirable or blocked.

### Observed working Hermes setup on the user's Mac mini

Confirmed working on this machine with:

```bash
mkdir -p ~/.ssh/agent && chmod 700 ~/.ssh ~/.ssh/agent
ssh-keygen -t ed25519 -N '' -f ~/.ssh/agent/id_ed25519_macmini_hermes -C 'hermes-macmini'
cat ~/.ssh/agent/id_ed25519_macmini_hermes.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
ssh -i ~/.ssh/agent/id_ed25519_macmini_hermes -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new gil@127.0.0.1 'echo SSH_OK && whoami && hostname'
ssh -i ~/.ssh/agent/id_ed25519_macmini_hermes -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new gil@Gilberts-Mac-mini.local 'echo SSH_OK && whoami && hostname && uname -m'
```

Observed successful outputs:
- `SSH_OK`
- `gil`
- `Gilberts-Mac-mini.local`
- architecture `arm64`

Practical note:
- A plain `ssh gil@Gilberts-Mac-mini.local` may still fail from Hermes before the identity is specified, because the default SSH identities may not include the Hermes key.
- Use `-i ~/.ssh/agent/id_ed25519_macmini_hermes -o IdentitiesOnly=yes` unless an SSH config entry is added.

## Safety / user guidance

- If the user sends an admin password in chat, recommend changing it afterward.
- If the machine is on an untrusted network, recommend SSH keys instead of password login.
- After SSH is working, suggest setting up key-based auth for convenience and security.
