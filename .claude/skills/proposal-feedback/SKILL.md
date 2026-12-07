---
name: proposal-feedback
description: Bring human feedback back into the Markdown - Word comments and tracked changes from a marked-up .docx, PDF annotations, emails or meeting notes - mapping each item to its section file and applying or logging it. Use when given a reviewed or redlined Word document, review comments, or notes from a review meeting.
argument-hint: <proposal> <file> [--apply]
---

# Feedback round trip

People review in Word; the source of truth stays Markdown. This skill turns their markup into a list of items tied to files and lines, then applies them.

## 1. Read the markup

- **Proprietary check first** (`docs/proprietary-check.md`), unless the file is a reviewer's marked-up copy of one of our builds: the person says so and its `docProps/core.xml` title matches `proposal.yaml` `title`. Emails, notes, PDFs and any other document get the check; don't read one that has a proprietary marking.

- **DOCX**: `pandoc --track-changes=all <file> -t markdown -o reviews/_in/<name>.md`
  Insertions show as `[text]{.insertion author="…" date="…"}`, deletions as `{.deletion}`, comments as `[text]{.comment-start id="…" author="…"}` … `{.comment-end}`.
  Also keep the plain accepted text: `pandoc --track-changes=accept <file> -t markdown`.
- **PDF annotations**: read the PDF directly (or `pdftotext`) and list each note with its page.
- **Email / notes**: ingest as a source if they contain facts (`source-ingest`); otherwise read them directly.
- Keep the original in `reviews/_in/`.

## 2. Map to files

Match each item to a section file by heading text (and the section bookmark if the converter wrote one), then to a line by searching for the surrounding sentence. Note items that don't match (text changed since that build: check the build tag or commit named in the file properties or filename).

## 3. Log — `reviews/feedback-YYYY-MM-DD-<who>.md`

```markdown
| ID | Who | File:line | Type | Item | Action | Status |
| F-001 | reviewer | technical/02-approach.md:41 | change | "99.9%" -> "99.95%" | apply; needs src | open |
| F-002 | reviewer | technical/04-transition.md:12 | comment | "Too generic, add the Agency X example" | rewrite with SRC-012 | open |
```

Types: `change` (tracked edit), `comment`, `question`. Flag any change that adds a fact without a source, and any change that conflicts with the RFP or another volume.

## 4. Apply (with `--apply`, or after the person approves the log)

- Tracked edits: apply to the Markdown, keeping one sentence per line and the PMD syntax (never paste Word formatting back).
- Comments: resolve by rewriting (`proposal-write`) or answer in the log.
- Mark each change `<!-- review: F-001 -->` only if it's substantive; close log rows.
- Commit per reviewer or per section: `feedback: apply reviewer edits to technical approach (F-001..F-009)`.

Report what was applied, what needs a decision, and new TBDs.
