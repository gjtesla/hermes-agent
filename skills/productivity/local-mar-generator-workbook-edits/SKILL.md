---
name: local-mar-generator-workbook-edits
description: Edit the user's MAR generator Excel workbooks locally on macOS, including locating imported workbooks, updating medication rows, and returning the revised .xlsx file.
version: 1.0.0
author: Hermes
license: MIT
metadata:
  hermes:
    tags: [MAR, Excel, openpyxl, OneDrive, medication, macOS]
---

# Local MAR Generator Workbook Edits

Use this when the user wants direct edits to a MAR Excel workbook on the local machine, especially files generated for the user's `mar-generator` project.

## When to use

- User asks to change doses or medication instructions in an `.xlsx` MAR workbook
- User asks to add/remove medication rows in a generated MAR workbook
- User asks to copy a OneDrive MAR workbook into the local MAR generator project folder

## Known local paths

Important real-world paths discovered in this environment:

- Local MAR generator project:
  - `/Users/gil/Documents/mar-generator-github`
- Example imported workbook destination:
  - `/Users/gil/Documents/mar-generator-github/Imported_MAR_fred_sasaki.xlsx`
- OneDrive root in active use:
  - `/Users/gil/Library/CloudStorage/OneDrive-AlohaCareConnectionsLLC`

## Critical tooling finding

Use `python3` in `terminal`, not `execute_code`, for workbook edits.

Why:
- `execute_code` sandbox did not have `openpyxl`
- local `python3` did have `openpyxl` installed (`3.1.5` observed)

So for `.xlsx` edits, prefer a `terminal` Python heredoc like:

```bash
python3 - <<'PY'
from openpyxl import load_workbook
from pathlib import Path
path = Path('/absolute/path/to/workbook.xlsx')
wb = load_workbook(path)
# modify workbook
wb.save(path)
print('saved')
PY
```

## Workbook structure found in imported MAR files

For `Imported_MAR_fred_sasaki.xlsx`, the workbook contained these sheets:

- `Patients`
- `Medications`
- `Mapping`
- `Lists`

### Patients sheet

Columns observed:
- `Last Name`
- `First Name`
- `Month`
- `Year`
- `Allergies`
- `Care Provider`
- `Visiting RN`
- `RN Case Manager`

### Medications sheet

Columns observed:
1. `Last Name`
2. `First Name`
3. `Medication`
4. `Date Ordered`
5. `Route`
6. `Dose`
7. `Dose Unit`
8. `Time`
9. `Instructions`
10. `Active`

In practice, many imported rows may leave `Route`, `Dose`, and `Dose Unit` empty and store the effective sig in `Instructions`.

## Safe edit workflow

1. Load workbook with `openpyxl` using local `python3`
2. Inspect `Medications` rows first and print current values before editing
3. If updating an existing med, match by exact medication name in column `C`
4. For sig-only changes, update column `I` (`Instructions`)
5. For timing changes, update column `H` (`Time`)
6. For new meds, append a full row to `Medications`
7. Save workbook in place unless user asked for a copy
8. Re-open and print all populated medication rows to verify edits
9. Return the final `.xlsx` to the user directly if requested

## Example: update existing insulin row

```bash
python3 - <<'PY'
from openpyxl import load_workbook
from pathlib import Path
path = Path('/Users/gil/Documents/mar-generator-github/Imported_MAR_fred_sasaki.xlsx')
wb = load_workbook(path)
ws = wb['Medications']
for row in range(2, ws.max_row + 1):
    med = ws[f'C{row}'].value
    if med == 'Insulin Galargine (Lantus) 100 unit pen':
        ws[f'I{row}'] = 'inject 8 units, once a day, SQ, at bedtime'
        break
wb.save(path)
print('Updated insulin row')
PY
```

## Example: append medication rows

```bash
python3 - <<'PY'
from openpyxl import load_workbook
from pathlib import Path
path = Path('/Users/gil/Documents/mar-generator-github/Imported_MAR_fred_sasaki.xlsx')
wb = load_workbook(path)
ws = wb['Medications']
rows_to_add = [
    ['Sasaki', 'Fred', 'Calcium/D3 600-400 tab', None, None, None, None, '8 AM', 'take 1 tablet, PO, daily with breakfast', 'Yes'],
    ['Sasaki', 'Fred', 'Acetaminophen 325 mg tab', None, None, None, None, None, 'take 2 tab, PO, every 4 hours PRN for pain or fever >100.F, not to exceed more than 3000 mg per 24-hour period', 'Yes'],
]
for row in rows_to_add:
    ws.append(row)
wb.save(path)
print('Added rows')
PY
```

