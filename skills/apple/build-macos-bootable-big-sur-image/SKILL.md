---
name: build-macos-bootable-big-sur-image
description: Build a bootable macOS Big Sur image on macOS using a local shell script, with fixes for stale image files, sparseimage creation, robust detach behavior, and final CDR output.
triggers:
  - Need to create a bootable Big Sur installer image (.cdr/.dmg) from an Install macOS Big Sur app on macOS.
  - Existing shell script fails with hdiutil create/detach errors.
---

# Build bootable macOS Big Sur image

Use this when a local script is building a bootable Big Sur installer image and hits common `hdiutil` / `createinstallmedia` issues.

## Common failure modes fixed by this workflow

1. `hdiutil: create failed - File exists`
   - Cause: leftover `BigSurInstaller.dmg` exists even though script only deletes `.sparseimage`.
2. Script mismatch between expected image type and actual output
   - Cause: script deletes/uses `.sparseimage` but `hdiutil create` creates a `.dmg`.
3. `hdiutil: detach failed - No such file or directory`
   - Cause: `createinstallmedia` renames the mounted volume (e.g. `Install macOS Big Sur`, `Install macOS Big Sur 1`, etc.), so detaching by mount path fails.
4. Detach by slice fails after repartition
   - Cause: detaching `/dev/diskXs1` can fail because repartitioning changes slices; must detach parent disk `/dev/diskX`.
5. `hdiutil: couldn't unmount "diskX" - Resource busy`
   - Cause: macOS still has the image busy immediately after `createinstallmedia`; use `sync` and fallback to force detach.

## Required fixes in the shell script

### 1) Remove stale image files before create
Delete both possible prior artifacts before creating the new image:

```bash
rm -f "$WORKDIR/BigSurInstaller.dmg" "$WORKDIR/BigSurInstaller.sparseimage"
```

### 2) Explicitly create a sparseimage
Use `-type SPARSE` so later script steps that reference `.sparseimage` match reality.

Example:

```bash
hdiutil create -o "$WORKDIR/BigSurInstaller.sparseimage" -size 14900m -volname BigSurInstaller -layout SPUD -fs HFS+J -type SPARSE
```

Notes:
- `14900m` worked for Big Sur 11.7.11 in this environment after `16000m` was adjusted.
- Keep output extension and `-type` aligned.

### 3) Attach and record the parent disk device
When attaching, capture the first disk device like `/dev/disk9`, not a filesystem slice like `/dev/disk9s1`.

Pattern:

```bash
DEVICE="$(hdiutil attach "$WORKDIR/BigSurInstaller.sparseimage" | awk '/^\/dev\/disk[0-9]+/ {print $1; exit}')"
```

If needed, normalize to the parent disk:

```bash
DEVICE="${DEVICE%s*}"
```

But prefer extracting the parent disk directly.

### 4) Do not detach by mount path after createinstallmedia
`createinstallmedia` may rename the volume to:
- `/Volumes/Install macOS Big Sur`
- `/Volumes/Install macOS Big Sur 1`
- `/Volumes/Install macOS Big Sur 2`

So this is fragile and should be avoided:

```bash
hdiutil detach /Volumes/BigSurInstaller
```

Instead detach by the captured disk device.

### 5) Robust detach sequence
Use:

```bash
sync
hdiutil detach "$DEVICE" || hdiutil detach "$DEVICE" -force
```

This handles transient `Resource busy` errors.

## End-to-end outline

1. Remove stale `.dmg` and `.sparseimage`.
2. Create sparseimage with `-type SPARSE`.
3. Attach it and capture parent `/dev/diskX`.
4. Run `createinstallmedia` against the mounted volume.
5. `sync` then detach the parent device, falling back to `-force`.
6. Convert final image to compressed DMG/CDR as needed.

## Verification

Successful run should end with output like:

```text
Making disk bootable...
Install media now available at "/Volumes/Install macOS Big Sur"
...
created: /path/to/BigSur-11.7.11-bootable.cdr
DONE: /path/to/BigSur-11.7.11-bootable.cdr
```

Verify expected artifacts exist, e.g.:

```bash
ls -lh "$WORKDIR"
```

Expected outputs may include:
- `BigSur-11.7.11-bootable.cdr`
- `BigSur-11.7.11-bootable.dmg`
- `BigSurInstaller.sparseimage`

## Writing the final CDR to USB

After the CDR is created:

```bash
diskutil list
diskutil unmountDisk /dev/diskX
sudo dd if=/path/to/BigSur-11.7.11-bootable.cdr of=/dev/rdiskX bs=1m status=progress
diskutil eject /dev/diskX
```

Be extremely careful to choose the correct removable disk.

## Pitfalls

- `sudo` commands require an interactive terminal/password.
- Retrying without deleting stale `BigSurInstaller.dmg` often reproduces the same failure.
- `createinstallmedia` often renames the mounted volume, so path-based detach is unreliable.
- Slice devices (`diskXs1`) are not stable enough for detach after repartitioning.
- A `Resource busy` detach error right after `createinstallmedia` is common and usually resolved by `sync` + force detach fallback.
