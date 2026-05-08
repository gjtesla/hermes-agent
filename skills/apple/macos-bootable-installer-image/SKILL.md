---
name: macos-bootable-installer-image
description: Build a bootable macOS installer image (.dmg/.cdr) from an Install macOS .app on macOS using hdiutil and createinstallmedia, with fixes for common attach/detach pitfalls.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [macos, installer, dmg, cdr, hdiutil, createinstallmedia, usb]
---

# macOS bootable installer image

## When to use

Use this when you need to turn an `Install macOS *.app` bundle into a bootable image (`.dmg` or `.cdr`) for writing to USB media.

## Working pattern

1. Define paths:
   - `WORKDIR`
   - `DMG_BASE="$WORKDIR/<name>"`
   - `SPARSEIMAGE="$DMG_BASE.sparseimage"`
   - output `.dmg` and `.cdr`

2. Clean up all possible leftovers before creating a new image:
   - remove the `.sparseimage`
   - also remove `$DMG_BASE.dmg`
   - remove any previous output `.dmg`, `.cdr`, and `.cdr.cdr`

3. Create the writable image as an actual sparseimage:

   ```zsh
   hdiutil create -o "$DMG_BASE" -type SPARSE -size 14900m -volname "$VOLUME_NAME" -layout SPUD -fs HFS+J
   ```

4. Attach it and capture the parent device from the first line of `hdiutil attach` output:

   ```zsh
   ATTACH_OUTPUT=$(hdiutil attach "$SPARSEIMAGE" -mountpoint "$MOUNT_POINT")
   DEVICE=$(printf '%s\n' "$ATTACH_OUTPUT" | awk 'NR==1 {print $1; exit}')
   ```

5. Verify `DEVICE` is non-empty, then set cleanup trap to detach by device, not by mount path:

   ```zsh
   cleanup() {
     hdiutil detach "$DEVICE" -force >/dev/null 2>&1 || true
   }
   trap cleanup EXIT
   ```

6. Run `createinstallmedia` against the mount point:

   ```zsh
   "$INSTALLER_APP/Contents/Resources/createinstallmedia" --volume "$MOUNT_POINT" --nointeraction
   ```

7. Detach by `DEVICE` after `createinstallmedia` finishes. On macOS this can briefly be busy right after the tool exits, so flush writes and fall back to forced detach:

   ```zsh
   sync
   hdiutil detach "$DEVICE" || hdiutil detach "$DEVICE" -force
   trap - EXIT
   ```

8. Convert the sparseimage to compressed read-only DMG, then optionally to UDTO/CDR:

   ```zsh
   hdiutil convert "$SPARSEIMAGE" -format UDZO -o "$OUT_DMG"
   hdiutil convert "$OUT_DMG" -format UDTO -o "$OUT_CDR"
   ```

## Why this works

`createinstallmedia` can erase, rename, and repartition the mounted target volume. That means:
- detaching by original mount path is unreliable
- detaching by the filesystem slice (for example `/dev/disk4s1`) is also unreliable
- detaching by the parent attached disk device (for example `/dev/disk4`) is robust

## Pitfalls

### 1. `hdiutil: create failed - File exists`
Cause: stale `$DMG_BASE.dmg` or `.sparseimage` left behind.

Fix: delete both before re-running.

### 2. Script expects `.sparseimage` but `hdiutil create` produced `.dmg`
Cause: omitted `-type SPARSE`.

Fix: explicitly pass `-type SPARSE`.

### 3. `Install media now available at "/Volumes/Install macOS ..."` then detach fails
Cause: `createinstallmedia` renamed the volume and/or changed partition layout.

Fix: detach by parent disk device captured at attach time.

### 4. Volume may become `Install macOS Big Sur 1`
Cause: macOS auto-renames when a same-named volume already exists.

Fix: do not rely on final volume name for detach logic.

### 5. `hdiutil: couldn't unmount "diskN" - Resource busy`
Cause: `createinstallmedia` just finished and macOS is still flushing or holding the attached image briefly.

Fix: run `sync` and retry detach with `-force` fallback:

```zsh
sync
hdiutil detach "$DEVICE" || hdiutil detach "$DEVICE" -force
```

## Minimal example snippet

```zsh
DMG_BASE="$WORKDIR/BigSurInstaller"
SPARSEIMAGE="$DMG_BASE.sparseimage"
MOUNT_POINT="/Volumes/BigSurInstaller"

rm -f "$SPARSEIMAGE" "$DMG_BASE.dmg" "$OUT_DMG" "$OUT_CDR" "$OUT_CDR.cdr"

hdiutil create -o "$DMG_BASE" -type SPARSE -size 14900m -volname "BigSurInstaller" -layout SPUD -fs HFS+J
ATTACH_OUTPUT=$(hdiutil attach "$SPARSEIMAGE" -mountpoint "$MOUNT_POINT")
DEVICE=$(printf '%s\n' "$ATTACH_OUTPUT" | awk 'NR==1 {print $1; exit}')

cleanup() {
  hdiutil detach "$DEVICE" -force >/dev/null 2>&1 || true
}
trap cleanup EXIT

"$INSTALLER_APP/Contents/Resources/createinstallmedia" --volume "$MOUNT_POINT" --nointeraction
hdiutil detach "$DEVICE"
trap - EXIT

hdiutil convert "$SPARSEIMAGE" -format UDZO -o "$OUT_DMG"
hdiutil convert "$OUT_DMG" -format UDTO -o "$OUT_CDR"
```

## Verification

- `hdiutil convert` completes successfully after `createinstallmedia`
- output DMG/CDR exists in the work directory
- no stale mounted installer volume remains in `/Volumes`