## Copying from OneDrive into MAR generator

If the user asks to "send it to the MAR generator," a practical interpretation that worked was to copy the workbook into the local project folder.

A safe approach is:
- source file remains in OneDrive
- destination is under `/Users/gil/Documents/mar-generator-github/`

Because shell quoting can get messy with apostrophes in paths like `ADMIN's files ...`, a robust pattern is to use Python or strongly quoted shell commands.

Example with Python-safe copy:

```bash
python3 - <<'PY'
from pathlib import Path
import shutil
src = Path("/Users/gil/Library/CloudStorage/OneDrive-AlohaCareConnectionsLLC/ADMIN's files - 4. Patients/Active Patients/Sasaki, Fred 09042025/4. MAR and Flowsheets/01_MAR/Imported_MAR_fred_sasaki.xlsx")
dst = Path('/Users/gil/Documents/mar-generator-github/Imported_MAR_fred_sasaki.xlsx')
shutil.copy2(src, dst)
print(dst)
PY
```

## Updating start dates / date ordered

When the user gives medication start dates, update column `D` (`Date Ordered`) on the matching `Medications` row.

Pattern:

```bash
python3 - <<'PY'
from openpyxl import load_workbook
from datetime import datetime
from pathlib import Path

path = Path('/Users/gil/Documents/mar-generator-github/Imported_MAR_fred_sasaki.xlsx')
wb = load_workbook(path)
ws = wb['Medications']

for row in range(2, ws.max_row + 1):
    med = ws[f'C{row}'].value or ''
    if med == 'Calcium/D3 600-400 tab':
        ws[f'D{row}'] = datetime(2025, 9, 11)

wb.save(path)
print('Updated dates')
PY
```

## Advance an imported MAR to a new month

Use this when the user says to use the MAR generator and change the month, like taking a current MAR DOCX/PDF source and producing the next monthly workbook/PDF.

Observed Farone workflow that worked:
1. Import the source DOCX into a local workbook with `import_existing_mar.py`.
2. If the newest source is unreadable or cloud-hydrated, fall back to the most recent readable source instead of stopping.
3. Update `Patients!C2` to the target month, and `Patients!D2` only if the year also changes.
4. If `mar_overlay_fixed.py` needs a name, pass the exact `First Name + Last Name` as stored in the workbook.
5. Generate the PDF with `mar_overlay_fixed.py` using `--workbook`, `--client-name`, and `--out`.
6. Verify both the `.xlsx` and `.pdf` exist before replying.

Example that worked for Farone:

```bash
cd /Users/gil/Documents/mar-generator-github
python3 import_existing_mar.py \
  '/Users/gil/.hermes/cache/documents/doc_60bb77dcd30f_FARONE EU MARPRN 032026.docx' \
  -o '/Users/gil/Documents/mar-generator-github/Imported_MAR_farone_eu_may.xlsx'
```

Then:

```bash
python3 - <<'PY'
from openpyxl import load_workbook
from pathlib import Path
path = Path('/Users/gil/Documents/mar-generator-github/Imported_MAR_farone_eu_may.xlsx')
wb = load_workbook(path)
wb['Patients']['C2'] = 'May'
wb.save(path)
print('saved')
PY
```

Then:

```bash
cd /Users/gil/Documents/mar-generator-github
python3 mar_overlay_fixed.py \
  --workbook '/Users/gil/Documents/mar-generator-github/Imported_MAR_farone_eu_may.xlsx' \
  --client-name 'Eugenie Farone' \
  --out '/Users/gil/Documents/mar-generator-github/FARONE_EU_MAR_052026.pdf'
```

Verification pattern:

```bash
python3 - <<'PY'
from pathlib import Path
for p in [
    Path('/Users/gil/Documents/mar-generator-github/Imported_MAR_farone_eu_may.xlsx'),
    Path('/Users/gil/Documents/mar-generator-github/FARONE_EU_MAR_052026.pdf'),
]:
    print(p, p.exists(), p.stat().st_size if p.exists() else 0)
PY
```

## Duplicate-med cleanup

A real-world failure mode is appending a new med that is actually a more specific replacement for an existing one.

Observed example:
- existing row: `Insulin Galargine (Lantus) 100 unit pen`
- later added row: `Lantus Solostar 100 unit/ml injection`

If the user asks to clean up the duplicate, delete the older/generic row and keep the more specific/current row.

Pattern:

