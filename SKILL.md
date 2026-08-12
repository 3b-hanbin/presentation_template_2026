---
name: build-3billion-quarto-decks
description: Create, restyle, or extend 3billion-branded Quarto RevealJS presentations using the template files in this skill folder. Use when Codex needs to build a new 3billion HTML slide deck, apply the 3billion theme to an existing QMD, select and adapt the supplied slide compositions, regenerate the template example HTML, or verify a branded RevealJS render.
---

# Build 3billion Quarto decks

Use the repository containing this `SKILL.md` as the canonical template:

- `template.qmd`: source and copyable layout examples
- `_extensions/threebillion/theme.scss`: brand theme and layout components
- `_extensions/threebillion/assets/`: presentation backgrounds
- `docs/index.html`: rendered visual reference
- `references/template.pptx`: visual reference only; do not use it as the Quarto source

Treat the QMD and SCSS as source of truth. Do not edit the rendered HTML by hand.

## Start a deck

1. Inspect the full template QMD, SCSS, and rendered HTML before editing.
2. Work in a new deck directory unless the user explicitly asks to update the canonical template.
3. Prefer `quarto use template 3b-hanbin/presentation_template_2026` to create a project. For local work, copy `template.qmd` and `_extensions/threebillion/` together.
4. Rename the copied QMD if Quarto did not rename it automatically.
5. Replace the example narrative with audience-facing content while preserving useful layout markup.
6. Keep `embed-resources: true` unless the user requests a multi-file site.

For an existing project, use `quarto add 3b-hanbin/presentation_template_2026` and set the document format to `threebillion-revealjs`.

## Preserve the format contract

Keep these RevealJS settings unless the user asks for a change:

```yaml
format:
  threebillion-revealjs: default
```

Use one `##` heading per slide. Write takeaway-style titles that state the point of the slide. Keep the title slide minimal.

## Select a composition

Copy the complete markup for the closest example from `template.qmd`; do not reconstruct complex layouts from memory.

| Communication job | Component or slide class |
|---|---|
| Contrast two states | `.tb-comparison` |
| Highlight one relationship | `.tb-evidence` |
| Explain three sequential steps | `.tb-flow` |
| Show continuity, coverage, or timing | `.tb-overlap` |
| Open a new chapter | `.transition-slide` on the slide heading |
| Combine two inputs into a result | `.tb-equation` |
| Show inputs and output | `.tb-io` |
| Show analytical or decision stages | `.tb-pipeline` |
| Show filtering across cohorts | `.tb-funnel` |
| Compare two related groups | `.tb-split` |
| Compare two charts or figures | `.tb-figure-grid` |
| Feature one central equation | `.tb-math-hero` |
| Show a short aligned derivation | `.tb-math-derivation` |
| Pair math with interpretation | `.tb-math-explainer` |
| Summarize headline numbers | `.tb-metric-row` |
| Close the presentation | `.closing-slide` on the slide heading |

Use `.tb-kicker` for a short category label, `.tb-lead` for one sentence of framing, and `.tb-takeaway` for the implication. Apply `.tb-accent-blue` to the analytical or preferred element and `.tb-accent-red` only to the strongest risk, result, or action.

Prefer one main composition per slide. Shorten content before changing font sizes or adding more panels. Preserve the established navy, blue, red, gray, spacing, and typography tokens in the SCSS.

## Add charts and images

Replace `.tb-figure-placeholder` with an `<img>` or Quarto figure. Use descriptive `alt` text. Keep paired figures inside `.tb-figure-grid` and each figure inside `.tb-figure`.

Place deck-specific media under `assets/` using a descriptive subdirectory. Use relative paths from the QMD. Do not rename or relocate `_extensions/threebillion/assets/` unless all four background URLs in the SCSS are updated and verified.

## Render and verify

Render from the deck directory:

```bash
quarto render <deck-name>.qmd
```

Treat any missing-resource warning as a failure. Fix paths rather than accepting a deck with missing backgrounds.

Inspect the rendered HTML at a 16:9 viewport and check every slide for:

- correct title, content, transition, and closing backgrounds
- white masthead titles and readable body contrast
- clipping, overflow, unexpected wrapping, or overlapping content
- consistent side margins and alignment
- legible charts and uncropped images
- correct slide numbers and navigation
- absence of stale example text and placeholders

After any SCSS or structural QMD change, rerender and inspect representative content, transition, data-heavy, figure, and closing slides. For a final deliverable, verify all slides.

## Update the canonical template

When the user explicitly requests a template change:

1. Edit `template.qmd` and/or `_extensions/threebillion/theme.scss`.
2. Keep examples generic and reusable; do not introduce project-specific claims or data.
3. Ensure every new component appears in the example QMD.
4. Regenerate `docs/index.html` with Quarto.
5. Confirm the HTML remains self-contained and all background assets embed without warnings.

Do not convert the deck to PPTX or use PowerPoint-generation tooling unless the user explicitly requests a PowerPoint deliverable.
