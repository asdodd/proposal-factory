# Word reference document

`reference.docx` holds every style the converter applies. Edit styles in Word, never in Markdown.

- Start from pandoc's default so style names match: `pandoc -o reference.docx --print-default-data-file reference.docx`, or from the company template.
- It must define: `Heading 1`–`Heading 4` (with the multilevel numbering if `numbering: auto`), `Body Text`, `First Paragraph`, `List Bullet` 1–3, `List Number` 1–3, `Caption`, `Footnote Text`, `TOC 1`–`TOC 3`, the table style named in `proposal.yaml` `styles.table_default`, and every style in `styles.paragraph` and `styles.character` (Win Theme, Callout, Quote, Requirement, Small Print, Requirement Ref).
- Boxes and shading for Win Theme and Callout are paragraph borders and shading on the style.
- Match the RFP: font, size, margins, line spacing, minimum figure/table font.
- List the styles it defines: `unzip -p reference.docx word/styles.xml | grep -o '<w:name w:val="[^"]*"'`.
- After any change, build a one-page test with each style before building the whole proposal.