```bash
python3 - <<'PY'
from openpyxl import load_workbook
from pathlib import Path

path = Path('/Users/gil/Documents/mar-generator-github/Imported_MAR_fred_sasaki.xlsx')
wb = load_workbook(path)
ws = wb['Medications']

row_to_delete = None
for row in range(2, ws.max_row + 1):
    med = ws[f'C{row}'].value or ''
    if med == 'Insulin Galargine (Lantus) 100 unit pen':
        row_to_delete = row
        break

if row_to_delete:
    ws.delete_rows(row_to_delete, 1)

wb.save(path)
print('Removed duplicate row')
PY
```

After cleanup, re-print all insulin-related rows and verify only the intended one remains.

## Import a monthly MAR DOCX into a prefilled Excel workbook

When the user asks to "send it to the MAR generator" for a patient whose source MAR already exists as a `.docx`, import the source document directly with the project's importer.

See `references/month-rollover-and-client-name.md` for the session-tested month rollover and client-name matching quirks.

Real-world source pattern found in OneDrive:
- `/Users/gil/Library/CloudStorage/OneDrive-AlohaCareConnectionsLLC/ADMIN's files - 4. Patients/Active Patients/Tomihama, Leonard 08282025 (initial 09022025)/4. MAR and Flowsheets/01_MAR/YEAR/2026/04 APR/Tomihama Le MAR 042026.docx`
- nearby alternates may include:
  - `.../03 MAR/Tomihama Le MAR 032026.docx`
  - `.../04 APR/Tomihama Le MARPRN 042026.docx`

Exact pattern that worked:

```bash
cd /Users/gil/Documents/mar-generator-github
python3 import_existing_mar.py \
  '/Users/gil/Library/CloudStorage/OneDrive-AlohaCareConnectionsLLC/ADMIN'"'"'s files - 4. Patients/Active Patients/Tomihama, Leonard 08282025 (initial 09022025)/4. MAR and Flowsheets/01_MAR/YEAR/2026/04 APR/Tomihama Le MAR 042026.docx' \
  -o '/Users/gil/Documents/mar-generator-github/Imported_MAR_tomihama_leonard.xlsx'
```

Observed success output:
- `Imported Tomihama, Leonard`
- `Medication rows: 5`
- `/Users/gil/Documents/mar-generator-github/Imported_MAR_tomihama_leonard.xlsx`

Practical rule:
- Prefer the most recent regular `MAR` docx first
- Use `MARPRN` only if the user explicitly wants the PRN sheet or no regular MAR exists
- March/April folders may both exist; when the user says "it might be March or April," choose April if present because it is the more recent source
- If the newest PRN source exists but throws `Resource deadlock avoided` / `BadZipFile`, fall back to the next-most-recent readable PRN DOCX (for Tomihama, April 2026 was unreadable and March 2026 imported successfully)

## PRN import cleanup after DOCX import

A real-world Tomihama PRN import exposed a reusable cleanup pattern.

Observed behavior after importing a PRN DOCX:
- the `Medications` sheet can contain repeated placeholder rows like `PRN MEDICATIONS`
- a real medication may be fused into a long medication-name string instead of a clean med row
- the final PRN workbook may need to contain only the actual PRN meds, not multiple section-label rows

Observed Tomihama PRN rows after import:
- repeated `PRN MEDICATIONS` rows
- a merged polyethylene glycol line embedded in column `Medication`
- `QUEtiapine 25 mg tab (SEROquel)` as a normal row

Safe cleanup workflow for PRN-only sheets:
1. Inspect all populated rows in `Medications` first.
2. Keep only the actual PRN meds the user wants.
3. Normalize messy imported med names into clean medication names.
4. Rebuild the sheet body from scratch under the existing header row.
5. Regenerate the PDF and verify placement/order.

Example Tomihama cleanup that worked:
- keep only:
  - `Polyethylene Glycol 17 GM/SCOOP Powder (Miralax)`
  - `QUEtiapine 25 mg tab (SEROquel)`
- normalize polyethylene glycol instructions to:
  - `take 17 g by mouth once per day as needed for constipation; dilute in 8 fluid ounces water, juice, soda, or coffee`
- normalize quetiapine instructions to:
  - `take 1 tab PO per day as needed for delirium or agitation`
- if the user wants the section header retained, keep a single `PRN MEDICATIONS` row only once
- if the user says to remove `PRN MEDICATIONS`, delete that row entirely so only the actual meds remain
- if the user wants a specific ordered date on the first-page med, set `Date Ordered` directly on that med row (Tomihama example: polyethylene glycol `9/19/25`)

