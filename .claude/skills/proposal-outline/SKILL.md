---
name: proposal-outline
description: Build the win strategy and annotated outline for a proposal - win themes, discriminators, customer hot buttons, section structure mapped to requirements, page budget - and create the section skeleton files and proposal.yaml volumes. Use after the compliance matrix exists, or when asked to plan, structure or outline a proposal.
argument-hint: <proposal>
---

# Strategy and annotated outline

Needs `compliance/compliance-matrix.md`. Writes `strategy/*.md`, section skeletons and `proposal.yaml` `volumes`. **Stops for human approval** before any drafting.

## 1. Customer and competition — `strategy/customer.md`

From the solicitation and sources: the customer's mission, what is going wrong for them now, hot buttons (repeated words, emphasized evaluation factors, Q&A themes), who evaluates and what they score, known incumbents and competitors. Cite everything. Mark guesses as guesses and ask the person what they know (capture notes, calls).

## 2. Win themes — `strategy/win-themes.md`

3–5 themes, each:

```markdown
## WT-1: Zero unplanned downtime
- Customer need: Hot button H-2 (outages in 2025 migration) <!-- src: SRC-001 p.8 -->
- Our discriminator: wave-based migration with automated rollback
- Benefit to customer: mission systems stay up; no weekend outages
- Proof: 412 workloads, 3 agencies, 0 unplanned outages <!-- src: SRC-012 p.4 -->
- Ghost (competitor weakness, unnamed): "big-bang" cutovers
- Sections: technical/02, technical/04, management/01
```

A theme without proof is a hope: mark it `[[TBD: proof]]` and say so.

## 3. Annotated outline — `strategy/outline.md`

Follow the RFP's order, numbering and words exactly. For each section and sub-section:
- heading (as the RFP names it), file, requirements answered, eval factor, win themes, page budget, key points, proof to use (with `SRC`), figures and tables planned (with ids), and open questions.

**Page budget**: sum to the volume limit minus required front matter; weight by evaluation importance. Estimate ~450–500 words per page of 12 pt single-spaced text, less with figures (a 6.5" wide figure is roughly a third to half a page).

## 4. Skeletons

For each section create `sections/<volume>/NN-slug.md` with front matter from `docs/markdown-spec.md` §2 (`status: outline`), the H1, the `Win Theme` div with a draft theme statement, and the H2/H3 structure, with one `<!-- note: ... -->` per heading carrying the outline's key points and proof. Add the volumes and section order to `proposal.yaml`. Update the matrix status to `outlined`.

## 5. Checkpoint

Commit on branch `outline`, open a merge request if the person wants one, and ask for review of themes, outline and budget (this is the blue/pink team). Don't draft until they approve; record their changes and approval in `reviews/YYYY-MM-DD-pink.md`.
