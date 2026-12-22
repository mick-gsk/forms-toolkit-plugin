---
name: pdf-forms
description: Design, build, fill, and audit professional fillable PDF forms (AcroForm) with crisp print-ready layout (DIN A4/Letter), clean field geometry, UTF-8/German character support, accessibility tooltips, tab order, and visual verification. Use whenever creating, editing, converting, filling, or reviewing interactive PDF forms, intake sheets, contracts, checklists, or printable questionnaires.
---

# Professional PDF Forms (AcroForm)

Create, fill, and verify **interactive, print-ready PDF forms** that look designed by a graphic designer and work reliably in Adobe Acrobat, Chrome/Edge PDF viewers, macOS Preview, and Firefox.

## Core Principles

1. **Real AcroForm fields, never fake underlines alone** — unless the user explicitly asks for a print-only/handwritten form, build interactive PDF fields (`text`, `multiline`, `checkbox`, `radio_group`, `choice`/dropdown, `signature`) with clean borders, subtle fill tint, and matching print fallback lines.
2. **Design first, coordinates second** — define a page grid, margins, section hierarchy, typography, and field heights *before* placing a single widget.
3. **Never ship without visual QA** — always render **both** the **empty** PDF and a **test-filled** copy (including German umlauts `äöüÄÖÜß €`, long strings, and checked boxes) to PNG images and inspect every page visually.
4. **Separate filling from creating** — for existing PDFs (fillable or flat/scanned), read [references/existing-forms.md](./references/existing-forms.md). Before finalizing any form, run through [references/checklist.md](./references/checklist.md).

## Workflow 1: Check Available Tools First

Inspect what is already installed in the current environment before writing code or installing packages:

- **Python**: check `reportlab` (creating AcroForm PDFs with custom layout), `pypdf` (post-processing, tab order, `/TU` tooltips, reading/filling AcroForms, flattening), `pdfplumber` (coordinate/structure extraction), `pypdfium2` or `pdf2image` + Poppler (rendering pages to PNG for visual QA), `weasyprint` (HTML/CSS print-only layouts — note: WeasyPrint does **not** natively create full interactive AcroForm controls on its own; overlay AcroForms via `pypdf` or use `reportlab` directly for fillable PDFs).
- **Node / TypeScript**: check `@cantoo/pdf-lib` (actively maintained fork of `pdf-lib`, MIT — strong for creating & modifying AcroForms cleanly in TS/JS, embedding Unicode TTF fonts via `@pdf-lib/fontkit`).
- **System tools**: LibreOffice (`soffice --headless --convert-to pdf`) or `pdftoppm` / `magick` if available.

Honor existing workspace dependencies; never add a duplicate PDF library when one is already installed.

## Workflow 2: Choose the Right Creation Architecture

| Scenario | Recommended Stack | Why |
| :--- | :--- | :--- |
| Pixel-exact fillable business form (intake, contract, application, DIN A4) | **Python `reportlab`** (`canvas.acroForm`) + **`pypdf`** (tab order `/Tabs /R`, `/TU` tooltips, metadata) | Deterministic point-exact layout + native interactive text/checkbox/radio/choice widgets. |
| Fillable PDF generated in browser or Node/TS app | **`@cantoo/pdf-lib`** (+ `@pdf-lib/fontkit` for UTF-8/umlauts) | MIT, maintained, embeds fonts, builds AcroForm fields, runs in Node & browser. |
| Rich editorial/marketing layout + fillable overlay | **HTML/CSS → PDF** (Playwright/Chromium print or WeasyPrint) + **`reportlab`/`pypdf` or `@cantoo/pdf-lib` AcroForm overlay** | Combines modern CSS typography/grid with real interactive fields. |
| Existing static PDF needs to be made fillable | Extract label/line coordinates (`pdfplumber` / structure) + overlay AcroForms via **`pypdf`** / **`@cantoo/pdf-lib`** | Preserves the original vector artwork while adding usable fields. |
| Print-only form (no screen filling needed) | **HTML/CSS → PDF** (exact `@page { size: A4; margin: ... }`) | Fast, sharp typography, print-exact tables and checkboxes. |

## Layout & Typography Standards (DIN A4 Default for DE/EU)

