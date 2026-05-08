---
name: powerapps-offline-photo-upload-mode
description: Add offline-safe photo uploads to a Power Apps canvas app using SaveData/LoadData, renamed local drafts, and a local-vs-online save mode toggle.
---

# When to use
Use this when a Power Apps canvas app needs to:
- capture photos on a phone with unreliable internet
- rename files before upload
- save drafts locally on the device when upload fails or when the user explicitly chooses local save
- support both "upload now" and "save locally, upload later" workflows

# Core findings
- In Power Apps Mobile, `SaveData` / `LoadData` can persist draft queue data on the device. This is the practical way to keep photos locally for later upload.
- Treat the locally saved item as an app-local draft, not a normal phone Photos-library file.
- `Upload Now` should still generate the final filename immediately, even if the file is only being saved locally first.
- Best UX: offer two modes:
  - `Online upload` = try the flow first, then fall back to a local draft on failure
  - `Local save` = skip network entirely, rename and save to the local draft queue
- `Add to Batch` should always save locally.
- Browser/editor preview is not a reliable validation environment for `SaveData`; real device testing should be done in Power Apps Mobile.

# Recommended collections and variables
Initialize on app start:
- `colPendingPhotos`
- `colSyncFailures`
- `colSyncedQueueIds`
- `colSyncedPhotos`
- `colPatients`
- `varSaveMode` defaulting to `"Online"` or `"Local"` depending on preference

Recommended `App.OnStart` pattern:
1. Clear working collections
2. `Set(varSaveMode, "Online")` or preferred default
3. `LoadData(colPendingPhotos, "PendingPhotos", true)` inside `IfError`
4. Load cached patient list with `LoadData(colPatients, "PatientsCache", true)`
5. If connected, refresh patients from SharePoint and save `PatientsCache`
6. If offline, continue using cached patients

# Draft record shape
Store drafts with fields like:
- `QueueId`
- `PatientTitle`
- `PatientFolderName`
- `UploadType`
- `VisitDate`
- `FileName`
- `PhotoBase64`
- `QueuedAt`
- `SavedOffline`
- `SourceAction`

# Filename convention
Generate the final filename before either upload or local save, for example:
- `Patient Name, Upload Type, yyyy-mm-dd, hhmmss.jpg`
- for multi-file browser uploads: `Patient Name, Upload Type, yyyy-mm-dd, hhmmss-token-##.ext`

The per-batch token matters in practice: docs and smoke tests can easily drift to an older `hhmmss-##.ext` expectation even when the formulas intentionally include a session token.

# Upload Now pattern
For the main upload button:
1. Validate patient, folder, upload type, visit date, and photo presence
2. Build `visitDateText`
3. Build `fileNameText`
4. Convert `UploadedImage1.Image` with `JSON(..., JSONFormat.IncludeBinaryData)` and strip the base64 payload
5. Build a `draftPhoto` object containing the final filename and base64 data
6. If `varSaveMode = "Local"`:
   - `Collect(colPendingPhotos, draftPhoto)`
   - `SaveData(colPendingPhotos, "PendingPhotos")`
   - notify success: saved locally on this phone
7. Else if offline:
   - save the same `draftPhoto` locally
   - notify that there was no internet and the draft was saved on the phone
8. Else try the flow call:
   - on success: notify uploaded successfully
   - on failure: save `draftPhoto` locally and notify user to upload later

Important: this means `Upload Now` is still safe even with bad signal.

# Add to Batch pattern
For the batch button:
- validate required selections and photo presence
- build the final filename immediately
- save the base64 image into `colPendingPhotos`
- call `SaveData(colPendingPhotos, "PendingPhotos")`
- reset the image picker
- notify: saved on this phone and added to batch

# Upload Batch pattern
For the sync button:
1. Loop through `colPendingPhotos`
2. Call the upload flow for each draft using the stored final filename and `PhotoBase64`
3. Collect successful uploads into `colSyncedPhotos`
4. Collect failures into `colSyncFailures`
5. Remove successful drafts from `colPendingPhotos`
6. Save the updated queue with `SaveData`
7. Show success/warning notification with counts

# Save mode toggle
Recommended toggle formulas:
- `Default`: `varSaveMode = "Local"` when the user prefers saving safely on-device first; otherwise `"Online"`
- `OnCheck`: `Set(varSaveMode, "Local")`
- `OnUncheck`: `Set(varSaveMode, "Online")`
- `TrueText`: `"Local save"`
- `FalseText`: `"Online upload"`

Recommended status label logic:
- local mode: explain that photos are renamed and kept on the phone until later upload
- online mode with connection: explain it will upload now with local fallback on failure
- online mode without connection: explain it will be renamed and saved locally as a draft

Useful explicit status-label copy:
- local: `Save mode: Local only — rename and keep on this phone until you upload later.`
- online + connected: `Save mode: Online — upload now, with automatic phone draft fallback if the signal dies.`
- online + disconnected: `Save mode: Online but currently offline — photo will be renamed and saved on this phone as a draft.`

