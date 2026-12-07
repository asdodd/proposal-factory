# Best practices behind this kit

What we found when we looked at how others do this, and how it shaped the kit.
Treat vendor sources as common practice, not standards.
Sources are cited by name only, because the kit runs on machines without internet access.

## Markdown to Word

- **Use a reference docx; all styling lives there.** Pandoc takes styles only from the reference document, and the best base is pandoc's own default reference doc edited in Word. Custom styles are applied with `custom-style` on divs (paragraph styles) and spans (character styles), and the names must match the reference doc exactly; a missing style is created inheriting from Normal.
  → Spec §10, `templates/proposal-repo/templates/README.md`.
  Sources: *Quarto: Word templates*, *Pandoc manual: custom styles*, *R Markdown Cookbook: custom Word templates*.
- **Test style changes with a minimal document** to separate reference-doc problems from Markdown problems.
  → `proposal-format` skill.
  Source: *Scrivener forum thread on pandoc reference docs*.
- **Use Quarto-style cross-reference ids** (`#fig-`, `#tbl-`, `#sec-`, `@fig-…`), a widely used convention, so references stay right when content moves.
  Source: *Quarto: cross references*.

## Markdown in git

- **One sentence per line** (semantic line breaks) makes diffs and reviews show the exact sentence that changed, and doesn't change the output.
  Source: *Semantic Line Breaks*.
- **Docs as code**: plain text in version control, review by merge request, builds from the repo, tags for releases.
  Source: *Write the Docs: Docs as Code*.
- **Large binaries in Git LFS** so repos stay fast. Source: *Git LFS*.

## Pulling sources into Markdown

- **MarkItDown** is the common starting point for turning PDF, DOCX, PPTX, XLSX and email into Markdown for LLMs; its install is modular (`markitdown[pdf,docx,pptx]`). Its weak spot is tables in PDFs.
  Sources: *microsoft/markitdown*, *Real Python guide*.
- **Docling** is the usual choice when PDF table structure matters, at the cost of a much larger install.
  Source: *docling-project/docling*.
- **Pandoc** reads DOCX with comments and tracked changes (`--track-changes=all`), which is what makes a Word review round trip possible.
  Source: *Pandoc manual: --track-changes*.
  → `docs/source-extraction.md`.

## Proposal process

- **Build the compliance matrix before writing and keep it current** through amendments and Q&A; the response matrix derives from it.
  Source: *APMP Body of Knowledge*.
- **Annotated outline before drafting**: compliance references, win themes, discriminators and page allocations per section.
  Source: *GovEagle glossary: compliance matrix / Shipley process*.
- **Color-team reviews with distinct purposes**: blue/pink check the plan against the win strategy, red scores a near-final draft as the evaluator would, gold is executive approval. Decide up front which you will run, and give reviewers the compliance matrix and win strategy.
  Sources: *Washington Technology: reviewing beyond "Acceptable"*, *Shipley: proposal reviewers*, *XAIT: proposal review best practices*.
  → `proposal-outline`, `proposal-review` skills.

## Writing skills for agents

- **Progressive disclosure**: a skill's description is all an agent sees until it triggers, so it must say what and when; keep `SKILL.md` short (under ~500 lines) and point to reference files one level deep.
  Sources: *Anthropic: skill authoring best practices*, *Anthropic engineering: Agent Skills*.
  → Every skill here is a short `SKILL.md` that points into `docs/`.
