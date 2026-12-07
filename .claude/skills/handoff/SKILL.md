---
name: handoff
description: Compact the current session into a handoff document so a fresh agent (or a person) can continue work on a proposal.
argument-hint: "<proposal> [what the next session will do]"
disable-model-invocation: true
metadata:
  credits:
    author: Matt Pocock
    source: github.com/mattpocock/skills
    commit: 3e16bfa
    license: MIT, see licenses/LICENSE-mattpocock-skills
    changes: paths and contents adapted to proposal repos
---

Write a handoff so a fresh agent can continue the work. Save it to `scratch/handoffs/<YYYY-MM-DD>-<proposal>-<slug>.md` in this factory (`scratch/` is gitignored). Never save it into a proposal repo.

- Start with the date and time, and warn that every claim was true then and may have moved: check branches, MRs, `proposal.yaml` status and the compliance matrix before acting.
- Don't repeat what the proposal repo already records (matrix, outline, reviews, commits). Point to them by path. Write only what they lack: decisions made in chat, half-done edits, open questions, who was asked for what, pending data calls.
- List the current branch, open MRs, sections in progress and their status, and the next step.
- Include a "suggested skills" section naming which skills the next agent should load.
- Redact credentials and personal details; don't paste client-confidential source text.
- If the person gave arguments, tailor the handoff to that next task.
