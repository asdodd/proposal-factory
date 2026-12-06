---
name: rfp-shred
description: Shred a solicitation (RFP/RFQ/RFI, statement of work, instructions and evaluation criteria, amendments, Q&A) into numbered requirements and build or update the compliance matrix. Use after ingesting the solicitation or an amendment, or when asked what the RFP requires, how it's scored, or what the page limits are.
argument-hint: <proposal> [--amendment SRC-NNN]
---

# Shred the solicitation

Works from `solicitation/extracted/`. Writes `compliance/requirements.md` and `compliance/compliance-matrix.md`.

## Read in this order

1. Instructions to offerors (federal: Section L) — volumes, page limits, fonts, margins, what counts toward limits, file format, naming, delivery.
2. Evaluation criteria (Section M) — factors, subfactors, relative weights, adjectival ratings, what "strength" means here.
3. Statement of work / PWS (Section C) — the work, every "shall", "must", "will", "is required to".
4. Attachments, CDRLs, clauses that need a response, Q&A, amendments (later ones override earlier).

Commercial RFPs have the same three parts under other names; map them.

## requirements.md

One row per requirement; split compound sentences ("shall A and B" is two rows).

```markdown
| ID | Source | Type | Text (verbatim) | Eval link | Notes |
|---|---|---|---|---|---|
| L.4.2-a | SRC-001 p.34 §L.4.2 | instruction | The offeror shall describe its transition approach... | M.2.3 | 4-page limit |
| C.5.1-a | SRC-001 p.12 §C.5.1 | shall | The contractor shall maintain 99.9% availability... | M.2.1 | |
```

- `ID`: the RFP's paragraph number plus a letter per requirement in it.
- `Type`: `instruction` (how to write/submit), `shall` (work we commit to), `eval` (what's scored), `format`, `deliverable`, `clause`.
- Text **verbatim** with its source location. Never paraphrase in this column.

Also record, at the top of `requirements.md`: due date and time zone, submission method, volume list with page limits, formatting rules (font, size, margins, line spacing, table/figure font minimums, what counts toward the limit), and anything that disqualifies. Put the formatting rules in `proposal.yaml` `document` and `volumes`, and tell the person if the reference doc doesn't match them.

## compliance-matrix.md

```markdown
| Req | Summary | Section (file) | Heading | Eval | Status | Notes |
|---|---|---|---|---|---|---|
| L.4.2-a | Describe transition approach | technical/04-transition.md | Transition Plan | M.2.3 | drafted | |
```

- Status: `unassigned`, `outlined`, `drafted`, `reviewed`, `final`, `n/a` (with reason).
- Every `shall` and `instruction` row is assigned before drafting starts. Structure follows the RFP's order and numbering.

## Amendments and Q&A

With `--amendment`: diff the amendment against the requirements; add, change or retire rows (keep retired rows, struck through with the amendment id). List sections whose requirements changed and change their status back to `outlined` if the change is material. Update `proposal.yaml` `solicitation.amendments` and dates.

## Finish

Commit `shred: N requirements from SRC-001 (+A0001)`. Report: count by type, page limits, due date, ambiguities worth a question to the customer (draft them in `compliance/questions.md` if the question deadline hasn't passed).