Example rebuild pattern:

```bash
python3 - <<'PY'
from openpyxl import load_workbook
from pathlib import Path
path = Path('/Users/gil/Documents/mar-generator-github/Imported_MAR_tomihama_leonard_prn.xlsx')
wb = load_workbook(path)
ws = wb['Medications']
header = [ws.cell(1,c).value for c in range(1,11)]
rows = [
    ['Leonard', 'Tomihama,', 'Polyethylene Glycol 17 GM/SCOOP Powder (Miralax)', '9/19/25', None, None, None, None,
     'take 17 g by mouth once per day as needed for constipation; dilute in 8 fluid ounces water, juice, soda, or coffee', 'Yes'],
    ['Leonard', 'Tomihama,', 'QUEtiapine 25 mg tab (SEROquel)', None, None, None, None, None,
     'take 1 tab PO per day as needed for delirium or agitation', 'Yes'],
]
ws.delete_rows(1, ws.max_row)
ws.append(header)
for row in rows:
    ws.append(row)
wb.save(path)
PY
```

Verification rule:
- reprint all populated `Medications` rows after cleanup
- confirm only the intended PRN meds remain
- if the user asked to remove the `PRN MEDICATIONS` label row, verify it is absent before regenerating the PDF
- But if the newest PRN source is unreadable due to OneDrive hydration/deadlock issues, fall back to the next most recent readable PRN DOCX rather than stopping. Real Tomihama example: `04 APR/Tomihama Le MARPRN 042026.docx` existed but threw `Resource deadlock avoided` / `zipfile.BadZipFile`, while `03 MAR/Tomihama Le MARPRN 032026.docx` imported successfully and was then advanced to May 2026.

## Month fixes after import

Imported workbooks may carry over the original source month. If the user wants the next month prepared, update `Patients!C2` directly.

Example that worked:

```bash
python3 - <<'PY'
from openpyxl import load_workbook
from pathlib import Path
path = Path('/Users/gil/Documents/mar-generator-github/Imported_MAR_tomihama_leonard.xlsx')
wb = load_workbook(path)
wb['Patients']['C2'] = 'May'
wb.save(path)
print('Month updated to May')
PY
```

## Psycho / psych-sheet reality check

A user may ask for "the psycho sheet," but imported MAR workbooks in this project may not contain a separate psych/psycho tab.

Observed workbook sheet set for `Imported_MAR_tomihama_leonard.xlsx`:
- `Patients`
- `Medications`
- `Mapping`
- `Lists`

Practical rule:
- First inspect sheet names
- If there is no sheet whose name contains `psych` or `psycho`, tell the user there is no separate psych sheet
- Then identify psych meds from the `Medications` sheet instead

Observed example psych med:
- `Escitalopram (Lexapro) 5 mg - tab`
- time: `9 AM`
- instructions: `take 1 tab PO one time per day in AM to improve mood`

## Compare photographed med lists against the MAR workbook

When the user sends photos/screenshots of a medication list and asks whether the MAR matches, use a local OCR fallback if vision tooling is unavailable.

Real-world finding:
- `vision_analyze` can fail in this environment with a model/provider mismatch
- local OCR via `tesseract` + optional `magick` preprocessing worked well enough to extract the med list from phone photos

Useful pattern:

```bash
python3 - <<'PY'
from openpyxl import load_workbook
from pathlib import Path
path = Path('/Users/gil/Documents/mar-generator-github/Imported_MAR_fred_sasaki.xlsx')
wb = load_workbook(path, data_only=True)
ws = wb['Medications']
for row in range(2, ws.max_row + 1):
    vals = [ws.cell(row, c).value for c in range(1, 11)]
    if any(v not in (None, '') for v in vals):
        print(vals)
PY
```

For OCR from local images:

```bash
tmpdir=$(mktemp -d)
magick input.jpg -colorspace Gray -resize 200% -sharpen 0x1 "$tmpdir/prep.png"
tesseract "$tmpdir/prep.png" stdout --psm 6
```

Practical comparison checklist from a real Fred Sasaki review:
- compare presence/absence of each med line-by-line
- compare PRN vs scheduled directions
- compare device/supply items too, not just oral meds
- compare insulin dose exactly
- watch for duplicate or inconsistent calcium/vitamin D rows
- remove meds from the workbook if the photographed current med list no longer includes them

