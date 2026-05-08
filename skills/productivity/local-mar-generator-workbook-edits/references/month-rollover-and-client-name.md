# Month rollover and client-name quirks

Session-tested workflow notes for importing a monthly MAR DOCX, advancing the month, and rendering the PDF.

## What worked

- Import the most recent readable source DOCX with `import_existing_mar.py`.
- After import, set `Patients!C2` to the requested month and keep `Patients!D2` aligned to the year.
- Generate the PDF with `mar_overlay_fixed.py --workbook ... --client-name ... --out ...`.

## Quirks

- Some source files in OneDrive are present but unreadable because of hydration/deadlock issues.
- If `python-docx`, `cp`, `file`, or PDF readers fail with `Resource deadlock avoided`, fall back to the prior month’s readable source.
- `mar_overlay_fixed.py` matches the patient by exact display name or patient ID.
- If the workbook stores `Last Name = Farone` and `First Name = Eugenie`, the matching client name may need to be `Eugenie Farone`.
- If the workbook stores swapped or punctuated names, inspect `Patients!A2:B2` first and use the exact display name the overlay script expects.

## Good verification

- Print `Patients!A2:D2` after import.
- Print the `Medications` rows before generating the PDF.
- Confirm the final PDF exists in the expected month folder.
