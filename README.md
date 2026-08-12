# 3billion Quarto presentation template

A branded [Quarto](https://quarto.org/) custom format and starter template for 16:9 RevealJS presentations. It packages the 3billion backgrounds, typography, color system, and reusable slide compositions into an installable extension.

![3billion Quarto title slide](docs/images/title-slide.png)

## Start a new presentation

Create a new project from this repository:

```bash
quarto use template 3b-hanbin/presentation_template_2026
```

Quarto copies the starter files, renames `template.qmd` to match the new project directory, and installs the local `threebillion` format with the project.

Render the presentation from its directory:

```bash
quarto render <presentation-name>.qmd
```

The output is a self-contained HTML presentation because the format enables `embed-resources` by default.

## Add the format to an existing project

```bash
quarto add 3b-hanbin/presentation_template_2026
```

Then select the format in the document frontmatter:

```yaml
---
title: "Presentation title"
subtitle: "Optional subtitle"
author: "Author or team"
format:
  threebillion-revealjs: default
---
```

## Included slide compositions

The starter document demonstrates 18 slides, including comparison, evidence, process, range, transition, input/output, filtering, split-panel, pipeline, paired-figure, mathematical, metric, and closing layouts.

<table>
  <tr>
    <td width="50%"><img src="docs/images/comparison.png" alt="Two-state comparison slide"></td>
    <td width="50%"><img src="docs/images/workflow.png" alt="Three-step workflow slide"></td>
  </tr>
  <tr>
    <td align="center"><strong>Comparison</strong></td>
    <td align="center"><strong>Sequential workflow</strong></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/section-transition.png" alt="Full-navy section transition slide"></td>
    <td width="50%"><img src="docs/images/funnel.png" alt="Two-row filtering funnel slide"></td>
  </tr>
  <tr>
    <td align="center"><strong>Section transition</strong></td>
    <td align="center"><strong>Filtering funnel</strong></td>
  </tr>
</table>

![Paired figure slide](docs/images/paired-figures.png)

### Mathematical slides

The template keeps Quarto's standard Pandoc/MathJax syntax and provides three restrained, LaTeX-inspired treatments: a focal display equation, a short aligned derivation, and an equation paired with plain-language interpretation.

![Focal mathematical equation slide](docs/images/math-equations.jpg)

Use `$...$` for inline notation and `$$...$$` for display equations. For multi-line reasoning, use an `aligned` environment inside display math so operators share a consistent reading axis.

Copy the complete markup for the closest example from [`template.qmd`](template.qmd), then replace the sample copy while retaining its hierarchy and classes.

### Layout classes

| Communication job | Class |
|---|---|
| Contrast two states | `.tb-comparison` |
| Highlight one relationship | `.tb-evidence` |
| Explain three sequential steps | `.tb-flow` |
| Show continuity, coverage, or timing | `.tb-overlap` |
| Open a new chapter | `.transition-slide` |
| Combine two inputs into a result | `.tb-equation` |
| Show inputs and output | `.tb-io` |
| Show analytical stages | `.tb-pipeline` |
| Show filtering across cohorts | `.tb-funnel` |
| Compare related groups | `.tb-split` |
| Compare charts or figures | `.tb-figure-grid` |
| Feature one central equation | `.tb-math-hero` |
| Show a short aligned derivation | `.tb-math-derivation` |
| Pair math with interpretation | `.tb-math-explainer` |
| Summarize headline numbers | `.tb-metric-row` |
| Close the presentation | `.closing-slide` |

Use `.tb-kicker` for a category label, `.tb-lead` for framing, and `.tb-takeaway` for the implication. Blue is the primary analytical accent; reserve red for the strongest risk, result, or action.

## Repository structure

```text
.
├── template.qmd                         # Starter document and layout gallery
├── _extensions/
│   └── threebillion/
│       ├── _extension.yml               # RevealJS format defaults
│       ├── theme.scss                   # Brand theme and layout components
│       └── assets/                      # Background artwork
├── docs/
│   ├── index.html                       # Rendered, self-contained showcase
│   └── images/                          # README preview images
├── references/
│   └── template.pptx                    # Original visual reference
├── SKILL.md                             # Codex workflow for using the template
└── .quartoignore                        # Files excluded from starter projects
```

This follows Quarto's recommended custom RevealJS format structure: the installable format lives under `_extensions/`, while `template.qmd` doubles as a working test document and starter template. See the official documentation for [custom formats](https://quarto.org/docs/extensions/formats.html) and [starter templates](https://quarto.org/docs/extensions/starter-templates.html).

## Develop and verify

Requirements:

- Quarto 1.4 or newer
- A modern browser
- Noto Sans or Noto Sans KR recommended; Inter and Arial are fallbacks

Render the showcase:

```bash
quarto render template.qmd
```

Before committing a theme or layout change:

1. Treat missing-resource warnings as failures.
2. Inspect every slide at a 16:9 viewport.
3. Check title wrapping, overflow, contrast, image crops, slide numbers, and navigation.
4. Update `docs/index.html` and the relevant preview images when the visuals change.

Do not edit `docs/index.html` directly; regenerate it from `template.qmd` and the extension theme.
