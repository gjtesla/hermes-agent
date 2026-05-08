---
name: sign-pdf-from-gmail-attachment
description: Find a Gmail attachment, download the PDF, locate signature/date areas with OCR or vector inspection, and stamp a stored signature image plus dates/checkmarks into the PDF.
version: 1.0.0
author: Hermes
license: MIT
metadata:
  hermes:
    tags: [PDF, Gmail, Signature, OCR, ReportLab, pypdf]
---

# Sign PDF from Gmail attachment

Use this when the user wants you to sign a PDF that arrived by email and return the signed file.

This workflow is especially useful for quote packets, insurance forms, and application bundles where:
- the email contains a PDF attachment
- the PDF is not an AcroForm (no fillable fields)
- some pages are text/vector-based and others are image-heavy
- you need to place an existing handwritten signature image, dates, and checkmarks

## When to use this instead of simpler tools

- Do **not** assume `nano-pdf` is enough. It is for text edits, not reliable signature stamping.
- If `pypdf.PdfReader(...).get_fields()` returns no fields, treat the PDF as a visual overlay task.
- If `pdftotext` or normal PDF text extraction is sparse/empty on key pages, use OCR or geometry inspection.

## Prerequisites

- Gmail access via the Google Workspace skill or direct Gmail API token
- A signature image already on disk, ideally transparent PNG
- Python packages available or installable:
  - `PyMuPDF` (`fitz`) for rendering/inspection
  - `pypdf`
  - `reportlab`
- On macOS, the built-in Vision framework via Swift is a strong fallback OCR method

## High-level workflow

1. Find the target email and attachment.
2. Download the PDF attachment to `/tmp`.
3. Inspect whether the PDF has fillable fields.
4. Render pages to PNG for review/analysis.
5. Use OCR and/or vector geometry inspection to locate signature/date/checkbox regions.
6. Build overlay pages with `reportlab`.
7. Merge overlays into the source PDF with `pypdf`.
8. Re-render signed pages and verify the expected date/checkmarks/signature are present.
9. Return the signed PDF to the user.

## Step 1: Find and download the attachment

If the message ID is already known, download the attachment directly with the Gmail API. Otherwise search first.

Preferred direct-Gmail pattern:

```python
from pathlib import Path
from google.oauth2.credentials import Credentials
from google.auth.transport.requests import Request
from googleapiclient.discovery import build
import base64

home = Path('/path/to/account-home')
message_id = 'MESSAGE_ID'
outdir = Path('/tmp/target_attachment')
outdir.mkdir(parents=True, exist_ok=True)

scopes = [
    'https://www.googleapis.com/auth/gmail.readonly',
    'https://www.googleapis.com/auth/gmail.modify',
]
creds = Credentials.from_authorized_user_file(str(home/'google_token.json'), scopes)
if creds.expired and creds.refresh_token:
    creds.refresh(Request())
service = build('gmail', 'v1', credentials=creds)
msg = service.users().messages().get(userId='me', id=message_id, format='full').execute()

attachments = []

def walk(parts):
    for p in parts or []:
        filename = p.get('filename')
        body = p.get('body', {})
        if filename and body.get('attachmentId'):
            att = service.users().messages().attachments().get(
                userId='me', messageId=message_id, id=body['attachmentId']
            ).execute()
            raw = base64.urlsafe_b64decode(att['data'].encode('utf-8'))
            path = outdir / filename
            path.write_bytes(raw)
            attachments.append(path)
        walk(p.get('parts', []))

walk(msg.get('payload', {}).get('parts', []))
print(attachments)
```

Important findings:
- Quote emails often include both a real PDF and inline junk like `image001.jpg`.
- The first useful artifact is usually the PDF packet, not the inline image.

## Step 2: Check whether the PDF is fillable

```python
from pypdf import PdfReader
r = PdfReader(pdf_path)
print('pages', len(r.pages))
fields = r.get_fields()
print('fields', 0 if not fields else len(fields))
```

Rule:
- If `fields` is empty, do not waste time trying form-fill code. Switch to overlay-based signing.

## Step 3: Extract what normal text extraction can give you

```python
from pypdf import PdfReader
r = PdfReader(pdf_path)
for idx, page in enumerate(r.pages, start=1):
    txt = page.extract_text() or ''
    print('PAGE', idx, txt[:2000])
```

This often reveals:
- summary pages
- bind/authorization pages
- final signature blocks