Observed discrepancy types that mattered:
- dose mismatch (`Lantus` 8 units in workbook vs 4 units on photographed list)
- sig mismatch (`Albuterol` 1 puff daily in workbook vs 2 puffs q4h PRN on photographed list)
- missing supplies/devices (`Dexcom G7 Sensor`, `OneTouch Ultra 2 Kit with Device`)
- missing topical (`Kukui nut oil`)
- duplicate/inconsistent calcium rows (400 mg entry vs 600 mg+D3 entry)

## Save the edited workbook into the patient's month folder

If the user wants the updated workbook placed in the patient's monthly MAR folder, copy the edited workbook into the OneDrive month folder and use the patient's normal filename convention there.

### OneDrive hydration / deadlock fallback for MAR source files

A real-world Farone case showed that the newest MAR source in OneDrive can exist in Finder/search results but still fail to open or copy cleanly:
- `.docx` may throw `PackageNotFoundError` in `python-docx`
- `file`, `cp`, `open(..., 'rb')`, `pypdf`, or `pymupdf` can fail with `Resource deadlock avoided`
- a PDF may report `no objects found` even though the file path exists

Practical fallback:
1. Try the newest month first.
2. If the newest source is unreadable/hydration-broken, test the prior month's MAR source files (`file ...`, then `python-docx` or the importer).
3. Use the most recent source that is actually readable/importable, then change the workbook month to the target month.
4. State that you used the most recent reliable source, not necessarily the newest timestamped file.

Observed example:
- Farone March 2026 MAR source existed but was unreadable / deadlocked.
- Farone February 2026 MAR DOCX was readable and importable.
- Importing February, then changing `Patients!C2` to `May` and regenerating the PDF, produced a usable May MAR.

## Build a new month MAR when the latest source is a DOCX/PDF in the patient folder

When the user asks for a fresh monthly MAR (for example, “update it for May and send PDF”), prefer the most recent patient-specific MAR source under that patient's `4. MAR and Flowsheets/01_MAR/...` folders.

### Recommended source-selection order
1. Most recent patient-specific regular MAR `.docx`
2. If needed, the most recent regular MAR `.pdf`
3. Only use PRN MAR files if the user specifically asked for PRN or there is no regular MAR source

### Important OneDrive hydration finding
Recent MAR source files in OneDrive may exist by name but still fail to read because they are cloud placeholders.
Observed failure modes:
- `Resource deadlock avoided`
- `PackageNotFoundError` from `python-docx`
- PyMuPDF / pypdf failures such as `Failed to open file` or `no objects found`

Practical checks:
```bash
file "/absolute/path/to/MAR.docx"
```
- If `file` reports `Microsoft Word 2007+`, the DOCX is locally readable.
- If `file` fails with `Resource deadlock avoided`, treat the file as unreadable for now and fall back to the next-most-recent hydrated source.

### Real-world fallback pattern that worked
For Farone, the newest March 2026 source existed in the folder but was unreadable due to hydration/deadlock issues.
The February 2026 MAR DOCX was readable and imported successfully, then the workbook month was advanced to May 2026 before generating the new PDF.

### Import into the MAR generator
Use the project importer directly:

```bash
cd /Users/gil/Documents/mar-generator-github
python3 import_existing_mar.py \
  "/absolute/path/to/source MAR.docx" \
  -o "/Users/gil/Documents/mar-generator-github/Imported_MAR_patient_name.xlsx"
```

Example that worked for Farone:
```bash
cd /Users/gil/Documents/mar-generator-github
python3 import_existing_mar.py \
  "/Users/gil/Library/CloudStorage/OneDrive-AlohaCareConnectionsLLC/ADMIN's files - 4. Patients/Active Patients/Farone, Eugenie 10012025/4. MAR and Flowsheets/01_MAR/2026/02 FEB/FARONE EU MAR 022026.docx" \
  -o "/Users/gil/Documents/mar-generator-github/Imported_MAR_farone_eugenie.xlsx"
```

Observed success output:
- `Imported Eugenie Farone`
- `Medication rows: 9`

### Advance the workbook to the target month
After import, update the `Patients` sheet month/year directly:

Important client-name matching gotcha:
- Some imported workbooks store the patient as `Last Name = Leonard` and `First Name = Tomihama,` (swapped/odd punctuation from the source import).
- If `mar_overlay_fixed.py` fails with `ValueError: Patient not found in workbook: Leonard Tomihama`, inspect `Patients!A2:B2` and retry with the exact imported display order, e.g. `--client-name 'Tomihama, Leonard'`.

```bash
python3 - <<'PY'
from openpyxl import load_workbook
from pathlib import Path
path = Path('/Users/gil/Documents/mar-generator-github/Imported_MAR_farone_eugenie.xlsx')
wb = load_workbook(path)
wb['Patients']['C2'] = 'May'
wb['Patients']['D2'] = 2026
wb.save(path)
print('saved')
PY
```

