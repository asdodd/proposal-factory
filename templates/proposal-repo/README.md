# <Proposal title>

| | |
|---|---|
| Customer | <client> |
| Solicitation | <number> — <title> |
| Due | <date, time, time zone> |
| Status | capture |
| Built with | [proposal-factory](https://github.com/asdodd/proposal-factory), PMD spec v0.1 |

The proposal is written in Markdown under `sections/`, following the Proposal Markdown spec, and built into Word with the converter named in `proposal.yaml` (`build.command`).
Sources are cataloged in `sources/INDEX.md`; requirements and their status are in `compliance/compliance-matrix.md`.

## Working on it

Clone into a proposal-factory checkout (`proposals/<name>/`) and start your agent at the factory root, so its skills apply.
Work on a branch; open a pull request; a person merges.

## Versions

Tags mark what each color team reviewed (`pink-YYYY-MM-DD`, `red-…`, `gold-…`) and what was submitted (`submitted`).
