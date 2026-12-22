# Forms Toolkit — Antigravity Plugin

Curated Agent Skills bundle for designing, building, validating, auditing, and filling **professional web forms** and **interactive PDF forms (AcroForm)**.

## What's Inside

| Skill | Focus | Upstream / License |
| :--- | :--- | :--- |
| **`better-accessibility`** | WCAG 2.2 AA accessibility & form mechanics (`autocomplete`, `inputmode`, `aria-invalid`, `aria-describedby`, `aria-disabled="true"` submit behavior, keyboard/focus, screen readers, motion/zoom) | Adapted from [`jakubkrehel/skills`](https://github.com/jakubkrehel/skills) via [`sickn33/agentic-awesome-skills`](https://github.com/sickn33/agentic-awesome-skills) — **MIT** |
| **`form-cro`** | Conversion-focused UX, friction audit (**Form Health & Friction Index 0–100**), field efficiency, copy & multi-step flow (*Submit states reconciled with `better-accessibility/forms.md`*) | Adapted from [`coreyhaines31/marketingskills`](https://github.com/coreyhaines31/marketingskills) via [`sickn33/agentic-awesome-skills`](https://github.com/sickn33/agentic-awesome-skills) — **MIT** |
| **`zod-validation-expert`** | TypeScript-first Zod validation schemas, `z.infer`, `safeParse`, cross-field refinements, React Hook Form (`@hookform/resolvers/zod`), and Next.js Server Actions | From [`sickn33/agentic-awesome-skills`](https://github.com/sickn33/agentic-awesome-skills) — **MIT** |
| **`shadcn`** | Official `shadcn/ui` component & form composition rules (`FieldGroup` + `Field`, `FieldSet` + `FieldLegend`, `InputGroup` + `InputGroupAddon`, `ToggleGroup`, `data-invalid` + `aria-invalid`) | Adapted from [`shadcn-ui/ui`](https://github.com/shadcn-ui/ui) via [`sickn33/agentic-awesome-skills`](https://github.com/sickn33/agentic-awesome-skills) — **MIT** |
| **`pdf-forms`** | Design, build, fill, and audit professional fillable AcroForm PDFs (DIN A4/Letter grid, typography, German/UTF-8 umlauts, `/TU` tooltips, `/Tabs /R` tab order, Python `reportlab`/`pypdf` & Node `@cantoo/pdf-lib`, visual PNG QA checklist) | Custom + [`references/existing-forms.md`](skills/pdf-forms/references/existing-forms.md) adapted from [`anthropics/skills`](https://github.com/anthropics/skills) — **Apache-2.0** |

## Key Reconciliation

`form-cro` originally suggested disabling the submit button while loading. In this bundle, it is reconciled with `better-accessibility/forms.md`:
- Keep submit **enabled** before validation; validate on submit and focus the first invalid field.
- While submitting, use `aria-disabled="true"` (instead of native `disabled`, which drops focus to `<body>`) alongside the original label and a spinner, and announce success via `role="status"`.

## Installation

### Global (all projects)

```bash
mkdir -p ~/.gemini/config/plugins
git clone https://github.com/mick-gsk/forms-toolkit-plugin.git ~/.gemini/config/plugins/forms-toolkit
```

### Per-Repository

```bash
mkdir -p .agents/plugins
git clone https://github.com/mick-gsk/forms-toolkit-plugin.git .agents/plugins/forms-toolkit
```

## Disabling / Toggling

In `~/.gemini/config/config.json`:

```json
{
  "plugins": {
    "forms-toolkit": { "enabled": false }
  }
}
```

## Licenses

Each skill retains its upstream license notice (`LICENSE` / `LICENSE-APACHE.txt`) inside its directory.
