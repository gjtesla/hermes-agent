---
name: windows-computer-ssh
description: SSH from the user's Mac mini into the Windows computer as gtreb using key-based auth.
---

# Windows Computer SSH

Use this when the user wants access from the Mac mini to the Windows computer over SSH.

## Known hosts
- Mac mini local host: `Gilberts-Mac-mini.local`
- Windows username: `gtreb`
- Windows hostname seen over SSH: `DESKTOP-DO2PKL8`
- Windows LAN IP observed: `192.168.4.176`
- Windows Tailscale IP observed: `100.80.212.64`

## Auth setup
A dedicated key was created on the Mac mini:
- Private key: `/Users/gil/.ssh/id_ed25519`
- Public key: `/Users/gil/.ssh/id_ed25519.pub`
- Key comment: `macmini-to-windows`

This public key was added to the Windows user's authorized_keys, and key auth worked successfully.

## Primary command
Use LAN first:

```bash
ssh gtreb@192.168.4.176
```

If needed, explicitly force the key:

```bash
ssh -i /Users/gil/.ssh/id_ed25519 -o IdentitiesOnly=yes gtreb@192.168.4.176
```

## Tailscale fallback
If LAN routing is flaky but Tailscale is up on both machines, use:

```bash
ssh gtreb@100.80.212.64
```

or

```bash
ssh -i /Users/gil/.ssh/id_ed25519 -o IdentitiesOnly=yes gtreb@100.80.212.64
```

## Verification
A successful login shows a prompt like:

```text
gtreb@DESKTOP-DO2PKL8 C:\Users\gtreb>
```

## Notes
- The session does not stay open forever; it lasts until closed, disconnected, timed out, or the host sleeps/restarts.
- If auth suddenly fails, verify the public key is still present in `C:\Users\gtreb\.ssh\authorized_keys` on Windows.
- If the user wants a persistent reusable shell in Hermes, start SSH with a PTY/background process and manage it with the process tool.
