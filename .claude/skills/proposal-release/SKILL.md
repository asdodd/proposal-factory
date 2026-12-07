---
name: proposal-release
description: Gate, build and tag a proposal version - check compliance, TBDs, citations and page limits, build the Word volumes with the converter, verify the output, and tag the commit for a color team or for submission. Use when asked to finalize, build, export to Word, package, or mark a proposal as submitted.
argument-hint: <proposal> <pink | red | gold | final> [--submitted]
---

# Release

A release is a tagged commit plus the built files made from exactly that commit.

## 1. Gates

Run `proposal-format` on everything. Then, by level:

| Gate | pink/red | gold | final |
|---|---|---|---|
| Format check passes (no errors) | ✓ | ✓ | ✓ |
| Every requirement assigned in the matrix | ✓ | ✓ | ✓ |
| Every requirement answered (`req` tag + status ≥ drafted) | | ✓ | ✓ |
| Zero `[[TBD` | | | ✓ |
| Every factual claim has a `src`; no superseded sources | | ✓ | ✓ |
| Built page counts within limits | | ✓ | ✓ |
| Open review findings of severity deficiency/weakness | listed | none or accepted | none or accepted |
| All sections `status: final` | | | ✓ |

Stop and report failed gates; the person may accept a failure explicitly (record it in the release notes).

## 2. Build

Working tree clean, on the commit being released. Run `proposal.yaml` `build.command` (the converter; see `docs/converter-contract.md`); if it isn't set, say so: the pandoc preview is not a release build.
Convert to PDF with LibreOffice and check: page count per volume against limits, the TOC, a sample of figures and tables, cross-reference numbers, headers/footers and markings, cover page, file names as the RFP requires. Look at the rendered pages.

## 3. Record

- `reviews/release-<level>-YYYY-MM-DD.md`: commit hash, build command and converter version, page counts, gates and accepted exceptions, SHA-256 of each output file.
- Build outputs stay out of git (`build/` is ignored); attach them to a GitLab release if the person wants them stored: `glab release create <tag> build/*.docx build/*.pdf --notes-file reviews/release-….md`, or upload them in the GitLab web interface (ask first).
- With the person's go-ahead: `git tag -a <level>-YYYY-MM-DD -m "<summary>"` (or `submitted`, `submitted-v2`), push the tag.
- For `--submitted`: set `proposal.yaml` `status: submitted`, and note how and when it was delivered.

Never send anything to the customer yourself.
