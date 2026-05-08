---
name: patient-folder-pdf-form-fill
description: Fill a local PDF form using information mined from a patient’s local OneDrive folder, especially when the PDF has AcroForm widgets and source records are mixed PDF/DOCX files.
version: 1.0.0
author: Hermes
license: MIT
---

# Patient-folder PDF form fill

Use this when the user gives you a local PDF form and asks you to fill it using data found in a patient folder on disk, especially OneDrive/CloudStorage folders with mixed medical PDFs and DOCX files.

## When to use
- A PDF form is already provided locally
- The user points you to a patient folder in OneDrive/CloudStorage
- You need to extract facts from multiple local records, then write them into PDF fields
- The PDF is an AcroForm/fill-in form rather than a scanned image

## Key findings from real use
- `fitz` / PyMuPDF can inspect and fill PDF widgets without needing PyPDF2
- `PyPDF2` may be unavailable locally even when `fitz` works
- `page.widgets()` exposes field names, field types, current values, and positions
- For checkboxes/radios, setting `widget.field_value = widget.on_state()` then `widget.update()` works reliably
- Saving a copy first, then using `doc.saveIncr()` is a safe pattern for in-place form filling
- OneDrive/CloudStorage files may fail to open or recurse with `Resource deadlock avoided` or `Failed to open file` if not hydrated locally. Prefer targeted files over broad recursive scans.
- OneDrive `.docx` files may also fail with `Package not found` even when the filename exists; treat that as another cloud-placeholder/hydration issue rather than assuming the document is corrupt.
- Some patient PDFs are image-only bundles with no text layer. If `page.get_text()` returns blank, rasterize pages with PyMuPDF and run OCR with `tesseract` to inspect the content.
- Large combined monthly packets (behavior / rehab / MAR / caregiver notes) can still be useful even if the caregiver-notes doc itself is unavailable; OCR the first several pages and pull only high-confidence lifestyle context.
- User-supplied facts during chat (favorite foods, drinks, appetite pattern) are valid sources for the form and should be merged with record-derived facts, while still avoiding unsupported guesses.

## Workflow
1. Locate the patient folder with `search_files(target='files')`
2. Inspect the target PDF form first
   - Extract plain page text with PyMuPDF to understand sections
   - Enumerate widgets/fields with PyMuPDF to discover exact field names
3. Identify likely source records in the patient folder
   - Prefer recent PCP / specialist visit PDFs, med list DOCX, facesheets, and MAR/doctor-order files
   - Avoid broad `rglob()` recursion over OneDrive if hydration issues appear
4. Extract only what you can support from source records
   - Use `python-docx` for `.docx`
   - Use PyMuPDF for text-based PDFs
5. Fill only high-confidence items
   - Leave uncertain fields blank instead of guessing
   - For derived notes, explicitly label uncertainty in the value (e.g. “not confirmed in reviewed records”)
6. Save the filled PDF as a new file in the patient folder
7. Re-open the saved PDF and print non-empty widget values to verify

## Inspect a PDF form

```bash
python3 - <<'PY'
import fitz
path = '/absolute/path/to/form.pdf'
doc = fitz.open(path)
print('PAGES', doc.page_count)
for i, page in enumerate(doc):
    print('PAGE', i + 1)
    count = 0
    for w in page.widgets():
        count += 1
        print(' widget', count, 'field_name=', w.field_name, 'type=', w.field_type, 'value=', w.field_value)
    print('COUNT', count)
PY
```

## Extract from source files

### DOCX
```bash
python3 - <<'PY'
from docx import Document
path = '/absolute/path/to/source.docx'
doc = Document(path)
text = '\n'.join(p.text for p in doc.paragraphs if p.text.strip())
print(text[:12000])
PY
```

### PDF
```bash
python3 - <<'PY'
import fitz
path = '/absolute/path/to/source.pdf'
doc = fitz.open(path)
text = '\n'.join(page.get_text('text') for page in doc)
print(text[:12000])
PY
```

## Fill fields with PyMuPDF

```bash
python3 - <<'PY'
import fitz
from pathlib import Path
import shutil

src = Path('/absolute/path/to/form.pdf')
out = Path('/absolute/path/to/filled-form.pdf')
shutil.copy2(src, out)
doc = fitz.open(out)

def set_text(page, name, value, fontsize=9):
    for w in page.widgets():
        if w.field_name == name:
            w.field_value = value
            try:
                w.text_fontsize = fontsize
            except Exception:
                pass
            w.update()

def set_check(page, name):
    for w in page.widgets():
        if w.field_name == name:
            try:
                w.field_value = w.on_state()
            except Exception:
                w.field_value = True
            w.update()

p1 = doc[0]
set_text(p1, 'Why has the doctor referred you to see a dietitian', 'Chronic abdominal pain / gastritis / GERD; dietitian evaluation requested.', 8)
set_check(p1, 'stomach problems')

# ... additional pages/fields ...

doc.saveIncr()
print(out)
PY
```

## Verify filled values

```bash
python3 - <<'PY'
import fitz
path = '/absolute/path/to/filled-form.pdf'
doc = fitz.open(path)
for pno in range(doc.page_count):
    print('PAGE', pno + 1)
    for w in doc[pno].widgets():
        if w.field_value not in ('', None, 'Off', False, 'No'):
            print(w.field_name, '=>', w.field_value)
PY
```

## Example: nutrition screening form
Useful source files included:
- a current medication list DOCX
- recent PCP note PDFs
- GI / psych / specialist PDFs if they open locally
- caregiver-notes PDFs/DOCX or combined monthly packets when they are locally readable

High-confidence fields that were fillable from records:
- reason for referral
- weight / recent weight trend note
- select medical-history checkboxes
- surgery note if explicitly mentioned
- food allergy note only if documented
- alcohol-use section if documented
- medication table on the final page

Fields that often require caregiver/user supplementation rather than chart mining alone:
- favorite foods, snacks, drinks
- breakfast pattern / best appetite time of day
- low evening appetite or skipped dinner
- meal frequency / snack frequency
- coffee or tea use
- who prepares meals / does food shopping in a residential setting
- bowel pattern notes such as "bowel movement every 2 days"

Practical rule for this form type:
- Use records for medical history, diagnoses, weight trend, allergies, and medication rows
- Use caregiver-note evidence or explicit user-provided facts for daily eating habits/preferences
- When the user gives a concrete lifestyle fact in chat (for example: likes Panda Express, eggs, Chex Mix, sugar-free drinks; appetite best in morning; no coffee/tea; bowel movement every 2 days), write it directly into the matching narrative fields and related frequency checkboxes if the mapping is clear
- If a checkbox frequency is only partially supported, prefer adding a narrative note instead of overcommitting the checkbox

## Pitfalls
- Some PDFs in OneDrive fail to open with PyMuPDF because they are cloud placeholders; skip or hydrate them first
- Broad recursive scans over OneDrive may fail with `Resource deadlock avoided`
- Widget field names can be messy (`undefined`, duplicated radio groups, typo-ridden names)
- Checkbox/radio groups may share the same field name; select the correct widget instance when needed
- Do not overfill narrative fields from inference; leave blank when records do not support an answer
- Large medication lists may exceed the visible rows in the PDF; prioritize the most relevant/current meds and note any truncation to the user

## Verification checklist
- Confirm the output PDF exists
- Re-open it and print populated widget values
- Tell the user which sections were filled and which were left blank due to uncertainty
- Save the completed PDF into the patient folder, not just a cache/tmp path