# Practical UX hardening learned in use
- Validate all required metadata before either local save or upload: patient, patient folder, upload type, visit date, and photo.
- Build per-field validation text (`missingFieldsText`) so the user sees exactly what is missing instead of a generic warning.
- Keep `Add to Batch` as an explicit local-save path even when `Upload Now` also has fallback behavior.
- A queue cap of about 10 photos is a practical guardrail for phone workflows.
- Before saving a fallback/local draft, dedupe against existing queued drafts using patient + patient folder + upload type + visit date + photo bytes. This prevents repeat taps from creating silent duplicates.
- Also check that same duplicate set before the live `Upload Now` flow call. Otherwise a photo that is already queued locally can still be uploaded immediately, then uploaded a second time later by `Upload Batch`.
- In the live-upload branch, safest behavior is to warn the user to upload or remove the queued draft first rather than auto-deleting or auto-merging drafts.
- Check for the duplicate before showing the queue-full warning, otherwise a harmless re-tap on a full queue looks like a new failed save.
- Add in-progress guards such as `varUploadInProgress`, `varBatchAddInProgress`, `varDesktopUploadInProgress`, and `varSyncInProgress` so repeated taps do not start duplicate saves/uploads.
- Track whether `SaveData` actually persisted by storing something like `PersistedToDevice` on each draft and a `varSaveModePersistedToDevice` flag for preferences. Browser/editor preview often keeps the collection only for the current session.
- Surface that persistence state in the UI with clear labels like `Saved only in this session` so browser preview does not falsely imply the draft is saved on the phone.
- Helpful draft count text is more explicit than just `draft photo(s)`, for example separating device-persisted drafts, session-only drafts, and invalid drafts needing review.
- Storing `SourceAction` in the draft record is useful for future debugging and UI clarity, e.g. `Upload Now`, `Save Local`, or `Add to Batch`.
- Persist the save-mode toggle itself through `AppPreferences` with `SaveData`, and warn when that choice is only session-local because device storage is unavailable.
- If the live app still uses generated SharePoint form names, keep fallback docs/formulas for names like `Form1` and `DataCardValue5` instead of assuming everything was renamed cleanly.
- For desktop/browser multi-file attachment uploads, keep two explicit actions side by side: `Upload Files` for immediate online upload and `Save Local` for queuing selected attachments into `colPendingPhotos` first. This is clearer and safer than overloading one button.
- The single-photo `Save Local` button should not be a lightweight shortcut. Harden it to match the main phone queue logic: specific missing-field validation, duplicate-draft detection, queue-limit protection, stable filename generation, and session-only fallback warnings when `SaveData` cannot persist.
- Desktop/browser `Save Local` formulas should dedupe against already-queued drafts before collecting anything, ideally using patient + patient folder + upload type + visit date + original file name + file bytes. If some selected files are duplicates, keep the non-duplicates, skip the rest, and tell the user exactly which files were skipped.
- If desktop/browser immediate upload is attempted while offline, the warning should point staff to the explicit `Save Local` path instead of only telling them to wait for signal.
- After renaming UI labels such as `Upload Now` -> `Upload Online`, also update any stored `SourceAction` values, draft-gallery status formulas, and regression tests. Otherwise the docs/UI can drift from the actual draft-state logic.

# Patient list reliability
If the app reads patients from SharePoint:
- cache active patients locally as `PatientsCache`
- load cache first during startup
- refresh from SharePoint when connected
- keep dropdown formulas compatible with `cmbPatient.Selected.Title` and `cmbPatient.Selected.PatientFolderName`

# Desktop/browser multi-file note
For browser multi-file drag/drop uploads:
- use an `Attachments` control inside a SharePoint edit form that is actually bound to an attachments-capable source/list; pasted formulas alone are not enough if the form wiring is wrong
- keep a fallback formula set if the generated control names are still ugly (for example `Form1` and `DataCardValue5`)
- keep an alternate formula path if the attachment control is renamed cleanly (for example `attUploadFiles`)
- multi-file naming should append a per-batch token plus index, e.g. `-token-01`, `-token-02`
- if the app keeps a `Refresh Patients` button formula that directly calls `Sync New Patients`, treat that flow as required for rollout rather than optional docs-only wiring

# Verification checklist
On a real phone in Power Apps Mobile:
1. Set mode to `Local save`
2. Take/select a photo and tap `Upload Now`
3. Confirm it is renamed and saved into the draft queue
4. Set mode to `Online upload` with network disabled or bad signal
5. Tap `Upload Now` and confirm it falls back to a renamed local draft
6. Reconnect and tap `Upload Batch`
7. Confirm successful drafts disappear from the queue and failed ones remain
8. Confirm draft count text clearly says drafts are saved on the phone

# Pitfalls
- `SaveData` / `LoadData` behavior is limited in browser/editor preview; test on-device.
- Local drafts live inside the Power Apps app sandbox, not the normal phone photo library.
- Do not wait to name files until upload time; generate the final filename when the draft is first created.
- Validate patient and upload metadata before saving the draft, or you will accumulate unusable local drafts.
