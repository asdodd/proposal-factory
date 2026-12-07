# proposal-factory

A kit of markdown skills for writing proposals with agents.

**There is no code here** apart from the two file-transfer scripts in `transfer/`, which never touch proposal content, and the proprietary guard in `hooks/`, which stops agents reading files marked proprietary.
Every step is a skill that Claude Code loads natively (`.claude/skills/`).
Other agents (Codex, Cline, and so on) get the rules from `AGENTS.md` and can follow the skills as plain instructions.
Where a step needs a tool (to pull text out of a PDF, say), the skill gives the command to run, not a script.

## The idea

- **Each proposal is its own git repo.**
  The factory creates it from `templates/proposal-repo/`, clones it under `proposals/`, and every change is a commit, so you can see who changed what, when and why, and tag what was submitted.
- **Proposals are written in Markdown.**
  Plain text is fast for an agent to read, write, search and diff, so iteration is cheap.
  Word is an output, not the working format.
- **The Markdown is strict.**
  It follows the Proposal Markdown spec (`docs/markdown-spec.md`), which says exactly how headings, tables, figures, captions, cross-references, styled boxes, page breaks and landscape pages are written, so a separate Python converter can turn it into a styled `.docx` without guessing.
- **Every claim traces to a source.**
  Source material (RFPs, past proposals, résumés, PDFs, decks, Word docs, spreadsheets) is pulled into Markdown with its provenance, and the text cites it in comments that never print.

## Quick start

Start your agent at the root of this repo.

```
/proposal-new acme-cloud-2027                      # new private repo from the template, cloned to proposals/
/source-ingest acme-cloud-2027 ~/Downloads/RFP/    # PDFs, decks, Word docs -> sources/extracted/*.md
/rfp-shred acme-cloud-2027                         # requirements -> compliance matrix
/proposal-outline acme-cloud-2027                  # win themes + annotated outline (stop for approval)
/proposal-write acme-cloud-2027 technical/02-approach
/proposal-figures acme-cloud-2027                  # figures, captions, alt text, editable sources
/proposal-format acme-cloud-2027                   # lint against the spec
/proposal-review acme-cloud-2027 red               # color-team review written to reviews/
/proposal-feedback acme-cloud-2027 ~/redline.docx  # pull Word comments and tracked changes back in
/proposal-release acme-cloud-2027 final            # gates, build, tag
```

Helpers: `/unslop` (strip AI-sounding prose), `/to-questionnaire` (data call to an expert for missing facts), `/handoff` (pass work to a fresh session), `/retro` (improve this kit from a real run).

## The flow

```mermaid
flowchart LR
  N[proposal-new] --> I[source-ingest]
  I --> S[rfp-shred: compliance matrix]
  S --> O[proposal-outline: win themes, page budget]
  O -- human approves --> W[proposal-write]
  W --> F[proposal-figures]
  F --> L[proposal-format: lint]
  L --> R[proposal-review: pink / red / gold]
  R --> W
  L --> B[build .docx with converter]
  B --> H[humans mark up in Word]
  H --> FB[proposal-feedback]
  FB --> W
  R -- gold passes --> REL[proposal-release: tag + submit]
```

Ingest runs again whenever new material arrives (an amendment, a Q&A answer, a new résumé).

## What is where

| Path | What |
|---|---|
| `AGENTS.md` | Rules every agent follows here. |
| `.claude/skills/` | One folder per step. |
| `docs/markdown-spec.md` | **The contract**: Proposal Markdown (PMD) v0.1. |
| `docs/proposal-repo.md` | Layout of a proposal repo and what each file is for. |
| `docs/source-extraction.md` | How to pull text, tables and images from each file type. |
| `docs/proprietary-check.md` | The proprietary check, the guard that enforces it, and how the person clears body mentions. |
| `docs/converter-contract.md` | What the Python `.docx` converter must do with PMD. |
| `docs/workflow.md` | Stages, human checkpoints, branches, commits and tags. |
| `docs/best-practices.md` | What the research says, with links. |
| `licenses/`, `CREDITS.md` | Sources of adapted skills. |
| `templates/proposal-repo/` | Files copied into every new proposal repo. |
| `transfer/` | Scripts that disguise the kit's files for an upload, and restore them. |
| `hooks/`, `.claude/settings.json` | The proprietary guard: a Claude Code hook that checks files before the agent reads them (`docs/proprietary-check.md`). |
| `proposals/` | Proposal repos cloned locally (ignored by git). |

## Moving files across

Two scripts in `transfer/` disguise the kit's files for an upload that only accepts certain file types, and restore them afterwards.
Both skip `.git` and `__pycache__`, refuse to overwrite anything, and take `--dry-run`.

- `txtswap.py` renames every `.md`, `.yaml` and `.yml` file to `<name>.txt` (`SKILL.md` becomes `SKILL.md.txt`) and every file with no extension, dotfiles included, to `<name>.noext.txt`. Only names change.
- `pyswap.py` turns every text file that isn't already `.py` into a `.py` file with every line commented out (`SKILL.md` becomes `SKILL.md.py`).
  The result is valid Python that does nothing, and `back` restores the exact original bytes. It never touches real Python files or binary files.

```
python3 -B transfer/txtswap.py to-txt --dry-run   # list what would change
python3 -B transfer/txtswap.py to-txt             # before upload
python3 -B transfer/txtswap.py back               # after upload

python3 -B transfer/pyswap.py to-py               # before upload
python3 -B transfer/pyswap.py back                # after upload
```

No bytecode is ever committed: the scripts are run, not imported, `-B` stops Python writing any, and `.gitignore` excludes `__pycache__/` and `*.pyc`.

## Tools the skills call

None are required to read this repo; the skills say when each is needed.
The kit runs offline: install every tool before the machine is disconnected, or bring it across on removable media.

- `git` (with `git-lfs`) for repos, and `glab` (the GitLab CLI) if you have it; without it, create projects, merge requests and releases in the GitLab web interface.
- MarkItDown (`markitdown`) for PDF, DOCX, PPTX, XLSX, email.
- Docling (`docling`) for PDFs with hard tables or layouts.
- Pandoc for DOCX in and out, including comments and tracked changes.
- Poppler (`pdftotext`, `pdftoppm`, `pdfimages`), LibreOffice (`soffice`) and `ocrmypdf` for page images, legacy formats and scans.

- `tesseract` (installed with `ocrmypdf`) so the proprietary check can read text in images.
- `python3` for the proprietary guard (`hooks/`, `docs/proprietary-check.md`), a Claude Code hook that blocks reading proprietary files.

MarkItDown and Docling come from `pip`, into one virtual environment outside every repo.
On a machine with internet access and the same operating system and Python version, download everything:

```
pip download 'markitdown[all]' docling -d wheelhouse
python3 -m venv /tmp/dl && /tmp/dl/bin/pip install --no-index --find-links wheelhouse docling && /tmp/dl/bin/docling-tools models download -o docling-models
```

Copy `wheelhouse/` and `docling-models/` to the offline machine, then:

```
python3 -m venv ~/.venvs/proposal-tools
~/.venvs/proposal-tools/bin/pip install --no-index --find-links wheelhouse 'markitdown[all]' docling
```

Put `~/.venvs/proposal-tools/bin` on `PATH`, and run Docling with `--artifacts-path <path to docling-models>` so it never tries to download its models.
Check the exact flags with `docling --help` and `docling-tools models download --help` for the version you downloaded.

On macOS, with internet access: `brew install glab git-lfs pandoc poppler ocrmypdf && brew install --cask libreoffice`.
