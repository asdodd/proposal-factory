# Converter contract

The `.docx` converter is a Python library in its own repo; this factory has no code.
This page is what that library must do so that anything an agent writes to the spec (`docs/markdown-spec.md`) comes out as a correctly styled Word document.

## Inputs

- A proposal repo root.
- `proposal.yaml` (volumes, section order, document settings, placeholders).
- The section files it lists, in order, and the assets they reference.
- `document.reference_docx`: all Word styles come from here.

## Output

One `.docx` per volume at `volumes[].output`, plus a build report (warnings, page count per volume, unresolved references).
Optionally a PDF of each via LibreOffice (`soffice --headless --convert-to pdf`) for page counting and review.

## Must handle

| PMD feature | Expected result in Word |
|---|---|
| Front matter | Stripped; `title` checked against H1; `id` becomes the H1 bookmark. |
| `#`–`####` | Heading 1–4, numbered by the reference doc's multilevel list unless `numbering: manual` or `{.unnumbered}`. |
| Paragraphs | `Body Text` (or the reference doc's first-paragraph / body styles). |
| Bullets / numbers, nested by 4 spaces | `List Bullet`, `List Bullet 2/3`, `List Number`, `List Number 2/3`, restarting numbering per list. |
| Pipe and grid tables, incl. spans | Native tables in `tbl-style` or `styles.table_default`, header row repeats, `widths` applied, alignment kept. |
| `Table:` caption with `#tbl-` | `Caption` paragraph "Table {SEQ Table}: text", above/below per `captions.table`, bookmarked. |
| Figure `![cap](path){#fig- width= fig-alt=}` | Inline picture at that width, alt text set, `Caption` paragraph "Figure {SEQ Figure}: text" per `captions.figure`, bookmarked; caption keeps with picture. |
| `@fig-` `@tbl-` `@sec-` `@eq-` | `REF` fields to the bookmarks, printing "Figure 3" etc.; unresolved id is a build error. |
| `custom-style` divs and spans | That paragraph / character style; error if not in the reference doc or not in `proposal.yaml` `styles`. |
| `.pagebreak` | Page break. |
| `.landscape` | New section, landscape, same headers/footers, back to portrait after. |
| `.keep-together` | Keep-with-next on all paragraphs inside. |
| Footnotes | Word footnotes. |
| `$…$`, `$$…$$` | OMML equations. |
| HTML comments | Dropped. |
| `[[TBD: …]]` | Printed, highlighted; counted in the report; build fails with `--final`. |
| Cover, header, footer, TOC, marking | From `proposal.yaml` `document` and the reference doc; TOC as a field updated on open. |
| Glossary | Optional acronym table from `glossary.yaml`. |
| Anything else (raw HTML, H5+, unknown attributes) | Build error naming file and line, not silent output. |

## A sensible implementation (advice, not a requirement)

- Parse with pandoc (`pypandoc` or the `pandoc` CLI) to the JSON AST, so the converter inherits pandoc's Markdown parser instead of writing one.
- Use pandoc's docx writer with `--reference-doc` for the bulk: headings, lists, tables, footnotes, equations and `custom-style` all map natively.
  The reference doc should start from pandoc's own (`pandoc -o reference.docx --print-default-data-file reference.docx`) with styles edited in Word; pandoc uses only the styles from it.
- Handle cross-references, captions with `SEQ` fields, page breaks, landscape sections and keep-together either in a pandoc filter (Lua or Python on the AST) or in a post-processing pass with `python-docx` / `docxcompose`.
  Quarto and `pandoc-crossref` are references for the cross-reference behavior.
- Post-process with `python-docx` for the cover page, headers/footers with placeholders, TOC field, and table header repeat.
- Validate before converting: the checks in the `proposal-format` skill are a good list.

## Reading Word back

Reviewers will mark up the `.docx`. The `proposal-feedback` skill reads it with `pandoc --track-changes=all review.docx -t markdown`, which keeps comments and insertions/deletions.
The converter can help by writing each section's `id` as a bookmark and by putting the source file name in a hidden document property, so feedback maps back to files.

## Preview without the converter

Until the converter is set up, an agent can preview a volume with plain pandoc (custom features like cross-reference numbers and landscape won't work):

```
pandoc --from markdown --reference-doc templates/reference.docx --resource-path sections/technical \
  -o build/preview-technical.docx $(yq '.volumes[0].sections[]' proposal.yaml)
```
