---
name: proposal-figures
description: Create, place and track proposal figures, diagrams, charts and images - editable source, rendered PNG, action caption, alt text, id and provenance in FIGURES.md. Use when a section needs a graphic, when reusing an image from a past proposal or deck, or when checking figures are print-ready.
argument-hint: <proposal> [new <fig-id> | reuse SRC-NNN <image> | check]
---

# Figures

Rules for how figures appear in Markdown: `docs/markdown-spec.md` §8. This skill is about making and tracking them.

## new `<fig-id>`

1. Start from the message: write the **action caption** first (what the evaluator should conclude). If you can't, the figure isn't needed.
2. Pick the simplest form: table (use a PMD table instead of an image), process/flow/org/architecture diagram, timeline/Gantt, chart of numbers.
3. Make an editable source in `assets/figures/src/`:
   - Diagrams: Mermaid `.mmd` rendered with `npx -y @mermaid-js/mermaid-cli -i src/fig-x.mmd -o fig-x.png -w 1950 -b white` (1950 px ≈ 6.5" at 300 DPI), or draw.io `.drawio` exported with `drawio -x -f png -s 3`.
   - Charts: build them from a table that's in the Markdown or a source, so the numbers are cited; render with a tool the person has, at 300 DPI.
   - Slides the person already has: export the slide (`soffice --headless --convert-to pdf`, `pdftoppm -r 300 -png -f N -l N`).
4. Print rules: readable at printed size (text ≥ the RFP's minimum figure font, usually 8–10 pt), colors that survive grayscale, no tiny legends, white background, cropped tight.
5. Write the PMD figure line in the section (id, width, `fig-alt`) and reference it in the text before it.
6. Add a row to `assets/figures/FIGURES.md`.
7. Look at the rendered PNG yourself before calling it done.

## reuse `SRC-NNN` `<image>`

Reuse only from an ingested source (it has passed the proprietary check); an image or deck that hasn't been ingested goes through `source-ingest` first. Copy from `sources/extracted/SRC-NNN-slug/` to `assets/figures/fig-<id>.png`. Check it is ours or permitted, that it shows nothing from another customer (names, logos, data), and that it is sharp enough at the target width (pixels ÷ inches ≥ 300; if not, recreate it). Record origin as `SRC-NNN <location>`.

## check

For every figure referenced in `proposal.yaml`'s sections: file exists, has id, width ≤ page width, `fig-alt` present, caption is a sentence, referenced in text, row in `FIGURES.md`, editable source exists, DPI at printed width ≥ 300 (`sips -g pixelWidth -g pixelHeight` on macOS, or `file`). Also list unused files in `assets/figures/`.

## FIGURES.md row

```markdown
| fig-migration-waves | fig-migration-waves.png | src/fig-migration-waves.mmd | original | ours | technical/02 |
```
Columns: id, file, editable source, origin (`original` or `SRC-NNN p.9`), permission, used in.

Commit as `fig: migration waves (WT-1)`.
