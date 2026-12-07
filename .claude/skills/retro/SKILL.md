---
name: retro
description: Improve this kit from a real proposal run - what the skills, spec or template got wrong or lacked, and what cost time - and propose a fix as a merge request on proposal-factory only if there is a concrete one. Use after a release, a color-team review, or a submission, or when asked how the factory is doing.
argument-hint: <proposal> [stage]
---

# Retro

Short by design: most runs should end with "nothing to change".

1. **Look back** over this session, the proposal repo's history and `reviews/`. Note where the kit cost time or got it wrong:
   - a skill step that was wrong, missing, unclear or contradicted another;
   - something the PMD spec couldn't express, or the converter rendered wrong;
   - a template file that was missing or always rewritten;
   - an extraction tool that failed on a file type;
   - a human correction or review finding the kit could have prevented;
   - repeated reads, failed commands, or serial steps that could have been batched.
2. **Keep only what is worth a merge request**: a specific edit to `.claude/skills/**`, `docs/**`, `templates/**` or `AGENTS.md` that this run shows is needed. Leave out one-off bad luck and problems in the proposal's own content. If a mistake repeats, propose a check in `proposal-format` rather than more prose.
3. **Record it** in `proposals/<p>/reviews/retro-YYYY-MM-DD.md`: stage reached, what went well, what cost time, each finding with its proposed edit. If nothing qualifies, write "Nothing to change" and stop.
4. **Propose it**: on this repo, branch `retro/<proposal>-<date>` from `main`, make the edits, show the diff and description, and open the merge request (`glab mr create`, or the GitLab web interface) only after the person's go-ahead. Never merge.
5. **Report** one line: "retro: nothing to change", or the MR link.

Never copy client-confidential text into this repo; describe the problem generically.
