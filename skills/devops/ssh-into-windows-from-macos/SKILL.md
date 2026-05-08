---
name: ssh-into-windows-from-macos
description: Connect from a Mac to a Windows PC over OpenSSH, verify both LAN and Tailscale paths, and debug authentication failures including missing local SSH keys.
triggers:
  - ssh from macOS into a Windows machine
  - Windows OpenSSH reachable but login fails
  - user mentions Tailscale, LAN IP, or password vs key auth
---

# SSH into Windows from macOS

Use this when a user wants to connect from a Mac to a Windows PC using SSH.

## Steps

1. Identify candidate Windows IPs.
   - Prefer the Windows Wi-Fi/Ethernet IPv4 if provided.
   - If Tailscale is installed, also note the Windows Tailscale IP.
   - Example PowerShell output to look for:
     - `Wi-Fi  192.168.x.x`
     - `Tailscale  100.x.x.x`

2. Test plain SSH reachability from the Mac.
   - LAN:
     - `ssh -o StrictHostKeyChecking=accept-new -o ConnectTimeout=10 USER@LAN_IP`
   - Tailscale:
     - `ssh -o StrictHostKeyChecking=accept-new -o ConnectTimeout=10 USER@TAILSCALE_IP`
   - If prompted, this confirms the Windows SSH server is reachable.

3. If auth fails, inspect with verbose SSH.
   - Run:
     - `ssh -v -o PreferredAuthentications=publickey,password,keyboard-interactive -o StrictHostKeyChecking=accept-new -o ConnectTimeout=10 USER@IP exit`
   - Check for:
     - remote software like `OpenSSH_for_Windows_*`
     - allowed methods such as `publickey,password,keyboard-interactive`
     - whether the Mac has any usable keys loaded or present in `~/.ssh/`

4. Interpret the result correctly.
   - If SSH connects and reaches a password prompt, routing is fine.
   - If `ssh-agent` has no identities and default keys like `~/.ssh/id_ed25519` are missing, key auth is not actually available from the Mac yet even if the server allows it.
   - Do not stop at the default key paths: inspect `~/.ssh/` for non-default keys and check `~/.ssh/config` for `IdentityFile` entries. A usable key may exist under a custom path such as `~/.ssh/agent/...` even when the default filenames are absent.
   - If both LAN and Tailscale paths reach the prompt, the blocker is credentials, not networking.

5. Try both network paths when relevant.
   - LAN may work on the same subnet.
   - Tailscale may bypass LAN/firewall weirdness and still reach the same Windows OpenSSH server.
   - Important finding: Tailscale can improve the route, but it does not fix bad credentials. Authentication behavior may still be identical.

6. If passwords fail repeatedly, pivot instead of retrying blindly.
   - Ask for the exact Windows account password.
   - Or set up SSH keys from the Mac to Windows.
   - If no suitable default key exists, generate one explicitly:
     - `ssh-keygen -t ed25519 -C "macmini-to-windows" -f ~/.ssh/id_ed25519 -N ""`
   - Show the public key with:
     - `cat ~/.ssh/id_ed25519.pub`
   - Test it explicitly so SSH does not ignore it:
     - `ssh -i ~/.ssh/id_ed25519 -o IdentitiesOnly=yes USER@IP`
   - Remember: generating the key on the Mac is not enough. The public key must be installed on Windows, typically in `C:\Users\USER\.ssh\authorized_keys`, before public-key login will work.
   - Or test alternate Windows username forms:
     - `USER`
     - `.\\USER`
     - `COMPUTERNAME\\USER`
     - sometimes hostname-qualified formats if the box is domain-joined

## Useful commands

Get the Mac IP/interface context:

```bash
hostname
whoami
ifconfig
```

Interactive password test from the Mac:

```bash
ssh -o StrictHostKeyChecking=accept-new USER@IP
```

Verbose auth debug:

```bash
ssh -v -o PreferredAuthentications=publickey,password,keyboard-interactive -o StrictHostKeyChecking=accept-new -o ConnectTimeout=10 USER@IP exit
```

## Pitfalls

- Do not assume “it will try SSH key” means the Mac actually has a key to offer.
- A reachable Windows SSH prompt does not mean the password is correct.
- Tailscale matters for connectivity/path selection, but not for correcting invalid credentials.
- In non-interactive runs, SSH may print `read_passphrase: can't open /dev/tty`; use a PTY/background process if you must feed a password interactively.

## Verification

Successful connection indicators:
- host key added or recognized
- password prompt appears or public key accepted
- remote command returns output like `hostname`

Failure interpretation:
- `Permission denied (publickey,password,keyboard-interactive)` after prompt = wrong credentials or wrong username format
- password prompt reached on both LAN and Tailscale = network path is good; auth remains the issue