### Save into the patient month folder and generate the PDF
For Farone, the May 2026 destination pattern was:
- folder:
  - `/Users/gil/Library/CloudStorage/OneDrive-AlohaCareConnectionsLLC/ADMIN's files - 4. Patients/Active Patients/Farone, Eugenie 10012025/4. MAR and Flowsheets/01_MAR/2026/05 MAY`
- workbook:
  - `FARONE EU MAR 052026.xlsx`
- pdf:
  - `FARONE EU MAR 052026.pdf`

Use the workbook from the generator as the source, copy it into the month folder, then run `mar_overlay_fixed.py` against that copied workbook.

Real-world path pattern for Fred Sasaki:
- patient root:
  - `/Users/gil/Library/CloudStorage/OneDrive-AlohaCareConnectionsLLC/ADMIN's files - 4. Patients/Active Patients/Sasaki, Fred 09042025/4. MAR and Flowsheets/01_MAR/YEAR/2026`
- month folder:
  - `05 MAY`
- workbook filename:
  - `Sasaki Fr MAR.xlsx`
- pdf filename:
  - `Sasaki Fr MAR 052026.pdf`

Safe pattern:

```bash
python3 - <<'PY'
from pathlib import Path
import shutil
src = Path('/Users/gil/Documents/mar-generator-github/Imported_MAR_fred_sasaki.xlsx')
dest_dir = Path("/Users/gil/Library/CloudStorage/OneDrive-AlohaCareConnectionsLLC/ADMIN's files - 4. Patients/Active Patients/Sasaki, Fred 09042025/4. MAR and Flowsheets/01_MAR/YEAR/2026/05 MAY")
dest_dir.mkdir(parents=True, exist_ok=True)
shutil.copy2(src, dest_dir / 'Sasaki Fr MAR.xlsx')
print(dest_dir)
PY
```

Verification:
- ensure the month folder exists; create it if missing
- verify the copied workbook exists before generating the PDF
- save the PDF directly into the same month folder

## PRN MAR cleanup after import

A real-world Tomihama PRN import showed that `import_existing_mar.py` can produce noisy PRN rows after importing a PRN DOCX.

Observed failure mode:
- multiple duplicate rows whose `Medication` value is just `PRN MEDICATIONS`
- the actual PRN medication text may be embedded in a long medication-name string rather than a clean normalized row
- the user may want only the true PRN meds preserved

Practical cleanup pattern that worked:
1. Inspect the `Medications` sheet first and print all populated rows.
2. Keep only the rows for the real PRN meds the user wants.
3. Delete repeated `PRN MEDICATIONS` rows.
4. If the user wants no section header, remove the `PRN MEDICATIONS` header row entirely.
5. Normalize the med names/instructions into clean rows.
6. If needed, set `Date Ordered` manually on the imported PRN med row.
7. Regenerate the PDF and copy both `.xlsx` and `.pdf` into the patient's month folder.

Tomihama example that worked:
- keep only:
  - `Polyethylene Glycol 17 GM/SCOOP Powder (Miralax)`
  - `QUEtiapine 25 mg tab (SEROquel)`
- remove all extra `PRN MEDICATIONS` rows
- later user correction: remove the remaining `PRN MEDICATIONS` header row too
- set Polyethylene Glycol `Date Ordered` to `9/19/25`

Useful pattern:

```bash
python3 - <<'PY'
from openpyxl import load_workbook
from pathlib import Path
path = Path('/Users/gil/Documents/mar-generator-github/Imported_MAR_tomihama_leonard_prn.xlsx')
wb = load_workbook(path)
ws = wb['Medications']
rows = []
for r in range(2, ws.max_row + 1):
    vals = [ws.cell(r,c).value for c in range(1,11)]
    med = vals[2] or ''
    if med == 'PRN MEDICATIONS':
        continue
    if 'Polyethylene Glycol' in str(med):
        vals[2] = 'Polyethylene Glycol 17 GM/SCOOP Powder (Miralax)'
        vals[3] = '9/19/25'
        vals[8] = 'take 17 g by mouth once per day as needed for constipation; dilute in 8 fluid ounces water, juice, soda, or coffee'
        rows.append(vals)
    elif 'QUEtiapine' in str(med) or 'Quetiapine' in str(med):
        vals[2] = 'QUEtiapine 25 mg tab (SEROquel)'
        vals[8] = 'take 1 tab PO per day as needed for delirium or agitation'
        rows.append(vals)
ws.delete_rows(2, ws.max_row - 1)
for vals in rows:
    ws.append(vals)
wb.save(path)
print('saved')
PY
```