## Step 4: Render pages to images for inspection

Install PyMuPDF if needed:

```bash
python3 -m pip install --user PyMuPDF
```

Render the likely pages:

```python
import fitz
from pathlib import Path

pdf = Path('/tmp/file.pdf')
out = Path('/tmp/pdf_pages')
out.mkdir(exist_ok=True)
doc = fitz.open(pdf)
for i in range(len(doc)):
    page = doc.load_page(i)
    pix = page.get_pixmap(matrix=fitz.Matrix(2.5, 2.5), alpha=False)
    pix.save(out / f'page_{i+1}.png')
```

## Step 5: Locate signature, checkbox, and date positions

### A. If the user provides a screenshot with highlights/markup, treat that as authoritative

If the user sends a phone screenshot or marked-up image showing where the signature/checkmark should go, prefer the user's visual markup over your first inferred placement.

Practical workflow:

1. OCR the screenshot itself with macOS Vision (Swift) to recover nearby labels such as `Applicant's Signature`, `Date`, or payment/bind options.
2. Detect obvious highlight/markup regions by color or by cropping around the user-marked area.
3. Map the highlighted area to the corresponding PDF page section using nearby OCR text, not just the first available signature/date line from the raw PDF.
4. If you already produced a draft and the user says the signature is on the wrong line, rebuild from the original PDF or a clean prior version and move only the requested marks.

Important finding:
- A user screenshot can disambiguate multiple possible signature lines on the same page. In practice, a highlighted screenshot was needed to move a signature from a generic inferred line to the correct `Applicant's Signature` line.

### B. Best OCR fallback on macOS: Swift + Vision

Tesseract may return nothing on clean vector pages. If that happens on macOS, use Vision OCR from Swift.

```swift
import Foundation
import Vision
import AppKit

let path = "/tmp/page_16.png"
let url = URL(fileURLWithPath: path)
let image = NSImage(contentsOf: url)!
var rect = NSRect(origin: .zero, size: image.size)
let cgImage = image.cgImage(forProposedRect: &rect, context: nil, hints: nil)!
let req = VNRecognizeTextRequest()
req.recognitionLevel = .accurate
req.usesLanguageCorrection = true
let handler = VNImageRequestHandler(cgImage: cgImage, options: [:])
try! handler.perform([req])
for o in req.results ?? [] {
    if let c = o.topCandidates(1).first {
        print(c.string, o.boundingBox)
    }
}
```

Practical findings:
- Vision OCR can read pages where `tesseract` and `pypdf` appear empty.
- The returned bounding boxes are normalized with origin at bottom-left, which maps nicely to PDF coordinates.

### B. Use vector geometry inspection for boxes/lines

When OCR finds labels like `Signature`, `Date`, or `Applicant's Signature`, use `fitz` drawing inspection to find nearby lines and boxes.

Helpful patterns:

```python
import fitz
page = fitz.open(pdf).load_page(page_index)
for d in page.get_drawings():
    rect = d.get('rect')
    if rect and 6 <= rect.width <= 20 and 6 <= rect.height <= 20:
        print('small rect', rect, d['type'])
```

and for signature/date lines:

```python
for d in page.get_drawings():
    for item in d.get('items', []):
        if item[0] == 'l':
            p1, p2 = item[1], item[2]
            if abs(p1.y - p2.y) < 1 and abs(p1.x - p2.x) > 100:
                print('line', p1, p2)
```

Important findings:
- Small stroke rectangles around 12×12 points often correspond to checkboxes.
- Long horizontal lines near OCR-located `Signature` and `Date` labels are the actual fill targets.
- Some pages are mostly vector graphics; OCR may see labels but not the lines, while geometry inspection sees the lines but not labels. Use both.

## Step 6: Build a visual overlay and merge it

Use a transparent PNG signature plus text dates/checkmarks.

