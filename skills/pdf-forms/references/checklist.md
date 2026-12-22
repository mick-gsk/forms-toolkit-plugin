# PDF Form Quality & Delivery Checklist

Use this checklist before handing off any newly created or modified PDF form.

## Layout & Print Readiness
- [ ] Correct page size (`A4` = `595.28 × 841.89 pt` for DE/EU, `Letter` = `612 × 792 pt` only if requested).
- [ ] Safe printer margins (`>= 40 pt` left/right, `>= 42 pt` top/bottom).
- [ ] Consistent alignment grid and gutters; zero overlapping labels, lines, or boxes.
- [ ] Clear hierarchy: document title, numbered section bars, visible labels above/beside every field, muted helper text.
- [ ] Running header/footer on multi-page forms (`Seite X von Y`, title, version/date `Stand: YYYY-MM`).
- [ ] No orphan section headers at the bottom of a page.
- [ ] Prints cleanly in grayscale (no reliance on color alone to identify fields or required markers).

## Field Design & Usability
- [ ] Every field is a real interactive AcroForm widget (unless explicitly print-only).
- [ ] Single-line text fields `>= 20 pt` high; multiline `>= 54 pt` high with multiline flag enabled; checkboxes `11–13 pt`.
- [ ] Comfortable padding and legible font size (`9.5–10.5 pt` input text, `7.5–8.5 pt` labels).
- [ ] Logical field grouping and order (easiest/identifying info first, sensitive/signature block last).
- [ ] Required fields marked visually (`*`) with one clear legend (`* Pflichtfeld`) at the top.
- [ ] Optional consent/marketing checkboxes are **never** pre-checked.
- [ ] Signature block includes enough room (`38–48 pt` height) plus `Ort, Datum`.
- [ ] Avoided XFA and Acrobat-only JavaScript (poor support in browser/mobile viewers).

## Metadata, Accessibility & Encoding
- [ ] Unique, semantic field names (e.g., `applicant.last_name`).
- [ ] Tooltip (`/TU`) set on every field for screen readers and hover hints.
- [ ] Tab order (`/Tabs /R`) set on every page so keyboard Tab moves left-to-right, top-to-bottom.
- [ ] Document metadata set: `Title`, `Author`, `Subject`, and catalog `/Lang` (e.g., `de-DE`).
- [ ] German umlauts (`äöüÄÖÜß`), `€`, and typographic quotes render cleanly in both static labels and filled values.

## Verification Evidence
- [ ] Empty PDF rendered to PNG (150 DPI) and visually inspected page by page.
- [ ] Temporary test-filled PDF (realistic long values + umlauts + checked boxes) rendered to PNG and visually inspected.
- [ ] Field list verified programmatically (no missing, duplicate, or zero-size fields).
- [ ] Temporary test files deleted before delivery.
