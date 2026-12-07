# Proposal repo

This proposal is built with proposal-factory and follows its Proposal Markdown spec, version in `proposal.yaml` (`spec:`).
Work from a proposal-factory checkout, where this repo sits at `proposals/<name>/`, and follow the factory's `AGENTS.md` and skills.

If you are working here without the factory:
- Write only the Markdown the spec allows; ask before inventing syntax.
- Cite every factual claim: `<!-- src: SRC-NNN location -->` after the sentence (ids in `sources/INDEX.md`).
- Unknown facts are `[[TBD: …]]`, never guesses.
- One sentence per line. Small commits that say what and why. Never edit `*/originals/`.
- Never read proprietary information: every file brought in from outside is checked first (proposal-factory's `docs/proprietary-check.md`; its hook enforces it when you start in the factory), and don't read a file with a proprietary marking.
