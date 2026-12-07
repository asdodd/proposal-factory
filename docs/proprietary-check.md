# Proprietary check

We don't read proprietary information.
Before any file from outside is opened, extracted, rendered, copied into a repo or described, it is checked.
A hook enforces this in Claude Code: the agent can't skip it.
The check prints only labels (`MARKING`, `BODY`, `UNCHECKED`, `CLEAR`) and the names of the parts or pages that matched, never the text, so running it doesn't read the document.

## What it applies to

**Checked**: every file someone hands in, whatever the skill: Word, PowerPoint, Excel and Visio files, OpenDocument files, legacy `.doc`/`.ppt`/`.xls`/`.rtf`, PDFs, emails, images, and text, HTML or CSV files from outside.
That includes the solicitation, past proposals, résumés, decks, spreadsheets, attachments, and files inside a folder or zip.

**Not checked** (the word "proprietary" appearing in these means nothing):
- this kit's own files (`AGENTS.md`, `docs/`, `.claude/skills/`, `templates/`, `licenses/`): the kit always reads itself;
- a proposal repo's own Markdown and YAML, including `sources/extracted/`, which only holds files that already passed;
- the proposal's Word template, `templates/reference.docx` (its footer often carries our own legend);
- builds of the proposal (`build/`), and a reviewer's marked-up copy of one.
  A `.docx` in `reviews/_in/` counts as a marked-up build when its title (`docProps/core.xml`, which the converter writes) matches `proposal.yaml` `title`; otherwise it is checked.

The exact rules are in `hooks/proprietary-scope.conf`.

## How it is enforced

`.claude/settings.json` registers `hooks/proprietary-guard.py` as a Claude Code `PreToolUse` hook.
Before every `Read`, `Grep` and `Bash` call it:
1. works out the files the call would touch: the file read, the folder searched, and every existing path written in the shell command;
2. skips the ones `hooks/proprietary-scope.conf` exempts (the kit, the proposal's own text, template and builds, system folders);
3. checks the rest with `hooks/proprietary-check.sh`, caching each result by path, size and modification time so a file is checked once until it changes;
4. blocks the call if any file has a `MARKING`, is `UNCHECKED`, or has a `BODY` mention nobody has cleared, and tells the agent which files and where, never the text.

It also blocks the agent from changing the guard: writes to `hooks/` or `.claude/settings*.json`, and any command that mentions the clearances, the guard's state (`~/.config/proprietary-guard/`) or `proprietary-clear`.
The person changes those themselves.

The guard needs `python3` (standard library only); the check needs `unzip`, `awk`, `sed`, Poppler (`pdftotext`, `pdfinfo`), LibreOffice (`soffice`) for legacy formats, `ocrmypdf` for scanned PDFs, `tesseract` for images and `markitdown` for `.msg`.
A missing tool shows as `UNCHECKED`.

## Check up front

To see results before reading, for a file, a folder or several:

```
python3 -B hooks/proprietary-guard.py --scan <file-or-folder>... [--all]
```

It prints a count and the `MARKING`, `UNCHECKED` and uncleared `BODY` files (50 of each unless `--all`), or `CLEAR`.
The guard lets this command through and its results fill the cache.
To check one file by hand without the cache, `hooks/proprietary-check.sh <file>` prints its labels.

## Clearing a body mention

Only the person clears, in their own terminal (the script refuses to run inside an agent session, and the guard blocks the agent from running it):

```
hooks/proprietary-clear.sh <file> "why it is ordinary text"       # one file, by its SHA-256
hooks/proprietary-clear.sh --path '<glob>' "what this covers"     # every file whose full path matches
```

Clearances go to `~/.config/proprietary-guard/clearances.tsv` with who and when.
A file cleared by SHA-256 needs clearing again if it changes.
A `MARKING` or `UNCHECKED` file can't be cleared.

## What the result means

| Result | Meaning | Do |
|---|---|---|
| `MARKING` | "Proprietary" is in a slide master or layout, a header or footer (watermarks live there), document properties or a sensitivity label, the top or bottom three lines of a PDF page longer than eight lines, or an email's subject or label. | **Don't read it.** No opening, extracting, rendering, copying into a repo, summarizing or quoting. Tell the person the file name and where the marking is. Record it under "Declined" in `sources/INDEX.md` (file name, SHA-256, date, where marked) and don't store the original. |
| `BODY` only | The word is in the content (often harmless, e.g. an RFP telling offerors how to mark proprietary data). | Don't read it yet. Tell the person which parts or pages matched and ask whether it is a proprietary marking. A marking: decline as above. Ordinary text: the person clears it (below); then go ahead, and record `proprietary_check: body mention, cleared by <role> YYYY-MM-DD` in the extraction's front matter. |
| `UNCHECKED` | Part of the file couldn't be checked (encrypted, damaged, unknown type, tool missing, embedded object). | Don't read it. Tell the person what couldn't be checked; install the tool or get a readable copy, then check again. |
| `CLEAR` | No match. | Go ahead; record `proprietary_check: clear` in the front matter. |

The person can't waive a `MARKING` in chat.
If they believe the file is cleared for use, they supply a copy that no longer carries the marking (for example the released version), and that copy is checked like any other.

## Limits

The guard is a strong guard against slips, not a guarantee, so the rule in `AGENTS.md` still applies on its own:
- It reads text, not pictures: a marking drawn as an image can slip through.
- In a shell command it sees the paths written in it. A path hidden in a variable, built by a script, or inside a here-document is not seen.
- A folder named in a shell command is checked only when the command can read file contents (`grep`, `cat`, `find`, `markitdown`, `python` and similar); `cd`, `git -C`, `ls` and `cp` don't trigger it. Folders outside the kit with more than 2,000 files, and folders above the kit (`/`, your home folder), are not walked.
- It runs only in Claude Code. In another agent (Codex), follow the procedure by hand: `--scan` before reading, and the person clears.
- If the guard itself fails, it blocks the call (fails closed). If `python3` is missing, the hook can't run and Claude Code lets the call through, so keep `python3` installed.

If you see a proprietary marking on a rendered page or slide, stop, delete the extraction and the original from the working tree before anything is committed, and treat the file as `MARKING`.