Use **DIN A4** (`210 × 297 mm` = **`595.28 × 841.89 pt`**) for DACH/EU forms; use US Letter (`612 × 792 pt`) only when requested.

- **Margins**: `40–48 pt` (`~14–17 mm`) left/right, `42–50 pt` top/bottom (safe for office printers). Reserve extra header/footer clearance when using running titles, page numbers (`Seite 1 von 2`), or document IDs/versions (`Stand: YYYY-MM`, `Formular-Nr.`).
- **Grid**: 12-column or consistent 2-/3-column field grid with `10–14 pt` horizontal gutters and `14–18 pt` vertical spacing between rows. Single-column for complex or free-text fields; 2–3 columns only for closely related pairs (e.g., `PLZ` + `Ort`, `Vorname` + `Nachname`).
- **Hierarchy (max 2 font weights + 1 accent color)**:
  - Document title: `16–20 pt` bold
  - Section headers: `10–11 pt` bold (subtle tinted header band or crisp bottom rule + numbering `1. Angaben zur Person`)
  - Field labels: `7.5–8.5 pt` semibold/medium, **always visible above or beside the field** (never rely on placeholder/default value as label!)
  - Help text / hints: `6.5–7.5 pt` muted gray (`#5A6472`)
  - Footer/legal/privacy notice: `6.5–7.5 pt` muted gray
- **Field geometry (minimum sizes for comfortable typing & printing)**:
  - Single-line text field: height `20–24 pt`, font `9.5–10.5 pt`, left padding inside box, vertically centered
  - Multiline textarea: height `>= 54–72 pt` (`multiline` flag set, top-aligned)
  - Checkbox: `11–13 pt` square, aligned to label baseline, crisp `0.6–0.8 pt` border
  - Radio button: `11–12 pt`, grouped with unique group name and distinct export values
  - Dropdown / choice field: height `20–24 pt`, include an empty/placeholder default option (`— Bitte wählen —`) only if clearly handled
  - Signature block: height `38–48 pt` with baseline rule, `Ort, Datum` beside it (`Unterschrift` label underneath)
- **Visual field style**: subtle cool/neutral fill (`#F6F8FB` or `#F2F5F9` — prints faintly without wasting toner, clearly signals editable fields on screen) + crisp border (`#B8C2CC`, `0.6 pt`) + focused/accent color reserved for section bars or required markers (`*`).

## AcroForm Engineering & Accessibility Rules

1. **Unique, semantic field names** — ASCII snake_case or dotted hierarchy (`applicant.first_name`, `applicant.postal_code`, `consent.gdpr`). Never duplicate a field name unless both widgets are intentionally synchronized mirrors.
2. **Tooltips (`/TU` attribute) on every field** — screen readers and hover hints read `/TU` as the accessible label (e.g., `Vorname (Pflichtfeld)`).
3. **Tab order (`/Tabs /R` on every page dict)** — ensures logical row-by-row keyboard navigation left-to-right, top-to-bottom. Verify with `pypdf` or Acrobat.
4. **German & Unicode characters (`äöüÄÖÜß € – „“`)** — standard PDF Helvetica/Times use WinAnsiEncoding (supports basic German umlauts, **not** arbitrary Unicode or always `€` cleanly depending on viewer). Embed a clean Unicode TTF font (e.g. Inter, Source Sans 3, Noto Sans, Liberation Sans) in the layout *and* set explicit appearance streams / font resources for filled text. Set `/NeedAppearances true` only as a viewer fallback — generating real appearance streams is more reliable across macOS Preview, Chrome, and Acrobat.
5. **Required fields & privacy** — mark required fields visually with `*` **and** explain `* Pflichtfeld` once at the top. Set the AcroForm `Ff` required flag selectively (some viewers aggressively highlight before submit; validate compatibility). Put GDPR/privacy reference and retention/contact info near the submit/signature section — never pre-check optional consent boxes.
6. **Clean document metadata** — always set `Title`, `Author`, `Subject`, `Lang` (e.g. `de-DE` in the catalog `/Lang`), and version/date in the footer.

## Minimal Implementation Patterns

### Python (`reportlab` + `pypdf` post-pass)

