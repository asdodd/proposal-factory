# Proposal Markdown (PMD) — spec v0.1

PMD is the contract between the agents that write a proposal and the Python converter that turns it into Word.
An agent writes only what this spec allows; the converter must handle everything it allows.
When the two disagree, this file wins; change it here first, then bump `spec:` in `proposal.yaml`.

PMD is [Pandoc Markdown](https://pandoc.org/MANUAL.html#pandocs-markdown) (pandoc 3.1 or later) with a fixed set of attributes and [Quarto-style](https://quarto.org/docs/authoring/cross-references.html) cross-reference ids.
That keeps it readable on GitHub, previewable with plain `pandoc`, and parseable by any converter built on pandoc's AST.

Contents:
1. Files and build order
2. Section front matter
3. Text conventions
4. Headings
5. Inline formatting
6. Lists
7. Tables
8. Figures
9. Cross-references
10. Styled blocks
11. Layout blocks
12. Footnotes and printed references
13. Agent-only markup (never printed)
14. Acronyms and terms
15. Equations
16. Not allowed
17. Full example

---

## 1. Files and build order

- `proposal.yaml` at the repo root is the build manifest (schema in `docs/proposal-repo.md`).
  It lists volumes, and for each volume the section files in order.
  **Files not listed are not built.**
- One file per top-level section, named `NN-slug.md` (`02-technical-approach.md`), under `sections/<volume-id>/`.
  `NN` sets the order in the folder; `proposal.yaml` sets the order in the document.
- UTF-8, LF line endings, no tabs, no trailing spaces, one final newline.
- Document-level things (cover page, headers, footers, table of contents, page size, margins, fonts, proprietary markings) are set in `proposal.yaml` and the reference `.docx`, **never in section Markdown**.

## 2. Section front matter

Every section file starts with YAML front matter:

```yaml
---
id: sec-technical-approach        # required; unique; used for @sec- references
title: Technical Approach         # required; must equal the H1 text
volume: technical                 # required; a volume id from proposal.yaml
page_limit: 10                    # optional; pages allotted from the outline
requirements: [L.4.2, L.4.3, M.2.1]  # requirement ids this section answers
win_themes: [WT-1, WT-3]          # ids from strategy/win-themes.md
status: outline                   # outline | draft | reviewed | final
owner: agent                      # who is writing it
---
```

The converter needs only `id`, `title` and `volume`; the rest is for agents and reviewers and must not print.

## 3. Text conventions

- **Semantic line breaks**: one sentence per line; long sentences may break at a clause.
  A blank line separates paragraphs.
  Markdown joins the lines, so this changes nothing in Word but makes every diff show the exact sentence that changed ([sembr.org](https://sembr.org)).
- Write straight quotes (`"`, `'`); the converter makes them curly.
  Type em (—) and en (–) dashes as the characters themselves.
- Non-breaking space: backslash-space, e.g. `10\ GB`, `Mr.\ Smith`.
- Hard line break inside a paragraph: a backslash at line end (`\`). Use only in addresses and signature blocks.
- Numbers: follow the style set in `proposal.yaml` `terms.numbers` (default: words for one to nine, numerals for 10 and up and for all units, money and percentages).

## 4. Headings

| Markdown | Word style | Rule |
|---|---|---|
| `# Title` | Heading 1 | Exactly one per file, first line after front matter, equal to `title`. |
| `## …` | Heading 2 | |
| `### …` | Heading 3 | |
| `#### …` | Heading 4 | Deepest allowed. |

- **Don't type numbers in headings.** Numbering comes from the reference `.docx` multilevel list.
  Exception: if `proposal.yaml` sets `document.numbering: manual` (the RFP dictates its own numbering), type the RFP number at the start of the heading text: `## 3.2.1 Transition Plan`.
- `{.unnumbered}` after a heading leaves it out of numbering (e.g. `# Executive Summary {.unnumbered}`).
- `{#sec-...}` gives a heading an id for cross-references; the H1's id comes from front matter `id`.
- No formatting, links or footnotes inside heading text. No trailing punctuation. One line.
- Don't skip levels (H2 then H4).

## 5. Inline formatting

| Want | Write | Notes |
|---|---|---|
| Bold | `**text**` | Sparingly: key benefits, table totals. |
| Italic | `*text*` | Titles of documents, defined terms on first use. |
| Underline | `[text]{.underline}` | Only if the RFP requires it. |
| Superscript / subscript | `^2^` / `~2~` | |
| Character style | `[text]{custom-style="Requirement Ref"}` | Only styles listed in `proposal.yaml` `styles.character`. |
| Link | `[text](https://example.com)` | Printed as a hyperlink; check the RFP allows links. |
| Bare URL | `<https://example.com>` | |
| Code | `` `text` `` | Only for literal identifiers. |

No colored text, highlighting, font changes or sizes inline: those belong to styles.

## 6. Lists

```markdown
Our transition has three phases:

- Discover: inventory every workload.
- Migrate: move workloads in waves of no more than 20.
    - Wave 0 is a pilot with two low-risk applications.
- Operate: hand over to steady-state support.

1. First numbered item.
2. Second numbered item.
```

- `-` for bullets, `1.` for numbered lists (write the real numbers; the converter renumbers).
- A blank line before and after the list. No blank lines between items (tight lists).
- Nest by **4 spaces**. At most 3 levels.
- Maps to Word `List Bullet`, `List Bullet 2`, `List Bullet 3`, `List Number`, … (the converter maps pandoc's list nesting to these).
- A list item is one to three sentences. Longer content becomes paragraphs or a table.

## 7. Tables

Every table has a header row, a caption, and an id. Two forms are allowed.

**Pipe table** — cells hold one line of inline text:

```markdown
Table: Key personnel and their roles. {#tbl-key-personnel widths="0.25,0.25,0.5"}

| Name | Role | Relevant experience |
|:-----|:-----|:--------------------|
| Jane Doe | Program Manager | 15 years leading federal cloud migrations |
| **Total** | | **3 key personnel** |
```

**Grid table** — when a cell needs several paragraphs, a list, or merged cells (pandoc 3 grid tables support row and column spans):

```markdown
Table: Risk register. {#tbl-risks}

+------------------+------------------------------------------+
| Risk             | Mitigation                               |
+==================+==========================================+
| Data loss during | - Full backup before each wave.          |
| migration        | - Checksums verified after transfer.     |
+------------------+------------------------------------------+
```

Rules:
- The caption line `Table: …` goes **directly above** the table, separated by one blank line, and ends with the attribute block.
  Whether the caption prints above or below is set in `proposal.yaml` (`document.captions.table`, default `above`).
- Attributes: `#tbl-<id>` (required), `widths="…"` (optional fractions summing to 1; otherwise the converter sizes columns to content), `tbl-style="…"` (optional Word table style name; default from `proposal.yaml` `styles.table_default`).
- Alignment by colons in the delimiter row: left for text, right for numbers and money.
- Totals rows are bold. Units go in the header (`Cost ($K)`), not in every cell.
- No nested tables, no images in cells, no empty header row.
- A table wider than 6.5" at 9 pt goes in a landscape block (§11).
- A table that runs over a page repeats its header row (converter sets this).

## 8. Figures

An image alone in its own paragraph is a figure:

```markdown
![Our three-wave migration keeps every mission system online.](../../assets/figures/fig-migration-waves.png){#fig-migration-waves width=6.5in fig-alt="Timeline of three migration waves over 9 months with a pilot in month 1."}
```

- **Path** relative to the Markdown file, so it previews on GitHub (`../../assets/figures/…` from `sections/<volume>/`).
- **Caption** (the alt-text brackets) is an action caption: a full sentence that says what the reader should conclude, not just a label.
- **Attributes**: `#fig-<id>` (required), `width=` in `in` or `%` of text width (required; max `6.5in` portrait with 1" margins, `9in` landscape), `fig-alt="…"` (required; describes the image for accessibility).
- Caption position from `proposal.yaml` `document.captions.figure` (default `below`).
- **Files**: PNG at 300 DPI or more at printed size. No screenshots of text that should be real text. SVG may sit beside the PNG but the PNG is what is built.
- Every figure has an editable source (`assets/figures/src/`: `.drawio`, `.pptx`, `.mmd`, `.svg`) and a row in `assets/figures/FIGURES.md` (id, file, source, origin, license or permission).
- An image inside a sentence is not allowed. Side-by-side figures are not supported in v0.1: compose them into one image.
- Logos and photos follow the same rules; logos live in `assets/logos/`.

## 9. Cross-references

| Write | Prints as |
|---|---|
| `@fig-migration-waves` | Figure 3 |
| `@tbl-key-personnel` | Table 2 |
| `@sec-technical-approach` | Section 3 (or 3.2.1 for a sub-heading with an id) |
| `@eq-availability` | Equation 1 |

- Ids are lowercase kebab-case with the prefix `fig-`, `tbl-`, `sec-` or `eq-`, unique across the whole proposal.
- Write the reference where the word would go: "as @fig-migration-waves shows".
- Never type "Figure 3" or "Table 2" by hand; numbers are generated from Word fields so they stay right after edits.
- References to RFP paragraphs are plain text (`Section L.4.2`); optionally styled with `[L.4.2]{custom-style="Requirement Ref"}`.

## 10. Styled blocks

Callout boxes, theme statements and the like are fenced divs whose `custom-style` names a **paragraph style in the reference `.docx`**.
Pandoc applies that style to each paragraph inside; boxes and shading come from the style's border and shading in Word, not from Markdown.

```markdown
::: {custom-style="Win Theme"}
**Zero unplanned downtime.** Our wave-based migration has moved 412 workloads for three agencies without an unplanned outage.
:::
```

Default vocabulary (a proposal may add more in `proposal.yaml` `styles.paragraph`, and each must exist in the reference `.docx`):

| Style | Use |
|---|---|
| `Win Theme` | The theme statement at the top of a section. One per section at most. |
| `Callout` | A proof point or benefit box beside the narrative. |
| `Quote` | A customer quote; last line is the attribution starting with `— `. |
| `Requirement` | The RFP requirement restated verbatim before the response, when the RFP asks for that. |
| `Small Print` | Assumptions, notes under a table. |

- Divs don't nest. Only paragraphs and lists go inside (no tables, no headings).
- Opening and closing fences use exactly three colons, on their own lines, with a blank line before and after.

## 11. Layout blocks

| Block | Effect |
|---|---|
| `::: {.pagebreak}`<br>`:::` | Page break. Use only where the RFP or layout needs one; prefer `page_break_before` in heading styles. |
| `::: {.landscape}` … `:::` | Content inside goes on landscape pages (new Word section, same headers and footers). |
| `::: {.keep-together}` … `:::` | Keep the content on one page (keep-with-next on every paragraph). |

Nothing else changes layout. No columns, no manual spacing, no empty paragraphs for space.

## 12. Footnotes and printed references

- Footnotes: `[^short-id]` in text, definition `[^short-id]: Text.` at the end of the file. Ids unique within the file.
- Printed bibliography (only if `proposal.yaml` sets `bibliography`): `[@key]` with entries in that file (CSL YAML or BibTeX).
- Footnotes are for the reader. Provenance for reviewers goes in `src` comments (§13), not footnotes.

## 13. Agent-only markup (never printed)

HTML comments are dropped by the converter. These are the only allowed kinds:

| Comment | Meaning |
|---|---|
| `<!-- src: SRC-012 p.14 -->` | The sentence or paragraph before it is supported by source `SRC-012` (see `sources/INDEX.md`) at that location (`p.14`, `slide 7`, `sheet Rates!B4`, `§3.2`). Several: `<!-- src: SRC-012 p.14; SRC-003 slide 2 -->`. |
| `<!-- req: L.4.2.1 -->` | The text that follows answers that requirement. |
| `<!-- note: … -->` | A note for writers and reviewers. |
| `<!-- review: R-007 -->` | Text changed to resolve review item R-007 (see `reviews/`). |

And one visible marker:

| Marker | Meaning |
|---|---|
| `[[TBD: …]]` | Missing information. **It prints**, on purpose, so it can't slip through. A release at `final` is blocked while any remain. |

Rules:
- Comments go on their own line right after the sentence they support, so they survive edits and show in diffs.
- Every factual claim (numbers, dates, names, contracts, certifications, metrics, past performance, staff qualifications) needs a `src`.
  General statements of approach don't.
- Never put customer-sensitive notes in comments if the Markdown itself will be shared outside the team.

## 14. Acronyms and terms

- `glossary.yaml` holds every acronym: `- {term: ATO, expansion: Authority to Operate}`.
- Expand on first use in each volume: "Authority to Operate (ATO)", then use the acronym.
- The converter may build the acronym table from `glossary.yaml`; don't write it by hand.
- `proposal.yaml` `terms` sets the customer's exact name, our name, and banned or preferred words; agents follow it.

## 15. Equations

`$...$` inline and `$$...$$` display, LaTeX math, converted to native Word equations.
Give display equations an id after the closing `$$`: `$$ A = \frac{MTBF}{MTBF+MTTR} $$ {#eq-availability}`.
Rare in proposals; prefer a table.

## 16. Not allowed

- Raw HTML (except the comments in §13) and raw OpenXML (` ```{=openxml} `), unless `proposal.yaml` sets `allow_raw: true` for a named reason.
- Headings below H4; skipped heading levels; numbers typed in headings (unless `numbering: manual`).
- Typed "Figure N" / "Table N"; figures or tables without caption and id.
- Images inside sentences, tables inside callouts, nested tables, nested divs.
- Tabs, `&nbsp;`, empty paragraphs or repeated line breaks for spacing, trailing-space line breaks.
- Inline colors, fonts or sizes; emoji.
- Content in files not listed in `proposal.yaml` that is expected to print.

## 17. Full example

```markdown
---
id: sec-transition
title: Transition Plan
volume: technical
page_limit: 4
requirements: [L.4.5, M.2.3]
win_themes: [WT-2]
status: draft
owner: agent
---

# Transition Plan

::: {custom-style="Win Theme"}
**Full operations in 60 days, with no service gaps.** We have transitioned five contracts of this size for the Department without a missed service level.
:::
<!-- src: SRC-004 p.2; SRC-009 slide 5 -->

<!-- req: L.4.5 -->
Our 60-day transition runs in three phases, shown in @fig-transition-phases.
Each phase ends with a readiness review that the Department chairs.

![Three phases take us from kickoff to full operations in 60 days.](../../assets/figures/fig-transition-phases.png){#fig-transition-phases width=6.5in fig-alt="Gantt chart of three transition phases: discovery days 1-20, parallel operations days 21-45, cutover days 46-60."}

## Staffing during transition {#sec-transition-staffing}

@tbl-transition-staff lists the staff in place on day one.

Table: Key staff are on site from day one. {#tbl-transition-staff widths="0.3,0.3,0.4"}

| Role | Name | Start |
|:-----|:-----|:------|
| Transition Manager | Jane Doe | Day 1 |
| Service Desk Lead | [[TBD: confirm lead with HR]] | Day 1 |

Jane Doe has led 11 transitions[^jd].
<!-- src: SRC-021 p.1 -->

[^jd]: See her résumé in Volume III.
```
