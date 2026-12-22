# Auditing & Filling Existing PDF Forms

*Workflow adapted from [anthropics/skills/skills/pdf/FORMS.md](https://github.com/anthropics/skills/tree/main/skills/pdf) under the Apache License 2.0 (see `../LICENSE-APACHE.txt`).*

Always inspect an existing PDF **before** writing fill code:

## Step 1: Detect Whether the PDF Has Fillable AcroForm Fields

```python
from pypdf import PdfReader

reader = PdfReader("input.pdf")
fields = reader.get_fields() or {}
print(f"Pages: {len(reader.pages)}, Fillable fields: {len(fields)}")
for name, field in fields.items():
    print(f"  {name}: type={field.get('/FT')} value={field.get('/V')}")
```

- **If `len(fields) > 0`** → follow **Path A (Fillable AcroForm)**.
- **If `len(fields) == 0`** → follow **Path B (Flat / Non-Fillable PDF)**.

---

## Path A: Fillable AcroForm PDFs

1. **Extract field metadata** (name, `/FT` type: `/Tx` text, `/Btn` checkbox/radio, `/Ch` choice/dropdown, `/Sig` signature; page number; `/Rect`; export values `/_States_` for checkboxes and radios).
2. **Render the empty PDF to images** and visually confirm what each field name maps to (many legacy PDFs have cryptic IDs like `Text12` or `Checkbox7`).
3. **Fill values cleanly** with `pypdf` (`writer.update_page_form_field_values(page, values, auto_regenerate=False)` or setting `NeedAppearances`) or `@cantoo/pdf-lib` (handles font embedding and appearance stream regeneration cleanly across Chrome/Preview/Acrobat).
4. **Verify exact export values** for checkboxes (often `/Yes` or `/On`, not always `"true"`) and radio groups.
5. **Render filled output to PNG** and inspect every page visually to confirm values are visible, unclipped, aligned, and show umlauts properly.

---

## Path B: Non-Fillable / Flat or Scanned PDFs

1. **Try structure-based coordinate extraction first** (preferred when selectable text exists):
   - Use `pdfplumber` to extract text labels (`x0, top, x1, bottom`), horizontal lines (row boundaries), and small square rectangles (checkboxes).
   - Calculate entry bounding boxes carefully from label end (`label.x1 + gap`) to next label or row line.
2. **Fall back to visual estimation with zoom refinement** (for scanned/image-only PDFs or missed circular checkboxes):
   - Render each page to PNG.
   - Crop zoomed regions around field clusters (ImageMagick `magick` or Python `Pillow`) to pinpoint exact pixel boundaries.
   - Convert crop-relative coords back to full image coords, then scale to PDF points (`pdf_x = img_x * (pdf_w / img_w)`).
3. **Validate bounding boxes before rendering** — check for:
   - Intersecting/overlapping boxes
   - Boxes shorter than the text height (`font_size * 1.35`)
   - Consistent single coordinate system (note: `pdfplumber`/images use `y=0` at top; `pypdf`/`reportlab` use `y=0` at bottom!)
4. **Stamp text / checkmark overlay** cleanly (`reportlab` overlay merged onto the original page via `pypdf` `page.merge_page(...)`, or `@cantoo/pdf-lib` directly) — or convert the flat PDF into a truly **fillable** AcroForm by overlaying real widgets at those exact boxes.
5. **Render & visually verify** every page of the output PDF. Adjust offsets if any text floats above lines or overlaps labels.
