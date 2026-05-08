---
name: raster-edit-scanned-pdf
description: Edit scanned or flattened PDFs by rasterizing pages, painting over old content, overlaying replacement text, and reassembling a clean PDF when form fields or text-layer edits are unreliable.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [PDF, OCR, scanned-documents, editing, pytesseract, pymupdf, pillow]
    related_skills: [ocr-and-documents, nano-pdf]
---

# Raster-edit scanned or flattened PDFs

Use this when:
- the PDF is not an editable AcroForm (or has only a few useless widgets)
- text search / redaction on the PDF layer is unreliable
- you need to remove names, vehicles, dates, signatures, or labels from a prior filled PDF
- `nano-pdf` is the wrong tool because the document is effectively image-based

This workflow worked well for insurance application pages that were embedded as flattened pages inside another PDF.

## Core approach

1. Extract or isolate the relevant pages first.
2. Render each page to a high-resolution image with PyMuPDF.
3. Use Tesseract OCR to locate/verify the content that needs changing.
4. Paint white rectangles over old content with Pillow.
5. Draw replacement text in the cleaned area.
6. Reassemble the edited page images into a new PDF.
7. Re-run OCR on the output to verify removals/additions.

## Prerequisites

Inside the project venv:

```bash
source venv/bin/activate
python -m pip install pymupdf pillow
```

System tools that help:

```bash
which tesseract
```

## Step 1: inspect whether the PDF is actually editable

Check for widgets first:

```python
import fitz

doc = fitz.open("file.pdf")
for pno in range(len(doc)):
    widgets = list(doc[pno].widgets() or [])
    print("PAGE", pno + 1, "widgets", len(widgets))
    for w in widgets[:20]:
        print(w.field_name, w.field_type_string, w.field_value)
```

If there are no useful widgets, switch to raster editing.

## Step 2: extract pages if the source PDF contains extra wrapper pages

```python
import fitz
src = fitz.open("source.pdf")
out = fitz.open()
out.insert_pdf(src, from_page=9, to_page=12)
out.save("extracted.pdf")
```

Useful when a quote package contains a completed application embedded on later pages.

## Step 3: render pages to images

```python
import fitz, os
pdf = "extracted.pdf"
outdir = "work_pages"
os.makedirs(outdir, exist_ok=True)
doc = fitz.open(pdf)
scale = 3.0  # high enough for OCR + clean redraw
for i, page in enumerate(doc):
    pix = page.get_pixmap(matrix=fitz.Matrix(scale, scale), alpha=False)
    pix.save(f"{outdir}/page_{i+1}.png")
```

## Step 4: OCR to find what to remove or verify

Quick OCR dump:

```bash
tesseract work_pages/page_2.png stdout --psm 6
```

TSV with coordinates:

```bash
tesseract work_pages/page_2.png stdout --psm 6 tsv > /tmp/page2.tsv
```

Then inspect rows containing target words (names, VINs, dates, etc.).

## Step 5: edit page images with Pillow

```python
from PIL import Image, ImageDraw, ImageFont

img = Image.open("work_pages/page_2.png").convert("RGB")
d = ImageDraw.Draw(img)
font = ImageFont.truetype("/System/Library/Fonts/Supplemental/Arial.ttf", 24)
scale = 3.0

# Remove an unwanted row
for rect in [
    (38,84,520,99),
    (55,226,165,238),
    (20,418,560,442),
]:
    d.rectangle([v * scale for v in rect], fill="white")

# Add replacement text
# d.text((x * scale, y * scale), "New text", fill="black", font=font)

img.save("work_pages/page_2_edited.jpg", quality=95)
```

Important: coordinates are in PDF points before scaling. Multiply by the render scale when editing the rasterized page.

## Step 6: rebuild the PDF

```python
from PIL import Image

pages = [
    Image.open("work_pages/page_1_edited.jpg").convert("RGB"),
    Image.open("work_pages/page_2_edited.jpg").convert("RGB"),
    Image.open("work_pages/page_3_edited.jpg").convert("RGB"),
    Image.open("work_pages/page_4_edited.jpg").convert("RGB"),
]
pages[0].save("final.pdf", save_all=True, append_images=pages[1:], resolution=216.0)
```

## Step 7: verify by OCR

Always OCR the final pages again:

```bash
tesseract final_page_2.png stdout --psm 6
```

Check for:
- removed names no longer present
- removed vehicles/VINs no longer present
- replacement contact info present
- draft labels/signatures/dates no longer present

## When direct PDF-layer edits fail

A common failure mode is drawing white boxes in PyMuPDF and still seeing old text in OCR because the original flattened page is image-based or OCR still reads the underlying raster. In that case:
- stop trying text-layer search/redaction
- render to images and edit the pixels directly
- rebuild a fresh PDF from the edited images

## Pitfalls

- `page.widgets()` may show almost nothing even when the PDF looks filled out.
- `search_for()` can fail on OCR-like text or wrapper PDFs.
- White rectangle overlays in PDF space may not truly remove underlying image content for OCR purposes.
- Tesseract may distort dates during verification; use it as a sanity check, not perfect truth.
- macOS font availability varies. Try:
  - `/System/Library/Fonts/Supplemental/Arial.ttf`
  - `/System/Library/Fonts/Supplemental/Helvetica.ttc`
- If Pillow is missing in the venv, install it before raster editing.

## Good use cases

- removing an old driver from a commercial auto application
- deleting an outdated vehicle row and keeping another one
- removing old signature/date content from a prior-year form
- filling contact information from prior records
- removing visible DRAFT callouts from a provisional PDF
