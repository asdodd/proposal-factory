---
name: proposal-review
description: Run a color-team review of a proposal as the evaluator would - blue/pink (plan vs strategy), red (score the draft against evaluation criteria), gold (final sign-off), or a compliance-only pass - and write findings to reviews/. Use when asked to review, score, critique or red-team a proposal or section.
argument-hint: <proposal> <pink | red | gold | compliance> [section...]
---

# Color-team review

Review as a skeptical evaluator, not the author: someone with the RFP, the evaluation criteria and limited time, looking for reasons to score down.
Read `compliance/requirements.md`, `compliance/compliance-matrix.md`, `strategy/win-themes.md` and the sections. Build the preview (`proposal-format --preview`) for page counts and to see what the evaluator sees.

## Types

| Type | When | Question |
|---|---|---|
| `pink` (or blue) | On the outline and skeletons | Will this structure and these themes win? Is every requirement placed? Is the page budget right? |
| `red` | Near-final draft | How would the evaluators score each factor, and what would raise it? |
| `gold` | Release candidate | Is it compliant, consistent and ready to sign? Any risk we didn't intend to take? |
| `compliance` | Any time | Only: is every requirement answered, where the RFP expects, within format rules? |

## Red review method

For each evaluation factor/subfactor:
1. Find where it is answered. If you can't in a minute, that is a finding.
2. List **strengths** (a feature + benefit + proof that exceeds the requirement in a way that helps the customer), **weaknesses**, **deficiencies** (requirement not met) and **risks** as an evaluator would write them.
3. Give the rating the RFP uses (e.g. Outstanding/Good/Acceptable/Marginal/Unacceptable) and why.
4. Say what would raise it one level, specifically.

Also check: themes appear and are proved; claims have sources and the sources actually say it (open a sample of `src` locations); numbers agree across volumes (staffing, dates, prices); no other customer's names; tone is customer-first; figures carry their message.

## Report — `reviews/YYYY-MM-DD-<type>.md`

```markdown
# Red team — 2026-12-20 (commit abc1234)

## Scores
| Factor | Rating | Why | To raise it |

## Findings
| ID | Sev | File:line | Finding | Recommendation | Status |
| R-001 | deficiency | technical/04-transition.md:22 | L.4.5-c (risk mitigation) not addressed | Add risk table | open |
```

Severity: `deficiency` > `weakness` > `risk` > `improvement` > `edit`. IDs continue across reviews (`R-NNN`) so fixes can cite them (`<!-- review: R-001 -->`).

## Finish

Commit the report and tag the reviewed commit `<type>-YYYY-MM-DD` only with the person's go-ahead. Don't fix anything in the same pass: present the scores and top findings and let the person choose what to fix (then `proposal-write`, citing `R-NNN` in commit messages and closing rows).
