---
name: proposal-new
description: Create a new proposal as its own private GitLab project from templates/proposal-repo, clone it to proposals/<name>, and fill in proposal.yaml. Use when starting a proposal, bid or RFP response, or when asked to set up or clone a proposal repo.
argument-hint: <name> [--org ORG] [--public] | clone <git-url>
---

# New proposal

A proposal is its own repo so every change is tracked and the submitted version can be tagged.
Layout and `proposal.yaml` fields: `docs/proposal-repo.md`.

## new `<name>`

1. Name: lowercase kebab-case, customer + subject + year (`acme-cloud-2027`). Check `proposals/<name>` doesn't exist.
2. Ask for what you don't know, in one message: GitLab host and group or namespace (default: the person's namespace), visibility (default **private**; proposals are confidential), the customer, solicitation number and due date if any, and whether sources may be stored in git (`sources.store: lfs` or `external`).
3. **Get a go-ahead to create the project**, naming host, namespace, name and visibility.
4. Create and fill:
   ```
   mkdir -p proposals/<name> && cp -R templates/proposal-repo/. proposals/<name>/
   git -C proposals/<name> init -b main
   git -C proposals/<name> lfs install --local
   ```
   Fill `proposal.yaml` (id, title, client, solicitation, dates, store) and `README.md`. Leave unknowns as `null`, not guesses.
5. Reference doc: if the person has a company Word template, copy it to `templates/reference.docx` (it is exempt from the proprietary check, so its legend doesn't block it) (see `templates/README.md` in the repo for checking its styles). Otherwise create pandoc's default:
   `pandoc -o proposals/<name>/templates/reference.docx --print-default-data-file reference.docx`
   and tell the person the custom styles (Win Theme, Callout, …) still need to be added in Word.
6. Commit `Start proposal from proposal-factory template` and create the private GitLab project:
   - with `glab`: `glab repo create <namespace>/<name> --private`, then `git -C proposals/<name> remote add origin <project-url> && git -C proposals/<name> push -u origin main`;
   - without `glab`: ask the person to create a blank private project (no README) in the GitLab web interface and give you its clone URL, then add the remote and push as above.
   GitLab may need LFS enabled on the project for the originals (Settings → General → Visibility).
7. Report the project URL and the next step (`/source-ingest <name> <path>`).

## clone `<git-url>`

`git clone <url> proposals/<name>` then `git -C proposals/<name> lfs pull`. Read its `proposal.yaml` and `README.md` and report status, due date and open TBDs (`grep -rn '\[\[TBD' proposals/<name>/sections`).
