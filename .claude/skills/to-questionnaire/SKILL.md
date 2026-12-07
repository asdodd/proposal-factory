---
name: to-questionnaire
description: Turn open TBDs and missing facts into a questionnaire (data call) for a subject-matter expert, capture lead, HR, pricing or a partner to fill in, then ingest the answers as a source. Use when a section is blocked on information only someone else has.
argument-hint: <proposal> [recipient]
disable-model-invocation: true
metadata:
  credits:
    author: Matt Pocock
    source: github.com/mattpocock/skills
    commit: 3e16bfa
    license: MIT, see licenses/LICENSE-mattpocock-skills
    changes: adapted to proposal data calls; answers come back through source-ingest
---

# Questionnaire (data call)

Proposals stall on facts only someone else has: résumé details, past-performance metrics, staffing numbers, partner capabilities.
A questionnaire pulls them out in one pass.

**Ask the person about the send, not the subject.** They can always say who it goes to and what they need back; the questions target what the recipient knows that we don't.

1. **Collect the gaps.** `grep -rn '\[\[TBD' proposals/<p>/sections`, plus thin or uncited claims from `proposal-format`. Group by who could answer.
2. **Who is it going to?** In one exchange: recipient's role and what they know. This sets tone and how much context to give.
3. **What do you need back?** Confirm the list of facts and decisions, and the deadline (work back from the proposal due date).
4. **Write it** to `proposals/<p>/requests/YYYY-MM-DD-<recipient-role>-<slug>.md` using the template. Report the path; the person sends it.
5. **When answers come back**, ingest the filled file as a source (`source-ingest`, kind `interview-notes`), then resolve the TBDs with citations to it.

## Template

```markdown
# <Proposal>: information needed from <role>

**Purpose:** <the sections and decision this feeds>
**From:** <proposal lead> **To:** <recipient> **Needed by:** <date>
**How your answers will be used:** quoted or summarized in our proposal to <customer>; you will see the text before submission.

## Context
One paragraph: the bid, what we are claiming, why their input matters.

## How to answer
Rough effort. "I don't know" and partial answers help: flag anything unsure. Attach documents that back your answers (certificates, metrics reports, résumés).

## <Theme>

### <One question, never compound>
_Why this matters: <only where the question could be misread>_
_We currently say: "<draft sentence with the TBD>"_

>

## Anything else?
Anything we didn't ask that would strengthen this proposal?
```

Most important questions first: you may get one pass.
