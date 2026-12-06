---
name: proposal-format
description: Check proposal Markdown against the PMD spec and the solicitation's format rules - front matter, headings, tables, figures, cross-references, styles, citations, TBDs, acronyms, page budget - and fix what is mechanical. Use before review or release, after drafting, or when asked to lint, validate, check formatting, or preview the Word output.
argument-hint: <proposal> [file...] [--fix] [--preview]
---

# Format check

The spec is `docs/markdown-spec.md`; the rules from the RFP are in `compliance/requirements.md` and `proposal.yaml`.
Report every finding as `file:line — rule — fix`. With `--fix`, fix the mechanical ones (whitespace, line breaks, list indent, id case) and list the rest.
Use `grep`/`rg` for the checks; no scripts are kept in this repo.

## Checks

**Manifest**
- Every file in `proposal.yaml` exists; every `sections/**.md` is listed (or say why not).
- `spec:` matches the spec version in this factory.

**Front matter and headings**
- Required keys present; `title` equals the H1; `id` unique; one H1 per file; no H5+; no skipped levels.
- No typed numbers in headings unless `numbering: manual` (`rg -n '^#+ [0-9]+(\.[0-9]+)* ' sections`).

**Text**
- Semantic line breaks: flag lines with more than one sentence (`rg -n '[a-z0-9)][.?!] +[A-Z]' sections`, then judge; abbreviations are fine).
- No tabs, trailing spaces, `&nbsp;`, raw HTML other than §13 comments, ` ```{=openxml}` unless allowed.
- Banned words from `terms.avoid`; customer name spelled as `terms.customer`; other customers' names from past proposals (search names that appear in `sources/INDEX.md` past-proposal rows).

**Tables and figures**
- Every table has a `Table:` caption with `#tbl-` id; header row; `widths` sum to 1.
- Every figure has `#fig-`, `width`, `fig-alt`; file exists; width ≤ 6.5in (9in in `.landscape`).
- No typed "Figure N"/"Table N" (`rg -n '\b(Figure|Table|Exhibit) [0-9]' sections`).

**Cross-references and styles**
- Every `@fig-/@tbl-/@sec-/@eq-` resolves to an id in the built files; every figure and table is referenced at least once.
- Every `custom-style` is in `proposal.yaml` `styles` and in the reference doc (list its styles with `unzip -p templates/reference.docx word/styles.xml | rg -o 'w:styleId="[^"]+"|<w:name w:val="[^"]+"'`).
- Fenced divs balanced and not nested.

**Substance**
- `[[TBD` count per file (blocker at `final`).
- Paragraphs with numbers, `%`, `$`, dates or names but no `<!-- src:` within the paragraph: list them for review.
- Every `src` id exists in `sources/INDEX.md` and isn't superseded.
- Every requirement in the matrix assigned to this file has a `<!-- req: ID -->` in it.
- Acronyms: every all-caps token of 2–6 letters is in `glossary.yaml` and expanded at first use in the volume.

**Page budget**
- Words per section (strip front matter and comments) ÷ 450 + figures by width (6.5in ≈ 0.4 page) vs `page_limit`; volume total vs `volumes[].page_limit`. Estimates only: the real count comes from the built PDF.

## --preview

Build with the converter if `proposal.yaml` `build.command` is set; otherwise the pandoc preview in `docs/converter-contract.md`. Convert to PDF (`soffice --headless --convert-to pdf --outdir build build/*.docx`), report page count per volume (`pdfinfo build/x.pdf | grep Pages`) against limits, and look at a few pages (`pdftoppm -r 60 -png -f 1 -l 4`) to spot layout problems.

If a style looks wrong in Word, test the reference doc with a tiny one-paragraph file before blaming the Markdown.

Commit fixes as `format: …`.