```python
from reportlab.pdfgen import canvas
from reportlab.lib.pagesizes import A4
from reportlab.lib import colors

PAGE_W, PAGE_H = A4  # 595.28, 841.89 pt
c = canvas.Canvas("formular.pdf", pagesize=A4)
c.setTitle("Beispielformular")
form = c.acroForm

# Label (always visible above field)
c.setFont("Helvetica-Bold", 8)
c.setFillColor(colors.HexColor("#1F2937"))
c.drawString(42, 748, "Vor- und Nachname *")

# Interactive text field
form.textfield(
    name="applicant.full_name",
    tooltip="Vor- und Nachname (Pflichtfeld)",
    x=42, y=722, width=250, height=22,
    borderStyle="solid", borderWidth=0.6,
    borderColor=colors.HexColor("#B8C2CC"),
    fillColor=colors.HexColor("#F6F8FB"),
    textColor=colors.HexColor("#111827"),
    fontSize=10, fontName="Helvetica",
    forceBorder=True,
)

# Interactive checkbox
form.checkbox(
    name="consent.privacy",
    tooltip="Datenschutzhinweis gelesen und akzeptiert (Pflichtfeld)",
    x=42, y=688, size=12,
    buttonStyle="check",
    borderColor=colors.HexColor("#64748B"),
    fillColor=colors.white,
    textColor=colors.HexColor("#0F172A"),
    forceBorder=True,
)
c.setFont("Helvetica", 8.5)
c.drawString(60, 690, "Ich habe die Datenschutzhinweise zur Kenntnis genommen. *")
c.save()
```

Then run a short `pypdf` post-pass to set `/Tabs /R` on every page and `/Lang (de-DE)` on the catalog (and set `/NeedAppearances` if filling externally).

### Node / TypeScript (`@cantoo/pdf-lib`)

```ts
import { PDFDocument, rgb } from "@cantoo/pdf-lib";
import fs from "node:fs";

const pdfDoc = await PDFDocument.create();
pdfDoc.setTitle("Beispielformular");
pdfDoc.setLanguage("de-DE");
const page = pdfDoc.addPage([595.28, 841.89]); // DIN A4
const form = pdfDoc.getForm();

const nameField = form.createTextField("applicant.full_name");
nameField.addToPage(page, {
  x: 42, y: 722, width: 250, height: 22,
  borderWidth: 0.6,
  borderColor: rgb(0.72, 0.76, 0.8),
  backgroundColor: rgb(0.965, 0.973, 0.984),
});
nameField.enableRequired();

const consentBox = form.createCheckBox("consent.privacy");
consentBox.addToPage(page, { x: 42, y: 688, width: 12, height: 12 });

fs.writeFileSync("formular.pdf", await pdfDoc.save());
```

*(For full UTF-8/custom fonts with `@cantoo/pdf-lib`, register `@pdf-lib/fontkit`, embed a TTF font, and call `form.updateFieldAppearances(font)`.)*

## Mandatory Verification Before Delivery

1. **Structural check**: re-open the generated PDF with `pypdf` (or `@cantoo/pdf-lib`) and verify: page count, A4 dimensions, unique field names, non-empty `/TU` tooltips, `/Tabs /R`, and `/Lang`.
2. **Test-fill copy**: programmatically fill *every* field in a temporary copy using realistic edge cases (German umlauts `Jürgen Müller-Größ`, `Straße 12a`, `€ 1.250,00`, multiline text, checked boxes).
3. **Visual render check**: render **both** the empty PDF and the test-filled PDF to PNG (150 DPI) and inspect every page visually for clipping, overlapping labels/borders, cramped padding, orphaned headings, uneven columns, broken umlauts, and print legibility.
4. **Clean up**: remove temporary test-filled copies and rendered PNGs from the deliverable folder (unless requested).

## Limitations

- Do not claim formal legal/DIN/PDF-UA-1 certification without dedicated validation (e.g., veraPDF / PAC 2024 / expert review).
- Interactive JavaScript actions and XFA forms are intentionally avoided — they fail silently in most browser PDF viewers and mobile apps.
- Verify rendered appearance in at least one viewer when using custom fonts, dropdowns, or digital signature fields.
