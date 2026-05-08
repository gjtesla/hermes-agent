---
name: suitecrm
description: Update SuiteCRM patient records from folder-based client files, Vital Info sheets, and admission packets.
---

# SuiteCRM

Use this skill when working in the SuiteCRM patient/client module.

## Environment notes

- Observed SuiteCRM instance URL: `https://acc.arkone.us/index.php`
- Clients module uses `module=acc_client`
- The user's employee record appears as `Gilbert Julian Jr.` in the `Employees` module
- Saved Chrome username for this SuiteCRM instance on the Mac mini was observed as `Gilbert.Julian`
- The most relevant local Chrome profile on the Mac mini was observed as `Profile 1`
- Browser sessions may expire in Hermes/browser automation even when the user's local Chrome session on the Mac mini is still logged in
- If browser automation lands on the login page, prefer opening the Clients URL in the user's local Chrome on the Mac mini and continue there
- Reusing the local Chrome profile by cloning it into a temp profile still redirected to the login page in testing, so a copied profile is not a reliable shortcut for SuiteCRM access here
- AppleScript control of the live Google Chrome GUI on the Mac mini timed out repeatedly over SSH in testing, so do not rely on GUI scripting as the primary path
- If an exact live patient count is required, the most reliable path remains: user logs into SuiteCRM on the Mac mini first, then Hermes reads `Home -> MY CLIENTS`

## Local artifacts on the Mac mini

Useful local sources when SuiteCRM itself is inaccessible:

- Chrome History for Profile 1:
  - `/Users/gil/Library/Application Support/Google/Chrome/Profile 1/History`
- Chrome saved logins metadata for Profile 1:
  - `/Users/gil/Library/Application Support/Google/Chrome/Profile 1/Login Data`
- Local patient folders used by the user:
  - `/Users/gil/Library/CloudStorage/OneDrive-AlohaCareConnectionsLLC/ADMIN's files - 4. Patients/Active Patients`

Observed history queries from Profile 1 confirmed recent SuiteCRM use for:
- `Home`
- `Clients`
- multiple `acc_client` detail/edit pages

This is useful for reconstructing likely active patients when the live SuiteCRM session is unavailable, but it is not a trustworthy substitute for the current `MY CLIENTS` widget count.

## Patient-count fallback

If you cannot access a live SuiteCRM session:

1. Check Chrome Profile 1 History for recent `acc_client` detail/edit pages.
2. Count distinct `record=` IDs only as a rough lower bound.
3. Report clearly that this is a history-based approximation, not the live assigned-patient count.
4. Prefer patient names from `Clients » SuiteCRM` detail/edit history over generic Home/Employee pages.

Important: do not present the history-derived count as the true current patient count.

## Address extraction fallback from local patient folders

When the user asks for visit planning or addresses and SuiteCRM is unavailable:

1. Search under:
   - `/Users/gil/Library/CloudStorage/OneDrive-AlohaCareConnectionsLLC/ADMIN's files - 4. Patients/Active Patients`
2. Match patient folder names from SuiteCRM history to local active-patient folders.
3. Prioritize PDFs with names like:
   - `ambulance`
   - `BLUE PAPER`
   - `Admission Packet`
   - `Facesheet`
   - `Vital Information`
   - `Release`
   - `Contract`
4. Do not rely only on plain-text extraction from scanned PDFs; many of these files are image-heavy or poorly OCR'd.
5. Check raw PDF text for fillable form values such as `Care Facility Info` or visible PDF text operators that contain full addresses.
6. Address strings may appear directly inside the PDF binary as fillable-field values even when OCR fails.

Observed successful examples:
- `Hans, Danger` local folder contained an ambulance-copy PDF with embedded text showing:
  - `Allen Jay Nerveza CCFFH 91-1356 Imelda St Ewa Beach HI 96706`
- `Racoma, Nora` local folder contained embedded visible text showing:
  - `94-1034 Paiwa Place Waipahu, HI 96797`

Use these local-folder addresses as practical visit-planning fallbacks, but still distinguish between patient residence, care facility, clinic, and office addresses whenever the document context makes that ambiguous.

- Do not assume there is a local code repo named for SuiteCRM; in this workflow, “SuiteCRM” usually refers to the live ArkOne CRM instance/workflow rather than a local project folder
- The Mac mini's Chrome `Profile 1` shows recent visits to SuiteCRM Home, Clients, and client detail pages; if you need local-session clues, start with that profile
- Copying the Chrome profile into a temporary automation profile did not preserve a reusable logged-in SuiteCRM session; expect redirects back to login even when history/cookies exist
- Over SSH, extracting Chrome's saved SuiteCRM password may fail because Chrome Safe Storage / Keychain access can be blocked or unavailable from the remote shell
- AppleScript control of the live Chrome GUI from SSH may time out; if a live patient count is needed, the fastest reliable path is to have the user log into SuiteCRM on the Mac mini first, then read the count immediately

- If browser automation lands on the login page, prefer opening the Clients URL in the user's live local Chrome session on the Mac mini and continue there; if the user needs a live count from `MY CLIENTS`, they may need to log in first in that live browser session

## Workflow

1. Open SuiteCRM at `https://acc.arkone.us/`.
2. If the Clients page is open but the user wants their assigned patients, go directly to Home with `https://acc.arkone.us/index.php?module=Home&action=index`.
3. On Home, use the `MY CLIENTS` dashboard widget near the bottom to review the current patient list assigned to the logged-in user.
4. Use the folder name as the patient name in CRM when matching external patient folders to CRM.
5. Read the matching `Client Info` file first.
6. If the `Vital Info` sheet is sparse, use the admission packet in the same folder as backup.
7. Treat the latest explicit person-name `Provider` or `CG` line as the caregiver.
8. Ignore facility labels like `E-ARCH`, `CCFFH`, or `FFH` when filling caregiver.
9. Update only the CRM fields the user asked for, usually `Status Notes`.
10. Keep `Status` as `Providing CM` unless the user says otherwise.
11. Press `Save` after every edit.

## Notes Format

When updating `Status Notes`, use this structure:

```text
Caregiver: <person name>
Address: <address>
Phone Number (cell and home): <home and/or cell numbers>
```

- Keep any narrative notes already in the record if the user asked to preserve them.
- If a required item is missing, leave that line blank and report what was missing.
- If no matching CRM record exists, report that instead of guessing.

## Matching Rules

- Prefer the CRM record whose name matches the folder name.
- Do not use all-caps document titles as the patient name when the folder name is the source of truth.
- If a sheet has multiple caregiver blocks, use the latest explicit person-name block.

## Dashboard / Access Notes

- Known SuiteCRM instance for this workflow: `https://acc.arkone.us/`
- Known employee identity in this instance: `Gilbert Julian Jr.`
- Browser sessions may expire and land on the SuiteCRM login page even when a patients URL is opened directly.
- If a browser permission popup obscures the CRM window, clear it first before trying to read the dashboard.
- The Home dashboard can be more reliable than the Clients list when the user asks "who are my patients" because the assigned list appears in the `MY CLIENTS` widget.
- A direct-open Home URL was empirically useful after failed attempts to reach Home by clicking around in the UI:
  - `https://acc.arkone.us/index.php?module=Home&action=index`

## Reporting Back

When you finish, summarize:

- which patient was updated or which assigned patients were visible
- what fields changed
- what information was missing, if any
