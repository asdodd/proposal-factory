# The proposal repo

Every proposal is its own git repo, created from `templates/proposal-repo/` by the `proposal-new` skill and cloned to `proposals/<name>/` in this factory.
History, branches, merge requests and tags in that repo are the record of how the proposal was built and what was submitted.

## Layout

```
<name>/
├── README.md                  what this bid is, due date, status, how to build
├── AGENTS.md / CLAUDE.md      points agents at the factory's rules and spec version
├── proposal.yaml              build manifest: volumes, section order, document settings
├── glossary.yaml              acronyms and expansions
├── solicitation/
│   ├── originals/             RFP, attachments, amendments, Q&A, exactly as received
│   └── extracted/             Markdown of each, with provenance front matter
├── sources/
│   ├── INDEX.md               catalog: one row per source, SRC-NNN ids
│   ├── originals/             past proposals, résumés, decks, data sheets, as received
│   └── extracted/             SRC-NNN-slug.md, plus SRC-NNN-slug/ for its images
├── compliance/
│   ├── requirements.md        every requirement shredded from the solicitation
│   └── compliance-matrix.md   requirement -> section -> status
├── strategy/
│   ├── win-themes.md          WT-n themes, discriminators, proof
│   ├── customer.md            hot buttons, evaluators, what they score
│   └── outline.md             annotated outline with page budget
├── sections/<volume>/NN-slug.md   the proposal text, in PMD
├── assets/
│   ├── figures/               fig-*.png that the text references
│   ├── figures/src/           editable sources (.drawio, .pptx, .mmd, .svg)
│   ├── figures/FIGURES.md     id, file, source, origin, permission
│   └── logos/
├── templates/reference.docx   Word styles the converter applies
├── requests/                  questionnaires (data calls) sent to experts
├── reviews/                   YYYY-MM-DD-<color>.md, feedback-*.md, retro-*.md
└── build/                     generated .docx/.pdf (ignored by git)
```

The `solicitation/` folder is separate from `sources/` because it is what we answer, not what we draw on.
Both use the same extraction rules and provenance front matter, and both get `SRC-` ids in `sources/INDEX.md` so citations work the same way.

## Binary files

`.gitattributes` sends PDFs, Office files and images to Git LFS so the history stays fast to clone.
If the person says a source must not be stored in git (client confidentiality, size, licensing), set `sources.store: external` in `proposal.yaml`: the original stays where it is, and `sources/INDEX.md` records its location and SHA-256 so anyone can check they have the same file.
Extractions (Markdown) are always committed: they are what the agents work from.

## proposal.yaml

```yaml
spec: pmd/0.1                  # Markdown spec version this repo follows
id: acme-cloud-2027
title: Cloud Migration and Operations Support
offeror: Example Corp
client: Department of Examples       # exact spelling used in text
solicitation:
  number: 70EX-27-R-0001
  title: Enterprise Cloud Migration
  issued: 2026-11-20
  questions_due: 2026-12-10T14:00-05:00
  due: 2027-01-15T14:00-05:00
  submit_to: portal | email | hand
  amendments: [A0001]          # update as they arrive
status: capture | outline | drafting | pink | red | gold | submitted
sources:
  store: lfs                   # lfs | external
document:
  reference_docx: templates/reference.docx
  page_size: letter            # letter | a4
  margins_in: 1
  font: {body: Times New Roman, size_pt: 12}   # must match reference.docx; for page math
  numbering: auto              # auto | manual (RFP numbering typed in headings)
  captions: {table: above, figure: below}
  toc: true
  toc_depth: 3
  header: "{offeror} | {solicitation.number}"
  footer: "{marking} | Page {page} of {pages}"
  marking: "Use or disclosure of data contained on this page is subject to the restriction on the title page."
  cover:
    title: "{title}"
    subtitle: "Volume {volume.number}: {volume.title}"
    logo: assets/logos/offeror.png
    lines: ["Submitted to {client}", "{solicitation.number}", "{solicitation.due:%B %-d, %Y}"]
    restriction: >-
      This proposal includes data that shall not be disclosed outside the Government ...
styles:
  paragraph: [Win Theme, Callout, Quote, Requirement, Small Print]
  character: [Requirement Ref]
  table_default: Proposal Table
terms:
  we: Example Corp             # or "we"
  customer: the Department
  numbers: chicago             # see spec §3
  avoid: [world-class, best-of-breed, synergy, robust, leverage]
volumes:
  - id: technical
    number: I
    title: Technical
    page_limit: 30
    counts_toward_limit: [sections]      # what the RFP counts: sections, cover, toc, ...
    output: build/{id}-vol1-technical.docx
    sections:
      - sections/technical/01-executive-summary.md
      - sections/technical/02-technical-approach.md
glossary: glossary.yaml
bibliography: null
build:
  command: null                # the converter's command, e.g. "proposal-build ." — set when installed
allow_raw: false
```

Placeholders in `{braces}` are filled by the converter from this file.

## Section status

Front matter `status` moves `outline -> draft -> reviewed -> final`.
`proposal-format` and `proposal-release` read it; `final` means no `[[TBD]]`, every requirement answered, within page budget.
