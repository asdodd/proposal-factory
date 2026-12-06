# proposal-factory

This repo is a kit of markdown skills for writing proposals with agents.
Start your agent here.
Each proposal lives in its own git repo, cloned under `proposals/<name>/`; the skills act on those repos, never on this one, unless the task is to improve the kit.

## Rules

1. **No code in this repo.**
   Skills, docs and templates are Markdown and YAML.
   When a step needs a tool, write the command in the skill.
   Don't add scripts, notebooks or packages; the `.docx` converter lives in its own repo (`docs/converter-contract.md`).
   The only exception is `transfer/` (file-transfer helpers). Never commit bytecode (`__pycache__/`, `*.pyc`).
2. **Markdown is the working format; follow the spec.**
   Every proposal file follows `docs/markdown-spec.md` (PMD v0.1).
   If the spec can't express something, stop and say so: don't invent syntax, and don't paste raw Word XML.
3. **Never make things up.**
   Every number, date, name, contract, metric, past-performance fact and capability claim cites a source with `<!-- src: SRC-NNN loc -->`.
   If there is no source, write `[[TBD: what is needed and who might have it]]`, which prints visibly so it gets caught.
4. **Answer the solicitation.**
   The compliance matrix (`compliance/compliance-matrix.md`) is the master checklist.
   Every "shall"/"must" maps to a section, and every section says which requirements it answers.
   Use the customer's words and the solicitation's structure and numbering.
5. **Keep sources as they came.**
   Originals go in `sources/originals/` (or `solicitation/`) untouched; extractions go in `sources/extracted/` with provenance front matter.
   Never edit an original. Never commit a source the person marked as not to be stored; record it as external instead.
6. **Small, explained commits in the proposal repo.**
   One logical change per commit, message says what and why (see `docs/workflow.md`).
   Work on a branch and open a pull request for reviewable changes; humans merge.
7. **Ask before anything outward-facing.**
   Creating a GitHub repo, pushing, opening a pull request, tagging a submission, or sending anything to the customer needs the person's go-ahead in this session.
8. **Stop at the human checkpoints** listed in `docs/workflow.md`: outline approval, each color-team review, and release.

## Writing style for proposals

- Customer first: lead with their outcome, then how we deliver it, then proof.
- Active voice, "we" for the offeror and the customer's name (as the RFP spells it) for them.
- One sentence per line in the Markdown (semantic line breaks), so diffs show exactly what changed.
- Every section opens with its win theme and closes the loop on it.
- Features need benefits; benefits need proof; proof needs a source.
- Expand an acronym on first use in each volume and keep it in `glossary.yaml`.
- No marketing filler ("world-class", "best-in-breed", "synergy", "robust") without proof.

## Where to look

- Stages and checkpoints: `docs/workflow.md`
- The Markdown contract: `docs/markdown-spec.md`
- Proposal repo layout: `docs/proposal-repo.md`
- Pulling data from files: `docs/source-extraction.md`
- Converter requirements: `docs/converter-contract.md`
