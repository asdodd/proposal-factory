# Proprietary check

We don't read proprietary information.
Before any file from outside is opened, extracted, rendered, copied into a repo or described, run the check below on it.
The check prints only labels (`MARKING`, `BODY`, `UNCHECKED`, `CLEAR`) and the names of the parts or pages that matched, never the text, so running it doesn't read the document.

## What it applies to

**Checked**: every file someone hands in, whatever the skill: Word, PowerPoint, Excel and Visio files, OpenDocument files, legacy `.doc`/`.ppt`/`.xls`/`.rtf`, PDFs, emails, images, and text, HTML or CSV files from outside.
That includes the solicitation, past proposals, résumés, decks, spreadsheets, attachments, and files inside a folder or zip.

**Not checked** (the word "proprietary" appearing in these means nothing):
- this kit's own files (`AGENTS.md`, `docs/`, `.claude/skills/`, `templates/`, `licenses/`): the kit always reads itself;
- a proposal repo's own Markdown and YAML, including `sources/extracted/`, which only holds files that already passed;
- the proposal's Word template, `templates/reference.docx` (its footer often carries our own legend);
- builds of the proposal (`build/`), and a reviewer's marked-up copy of one.
  Treat a file as a marked-up build only when the person says it is one and its title matches the proposal: `unzip -p <file> docProps/core.xml | grep -o '<dc:title>[^<]*'` against `proposal.yaml` `title`.
  The converter writes the title there; if it doesn't match, check the file.

## Run it

Set `f` to the file, then run the block as it is.
It needs `unzip`, `awk`, `sed`, Poppler (`pdftotext`, `pdfinfo`), LibreOffice (`soffice`) for legacy formats, `ocrmypdf` for scanned PDFs, `tesseract` for images and `markitdown` for `.msg`; a missing tool shows as `UNCHECKED`.
It works in bash 3.2 (macOS) and later.
Legacy binary formats are converted to OOXML in scratch space first; because a conversion can drop text, the raw file is also searched, and a hit there that the conversion lost shows as `BODY`.