Verification checklist for PRN cleanup:
- confirm only the intended PRN meds remain in `Medications`
- confirm whether the user wants a `PRN MEDICATIONS` header row or no header row
- confirm `Date Ordered` values on the kept meds
- regenerate the PDF after cleanup; do not assume the old PDF reflects workbook edits
- copy the updated `.xlsx` and `.pdf` into the patient's target month folder

## Generate MAR PDF from the edited workbook

### Time-column formatting rule before PDF generation

Before generating the PDF, make sure the `Time` column contains only times, not dose annotations.

Real-world Farone correction:
- Bad `Time` values:
  - `8 AM (2 tabs), 8 PM (1 tab)`
  - `8 AM (1/2 tab), 8 PM (3 tabs)`
- Corrected `Time` values:
  - `8 AM, 8 PM`
  - `8 AM, 8 PM`
- Keep the dose split details in `Instructions`, not `Time`.

Practical rule:
- `Time` should contain only schedule strings like `8 AM`, `8 PM`, `8 AM, 8 PM`, `10 AM, 3 PM`
- put quantities like `2 tabs`, `1/2 tab`, `3 tabs`, `hold if sleepy`, etc. in `Instructions`
- if a generated PDF shows tab/dose notes visually crowding the Time column, clean the workbook and regenerate

Once the workbook is correct, generate the final MAR PDF locally with the project's CLI script:

- script: `/Users/gil/Documents/mar-generator-github/mar_overlay_fixed.py`
- template default is already wired inside the project

Exact pattern that worked:

```bash
cd /Users/gil/Documents/mar-generator-github
python3 mar_overlay_fixed.py \
  --workbook '/Users/gil/Documents/mar-generator-github/Imported_MAR_fred_sasaki.xlsx' \
  --client-name 'Fred Sasaki' \
  --out '/Users/gil/Documents/mar-generator-github/MAR_fred_sasaki.pdf'
```

The script prints the output PDF path on success.

Important finding:
- `--client-name` is a reliable selector when the workbook contains a single known patient name such as `Fred Sasaki`
- The generated output filename pattern can be made explicit with `--out` instead of relying on defaults

## Compare MAR workbook against photographed medication lists

When the user sends photos/screenshots of a medication list and asks whether the MAR matches, use this reconciliation workflow.

### Preferred workflow

1. Read the active MAR workbook first with local `python3` + `openpyxl` and print all populated rows from the `Medications` sheet.
2. Extract the photographed med list.
   - First choice can be the vision tool if working.
   - If image analysis is unavailable or failing in this environment, use a local OCR fallback:

```bash
python3 - <<'PY'
from PIL import Image
for p in ['/absolute/image1.jpg', '/absolute/image2.jpg']:
    img = Image.open(p)
    print(p, img.size)
PY

# Improve OCR readability, then run tesseract
magick '/absolute/image.jpg' -colorspace Gray -resize 200% -sharpen 0x1 /tmp/ocr.png
tesseract /tmp/ocr.png stdout --psm 6
```

Observed local tools available on macOS here:
- `/opt/homebrew/bin/tesseract`
- `/opt/homebrew/bin/magick`

3. Normalize each external med into:
   - medication name
   - strength
   - sig/directions
   - timing/frequency
4. Compare against the MAR line by line.
5. Report findings in buckets:
   - matches
   - present but mismatched directions/dose/time
   - missing from MAR
   - duplicates or inconsistent entries already inside MAR
6. Call out true safety-relevant mismatches first, especially:
   - insulin dose differences
   - inhaler PRN vs scheduled differences
   - missing diabetes supplies/sensors
7. Only edit the workbook after the user confirms the photographed list is the source of truth.

### Real-world reconciliation findings for Fred Sasaki