```python
from pathlib import Path
from pypdf import PdfReader, PdfWriter
from reportlab.pdfgen import canvas
from reportlab.lib.utils import ImageReader
from reportlab.lib.colors import black

src = Path('/tmp/source.pdf')
out = Path('/tmp/source_SIGNED.pdf')
sig = Path('/path/to/signature.png')
date_text = '05/04/2026'

reader = PdfReader(str(src))
writer = PdfWriter()
sig_img = ImageReader(str(sig))

def make_overlay(page_width, page_height, actions):
    tmp = Path('/tmp/overlay_temp.pdf')
    c = canvas.Canvas(str(tmp), pagesize=(page_width, page_height))
    c.setStrokeColor(black)
    c.setFillColor(black)
    for act in actions:
        if act['kind'] == 'signature':
            c.drawImage(sig_img, act['x'], act['y'], width=act['w'], height=act['h'], mask='auto', preserveAspectRatio=True)
        elif act['kind'] == 'date':
            c.setFont('Helvetica', act.get('size', 11))
            c.drawString(act['x'], act['y'], act['text'])
        elif act['kind'] == 'xbox':
            x, y, w, h = act['x'], act['y'], act['w'], act['h']
            pad = act.get('pad', 2)
            c.setLineWidth(act.get('lw', 1.5))
            c.line(x+pad, y+pad, x+w-pad, y+h-pad)
            c.line(x+pad, y+h-pad, x+w-pad, y+pad)
    c.save()
    return PdfReader(str(tmp)).pages[0]

# page indexes are zero-based here
actions_by_page = {
    0: [
        {'kind': 'signature', 'x': 95, 'y': 100, 'w': 150, 'h': 40},
        {'kind': 'date', 'x': 430, 'y': 100, 'text': date_text},
    ]
}

for i, page in enumerate(reader.pages):
    if i in actions_by_page:
        overlay = make_overlay(float(page.mediabox.width), float(page.mediabox.height), actions_by_page[i])
        page.merge_page(overlay)
    writer.add_page(page)

with open(out, 'wb') as f:
    writer.write(f)
```

## Step 7: Verify after signing

Always re-render the modified pages and verify.

Useful verification methods:
- render signed pages back to PNG with PyMuPDF
- run Vision OCR again and confirm the date string appears
- confirm checkmarked text or nearby labels still appear

A practical quick check is to OCR the rendered signed pages and look for the inserted date.

## Real-world reusable findings from this workflow

- `pypdf.get_fields()` returning `0` is the key signal that the packet is not a real fillable form.
- `pdftotext` may be unavailable, and `tesseract` may produce empty output on vector-heavy pages.
- On macOS, Swift + Vision OCR is a highly effective fallback when standard OCR fails.
- `fitz.get_drawings()` is excellent for locating checkboxes and signature lines when OCR only finds labels.
- Use `reportlab` overlays plus `pypdf.merge_page()` for reliable signature stamping.
- Always verify the final signed PDF by re-rendering and OCRing the signed pages.
- Leave fields like payment method blank unless the user explicitly instructs otherwise.
- If the user sends back a screenshot with highlighted markup showing where the signature should go, treat that screenshot as ground truth over your inferred placement. OCR the screenshot, isolate the highlighted area, and remap the signature to the corresponding line/field in the original PDF.
- For mobile screenshots of PDF viewers, the highlighted target may be easier to identify from the screenshot crop than from the original page geometry alone. Use the screenshot to correct placement rather than trying to salvage the previous coordinates.

## Safety rules

- Only sign documents when the user clearly instructs you to sign on their behalf.
- Do not guess payment selections, financing options, coverage changes, financing answers, or bind/acceptance choices.
- If the user says only "sign this" or otherwise gives a minimal instruction, default to **signature-only** on clearly labeled signature lines unless they explicitly ask for dates, checkboxes, payment choices, or acceptance selections.
- If there are ambiguous business/legal choices, fill only what the user explicitly authorized.
- If multiple acceptance/decline boxes exist, verify the selected option from the user’s wording before marking it.
- If the user later changes scope (for example, "redo only sign highlighted"), regenerate a fresh output from the **original source PDF**, not from a previously modified signed copy, so earlier marks do not carry forward.

## Additional reusable findings

- This workflow also applies to PDFs the user uploads directly in chat; Gmail attachment retrieval is optional, not required.
- For insurance packets and similar bind documents, signature pages may be spread across multiple forms (UM/UIM, PIP, application, authorization, payment page). Extract the likely pages first, then decide which truly require only signatures versus signatures plus choices.
- When OCR/geometry show checkboxes near signature sections, do **not** assume they should be marked just because a signature is required on the same page.
- A safe default deliverable is often a second-pass "signatures-only" PDF when the user indicates only highlighted signature fields should be completed.

## Good deliverable pattern

Return:
- the signed PDF file
- a short summary of what you filled
- any intentionally left-blank sections