```bash
f='path/to/incoming/file'
t=$(mktemp -d); : > "$t/out"
hit() { grep -qi proprietary "$1" || tr -d '\n' < "$1" | sed 's/<[^>]*>//g' | grep -qi proprietary; }
pages() { awk 'BEGIN{RS="\f"} {k=0; n=split($0,L,"\n"); for(i=1;i<=n;i++) if(L[i]~/[^[:space:]]/) G[++k]=tolower(L[i]);
  m=0; b=0; for(i=1;i<=k;i++) if(G[i]~/proprietary/){ if(k>8 && (i<=3||i>k-3)) m=1; else b=1 }
  if(m) print "MARKING: page " NR " (top or bottom lines)"; else if(b) print "BODY: page " NR; delete G}' "$1"; }
zipdoc() {
  unzip -Z1 "$1" > "$t/list" 2>/dev/null || { echo "UNCHECKED: $2 is not a readable zip (encrypted or damaged)"; return; }
  grep -E '\.xml$' "$t/list" | grep -v '^\[' | while read -r p; do
    unzip -p "$1" "$p" > "$t/part" 2>/dev/null
    case "$p" in
      ppt/slideMasters/*|ppt/slideLayouts/*|ppt/notesMasters/*|ppt/handoutMasters/*|word/header*|word/footer*|docProps/*|customXml/*|styles.xml|meta.xml)
        hit "$t/part" && echo "MARKING: ${2:+$2 }$p" ;;
      xl/worksheets/*)
        if grep -Eio '<(odd|even|first)(Header|Footer)>[^<]*' "$t/part" | grep -qi proprietary; then echo "MARKING: ${2:+$2 }$p (print header/footer)"
        elif hit "$t/part"; then echo "BODY: ${2:+$2 }$p"; fi ;;
      *) hit "$t/part" && echo "BODY: ${2:+$2 }$p" ;;
    esac
  done
  grep -E '/embeddings/' "$t/list" | while read -r p; do
    case "$p" in
      *.docx|*.xlsx|*.pptx|*.docm|*.xlsm|*.pptm) mkdir -p "$t/e"; unzip -p "$1" "$p" > "$t/e/x"; zipdoc "$t/e/x" "$2>$p" ;;
      *) echo "UNCHECKED: $2 embedded object $p" ;;
    esac
  done
}
lc=$(printf %s "$f" | tr 'A-Z' 'a-z')
{ case "$lc" in
  *.docx|*.docm|*.dotx|*.pptx|*.pptm|*.potx|*.ppsx|*.xlsx|*.xlsm|*.xltx|*.vsdx|*.odt|*.odp|*.ods) zipdoc "$f" "" ;;
  *.doc|*.dot|*.rtf|*.ppt|*.pps|*.pot|*.xls|*.xlt)
    case "$lc" in *.pp?|*.pot) to=pptx ;; *.xl?) to=xlsx ;; *) to=docx ;; esac
    soffice --headless --convert-to "$to" --outdir "$t/c" "$f" >/dev/null 2>&1
    c=$(ls "$t/c"/*."$to" 2>/dev/null | head -1)
    if [ -n "$c" ]; then zipdoc "$c" ""; else echo "UNCHECKED: soffice could not convert it"; fi
    { strings "$f"; strings -el "$f"; } 2>/dev/null | grep -qi proprietary && echo "BODY: found in the raw file; location unknown" ;;
  *.pdf)
    { pdfinfo "$f"; pdfinfo -meta "$f"; } > "$t/meta" 2>&1; hit "$t/meta" && echo "MARKING: PDF metadata"
    pdftotext -layout "$f" "$t/p.txt" 2>/dev/null || echo "UNCHECKED: pdftotext failed (encrypted?)"
    if [ -s "$t/p.txt" ] && grep -q '[[:alnum:]]' "$t/p.txt"; then pages "$t/p.txt"
    elif ocrmypdf --sidecar "$t/ocr.txt" "$f" "$t/ocr.pdf" >/dev/null 2>&1; then pages "$t/ocr.txt"
    else echo "UNCHECKED: no text layer and OCR unavailable"; fi ;;
  *.eml)
    sed '/^[[:space:]]*$/q' "$f" | grep -Ei '^(subject|sensitivity|msip_labels|x-[a-z-]*classification)' | grep -qi proprietary && echo "MARKING: email header"
    grep -qi proprietary "$f" && echo "BODY: email (body or attachment); save attachments and check each" ;;
  *.msg)
    if markitdown "$f" > "$t/m.md" 2>/dev/null; then
      grep -Ei '^[*# ]*subject' "$t/m.md" | grep -qi proprietary && echo "MARKING: email subject"
      grep -qi proprietary "$t/m.md" && echo "BODY: email; save attachments and check each"
    else echo "UNCHECKED: markitdown unavailable"; fi ;;
  *.png|*.jpg|*.jpeg|*.tif|*.tiff|*.gif|*.bmp)
    if tesseract "$f" "$t/ocr" >/dev/null 2>&1; then hit "$t/ocr.txt" && echo "BODY: text in image"
    else echo "UNCHECKED: tesseract unavailable"; fi ;;
  *.txt|*.md|*.csv|*.tsv|*.html|*.htm|*.xml|*.json|*.yaml|*.yml) hit "$f" && echo "BODY: text file" ;;
  *) echo "UNCHECKED: no check for this file type" ;;
esac; } >> "$t/out"
if [ -s "$t/out" ]; then sort -u "$t/out"; else echo "CLEAR"; fi
rm -rf "$t"
```

For a folder, run it once per file (`find <folder> -type f`); for a `.zip`, unzip it to a scratch folder outside the repo first.
For OOXML, `slideN.xml` is the slide's internal number, which usually but not always matches its position.

## What the result means

| Result | Meaning | Do |
|---|---|---|
| `MARKING` | "Proprietary" is in a slide master or layout, a header or footer (watermarks live there), document properties or a sensitivity label, the top or bottom three lines of a PDF page longer than eight lines, or an email's subject or label. | **Don't read it.** No opening, extracting, rendering, copying into a repo, summarizing or quoting. Tell the person the file name and where the marking is. Record it under "Declined" in `sources/INDEX.md` (file name, SHA-256, date, where marked) and don't store the original. |
| `BODY` only | The word is in the content (often harmless, e.g. an RFP telling offerors how to mark proprietary data). | Don't read it yet. Tell the person which parts or pages matched and ask whether it is a proprietary marking. A marking: decline as above. Ordinary text: go ahead, and record `proprietary_check: body mention, cleared by <role> YYYY-MM-DD` in the extraction's front matter. |
| `UNCHECKED` | Part of the file couldn't be checked (encrypted, damaged, unknown type, tool missing, embedded object). | Don't read it. Tell the person what couldn't be checked; install the tool or get a readable copy, then check again. |
| `CLEAR` | No match. | Go ahead; record `proprietary_check: clear` in the front matter. |

The person can't waive a `MARKING` in chat.
If they believe the file is cleared for use, they supply a copy that no longer carries the marking (for example the released version), and that copy is checked like any other.

The check reads text, not pictures: a marking drawn as an image can slip through.
If you later see a proprietary marking on a rendered page or slide, stop, delete the extraction and the original from the working tree before anything is committed, and treat the file as `MARKING`.
