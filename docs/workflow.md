# Workflow

Stages, who decides, and how work is recorded in the proposal repo.

## Stages

| Stage | Skill | Output | Human checkpoint |
|---|---|---|---|
| Start | `proposal-new` | New private GitLab project from the template | Confirm name, namespace, visibility before the project is created. |
| Ingest | `source-ingest` | `solicitation/extracted/`, `sources/extracted/`, `sources/INDEX.md` | Confirm what may be stored in git; decide on files whose proprietary check found the word in the body. |
| Shred | `rfp-shred` | `compliance/requirements.md`, `compliance/compliance-matrix.md` | — |
| Strategy & outline | `proposal-outline` | `strategy/win-themes.md`, `strategy/outline.md`, section skeletons, `proposal.yaml` | **Blue/pink review**: approve themes, outline and page budget before drafting. |
| Draft | `proposal-write` | `sections/**` | — |
| Figures | `proposal-figures` | `assets/figures/**` | Approve any figure that makes a new claim. |
| Format | `proposal-format` | Lint report; fixes | — |
| Review | `proposal-review` | `reviews/YYYY-MM-DD-<color>.md` | **Red**: humans read the report and decide what to fix. **Gold**: executive sign-off. |
| Feedback | `proposal-feedback` | `reviews/feedback-*.md`, edits | Accept/reject reviewer changes the person questions. |
| Release | `proposal-release` | Built `.docx`, tag | **Go-ahead** before tagging and before anything goes to the customer. |

Stages loop: new amendments go back through ingest and shred; review findings go back to draft.

## Branches and merge requests (in the proposal repo)

- `main` is the current agreed proposal. It should build at all times.
- Work on a branch per stage or section: `outline`, `draft/technical-approach`, `review/red-fixes`, `amendment/A0002`.
- Open a merge request for each; the description lists requirements touched, open `[[TBD]]`s and anything a reviewer should check. Humans merge.
- Small changes (typo, citation fix) may go straight to a branch the person is already reviewing.

## Commits

One logical change per commit. Message: imperative summary, then why.

```
Draft transition plan (L.4.5)

Answers L.4.5 and M.2.3; 3.6 of 4 pages.
Two TBDs: service desk lead name, day-one badge count.
```

Use prefixes in the summary when it helps scanning: `ingest:`, `shred:`, `outline:`, `draft:`, `fig:`, `review:`, `feedback:`, `amend:`, `release:`.

## Tags

| Tag | When |
|---|---|
| `pink-YYYY-MM-DD`, `red-YYYY-MM-DD`, `gold-YYYY-MM-DD` | The version a color team reviewed. |
| `submitted` (and `submitted-v2` for revisions, `fpr` for final proposal revision) | Exactly what went to the customer; the release skill writes the build hash in the tag message. |

`git diff red-2026-12-20..submitted -- sections/` shows everything that changed after red team.

## Working with more than one agent

Several agents can work on one proposal if each takes different section files on its own branch.
Shared files (`proposal.yaml`, `compliance-matrix.md`, `glossary.yaml`, `INDEX.md`) change only on the branch that owns that stage, to avoid conflicts.