Comparing a photographed Epic medication list against `Imported_MAR_fred_sasaki.xlsx` revealed reusable patterns:
- `insulin glargine` on the photo list showed `4 units nightly`, while MAR had `Lantus Solostar ... inject 8 units ... nightly at bedtime`.
- `albuterol hfa` on the photo list showed `2 puffs every 4 hours PRN wheezing`, while MAR had `take 1 puff, inhalation, daily`.
- `Dexcom G7 Sensor` appeared on the photo list but was missing from MAR.
- `kukui nut oil` appeared on the photo list but was missing from MAR.
- `ONE TOUCH ULTRA 2 KIT WITH DEVICE` appeared on the photo list but was not listed separately on MAR.
- Calcium products can appear duplicated/inconsistent across sources; in that comparison the MAR contained both a `400-10` calcium/cholecalciferol item and a `600-400` calcium/D3 item.
- User-corrected final calcium choice can differ from your initial cleanup choice. In one real correction, the workbook first kept `Calcium 600mg - cholecalciferol 10mcg 600-10 MG-MCG tab`, then the user clarified the desired final entry was `Calcium/D3 600-400 tab`. Treat the user's chosen label as ground truth and update both the workbook and regenerated PDF to match.

### Reporting pattern

When done, summarize as:
- what fully matches
- what is present but wrong
- what is missing
- what looks duplicated/inconsistent
- whether the workbook should be updated now

## Tomihama PRN cleanup pattern

A real-world Tomihama PRN import showed a specific failure mode after importing a PRN DOCX.

Observed source behavior:
- Newest source path:
  - `.../2026/04 APR/Tomihama Le MARPRN 042026.docx`
- That file existed but was unreadable due to OneDrive hydration / deadlock issues:
  - `OSError(11, 'Resource deadlock avoided')`
  - `zipfile.BadZipFile: File is not a zip file`
- The next-most-recent readable source worked:
  - `.../2026/03 MAR/Tomihama Le MARPRN 032026.docx`

Practical rule:
- If the newest PRN source fails with deadlock / bad zip, immediately test prior month PRN DOCX files until you find a readable one.
- Then import the latest readable PRN source, advance the month/year, and continue editing.

Observed import result shape for `Imported_MAR_tomihama_leonard_prn.xlsx`:
- `Patients!C2` carried over `March`
- `Patients!D2` carried over `2026`
- `Medications` contained junk header rows like repeated `PRN MEDICATIONS`
- actual PRN meds included:
  - `Polyethylene Glycol 17 GM/SCOOP Powder (Miralax)`
  - `QUEtiapine 25 mg tab (SEROquel)`

When the user wants the PRN MAR to contain only the real meds and not the repeated header clutter, rebuild the `Medications` sheet body to:
1. keep the normal column header row
2. remove repeated `PRN MEDICATIONS` rows entirely, or keep only one if the user explicitly wants a section label
3. keep only the actual PRN medication rows the user confirms
4. normalize long imported medication strings into a clean medication name + instructions split

Example normalization that worked:
- `Polyethylene Glycol 17 GM/SCOOP Powder (Miralax)`
  - instructions:
    - `take 17 g by mouth once per day as needed for constipation; dilute in 8 fluid ounces water, juice, soda, or coffee`
- `QUEtiapine 25 mg tab (SEROquel)`
  - instructions:
    - `take 1 tab PO per day as needed for delirium or agitation`

Important pagination/layout finding:
- If the user says a med like polyethylene glycol should appear on the first page, removing the standalone `PRN MEDICATIONS` header row can help pull the medication upward in the generated PDF.
- If the user also gives a missing date ordered, set it explicitly in column `D` before regenerating the PDF.

Observed example that the user wanted:
- set polyethylene glycol `Date Ordered` to `9/19/25`
- remove the `PRN MEDICATIONS` row
- regenerate the PDF and overwrite the month-folder deliverables

## Pitfalls

- `execute_code` may fail with `ModuleNotFoundError: No module named 'openpyxl'`
- Imported workbooks may already contain a near-duplicate medication, so blindly appending can create duplicates
- The user may request an edit that conflicts with an existing row, especially for insulin products like `Lantus` vs `Lantus Solostar`
- If the request appears contradictory, inspect the current med list first and confirm the exact intended change before adding rows
- If you delete a row, remember that all later row numbers shift; re-open and verify after deletion
- After editing the workbook, do not assume the MAR PDF is updated automatically — run `mar_overlay_fixed.py` explicitly
- Vision/image-analysis tools may fail intermittently in this environment; when they do, prefer the local `magick` + `tesseract` fallback instead of stopping

## Verification checklist

Before finishing:
- print the updated med list from `Medications`
- confirm the edited instruction text exactly matches the user's request
- confirm any requested `Date Ordered` values were saved correctly
- check whether any duplicate med rows were introduced intentionally or unintentionally
- if duplicates were cleaned up, print the relevant med family (`insulin`, `lantus`, etc.) to prove only the intended row remains
- if user asked for a PDF, run `mar_overlay_fixed.py` and verify the output file exists
- if user asked for the file, return the updated `.xlsx` path directly
