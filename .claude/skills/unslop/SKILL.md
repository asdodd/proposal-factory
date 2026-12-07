---
name: unslop
description: >-
  Remove AI writing patterns from proposal prose so it reads like confident, specific human writing an evaluator trusts.
  Use after drafting, before review, or when asked to "unslop", humanize, tighten, or de-AI a section.
metadata:
  credits:
    author: Lauren Tan (poteto)
    source: github.com/poteto/noodle
    commit: 82d2921
    license: MIT, see licenses/LICENSE-poteto-noodle
    changes: adapted for proposals (we-voice, evaluator focus, PMD syntax kept intact)
---

# Unslop

Evaluators skim dozens of proposals. Generic AI prose reads as "no real experience" and scores as Acceptable at best.
Edit for specifics and voice without changing meaning, claims or citations.

## Process

1. Scan the section for the patterns below.
2. Rewrite each hit: preserve meaning, every `<!-- src -->`, `<!-- req -->` and `[[TBD]]`, and PMD syntax. One sentence per line.
3. Where a sentence has nothing specific to say, replace it with a fact from the sources (cited) or cut it.
4. Self-audit: "Could a competitor paste this sentence into their proposal unchanged?" If yes, make it ours or delete it.

## Voice

- **Specific beats impressive.** "We moved 412 workloads with no unplanned outage" beats "proven track record of seamless migrations".
- **Customer first.** Lead with their outcome, then our method.
- **"We" for us, their name for them.** Active voice. Commit: "we will", not "we would seek to".
- **Vary rhythm.** Short sentences for commitments. Longer ones for how.

## Patterns to fix

1. **Significance inflation**: "pivotal", "testament to", "evolving landscape", "paradigm". State the fact.
2. **Superficial -ing tails**: "…, ensuring seamless delivery", "…, fostering collaboration". Cut, or say how.
3. **Promotional words**: world-class, cutting-edge, best-of-breed, robust, seamless, innovative, state-of-the-art, holistic, synergy. Replace with proof (also in `proposal.yaml` `terms.avoid`).
4. **Vague attributions**: "industry best practices", "experts agree". Name the standard (ISO 27001, ITIL 4) or cut.
5. **AI vocabulary**: additionally, crucial, delve, enhance, leverage, landscape, intricate, underscore, showcase, comprehensive, utilize. Use plain words.
6. **Copula avoidance**: "serves as", "boasts", "stands as". Say "is" or "has".
7. **Negative parallelisms**: "It's not just X, it's Y." Say Y.
8. **Forced threes**: use the real number of items.
9. **Synonym cycling**: one term per concept, as the RFP names it (don't alternate "contractor", "vendor", "partner").
10. **Hedging**: "could potentially help to". Commit or cite.
11. **Filler**: "in order to" → "to"; "it is important to note that" → delete; "due to the fact that" → "because".
12. **Generic conclusions**: "We look forward to a successful partnership." End on the benefit and proof instead.
13. **Overused punctuation**: one em dash per paragraph at most; colons only before lists or examples.
14. **Boldface overuse**: bold only the key benefit in a paragraph, if anything.
15. **Inline-header bullets**: "**Performance:** Performance improves…" → prose, or a table.
16. **Restating the requirement**: "The RFP requires X. We will do X." Just answer, unless the RFP asks for the restatement.

Commit as `draft: unslop <section>`.
