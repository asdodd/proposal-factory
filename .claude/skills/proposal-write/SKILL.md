---
name: proposal-write
description: Draft or revise proposal sections in Proposal Markdown from the annotated outline, compliance matrix and cited sources. Use when asked to write, draft, rewrite, tighten, cut to page limit, or fill in a proposal section, or to resolve TBDs.
argument-hint: <proposal> <volume/NN-slug | all> [--cut-to N pages]
---

# Write a section

Read before writing: the section skeleton (notes, requirements, themes), `strategy/outline.md` for that section, its rows in `compliance/requirements.md` (verbatim text), `strategy/win-themes.md`, `proposal.yaml` `terms`, and the cited sources (summaries first).
Write in PMD exactly (`docs/markdown-spec.md`); when unsure of syntax, check the spec instead of improvising.

## Structure of a section

1. **Win Theme** div: the benefit to the customer in one bold sentence, then one or two sentences of proof.
2. **Answer the requirement first**, in the RFP's words and order; one H2/H3 per requirement group as the outline says. Put `<!-- req: ID -->` before the text that answers each requirement.
3. For each point: **what we will do → how → why it matters to them → proof**. Proof is a number, a named past result, a certification, or a person, each with `<!-- src: -->`.
4. Figures and tables where the outline planned them; reference each in the text before it appears (`@fig-…`). Ask `proposal-figures` for any new figure.
5. Close by tying back to the theme and the evaluation factor.

## Rules

- One sentence per line. Active voice. Customer's name as `terms.customer`. Short paragraphs (≤ 5 sentences).
- No claim without a `src`. If the fact isn't in the sources, write `[[TBD: …]]` naming what is needed and who might know; don't soften it into a vague claim.
- Reuse from past proposals is fine when cited, but **tailor**: change customer names, numbers and context; never leave another customer's name in.
- Expand acronyms on first use in the volume; add new ones to `glossary.yaml`.
- Don't restate the requirement at length unless the RFP asks (`Requirement` style).
- Respect `page_limit` in front matter: estimate words/450 + figures as you go. With `--cut-to`, cut repetition, generalities and passive constructions first, never proof or compliance text.

## Finish

- Set front matter `status: draft`; update the matrix rows to `drafted`.
- Run `unslop` on the section, then the `proposal-format` checks.
- Commit per section: `draft: transition plan (L.4.5, M.2.3)` with page estimate and open TBDs in the body.
- Report: estimated pages vs budget, requirements answered, TBDs and who could resolve them.
