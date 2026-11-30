# Supreme Court of New Hampshire (nh): brief on the merits

- Court: `nh`, Supreme Court of New Hampshire (`courts/first-circuit/new-hampshire/state/supreme-court/`).
- Doc type: `brief-on-the-merits`, the principal merits brief (SCR 16(3)). The template is the shared document model (`lib/typst/xdoc.typ`) driven by `typst/layout.yaml`; `latex/` is generated from the same file (`fb engines gen`).
- Exemplar: `usage/FILED-EXAMPLE-brief-on-the-merits.pdf`, the defendant's brief in No. 2024-0396 (filer and URL in `usage/SOURCE.md`).
- Sample: `usage/INPUT-brief-on-the-merits.md`, transcribed from the exemplar's brief pages (cover through certificate of service; the addendum of decisions below is not transcribed).
- Status: typst and latex stamps were already on master before this README; docx is BLOCKED (see `eval.yaml`). Only one filer's exemplar, so tier 2 cannot be finished (see Known gaps). Not reviewed by a human; `court.json` untouched.

## Files

| Path | What |
|---|---|
| `typst/main.typ` | Entry point; reads `--input sample=...`, splits the frontmatter, calls `nh-brief-on-the-merits`. |
| `typst/nh-brief-on-the-merits.typ` | Declares the face (Times New Roman, Liberation Serif) and hands `layout.yaml` to `xdoc`. |
| `typst/layout.yaml` | The whole layout as data: size, line pitch, margins, page numbers, footnotes, quotations, headings, cover, contents, authorities, closing. Every number carries its `NH-*` requirement ID from `../rules.md`. |
| `latex/template.tex`, `latex/xdoc.lua` | LaTeX engine, generated from `typst/layout.yaml`. |
| `eval.yaml` | Folder overrides: `cross_engine: report` and why docx is BLOCKED. The court's `../eval.yaml` sets 13 pt and 108 pt margins for the default checks. |
| `usage/FILED-EXAMPLE-brief-on-the-merits.pdf` | The filed exemplar (74 pages, text layer present). |
| `usage/SOURCE.md` | Filer, case, docket, source URL and sha256 of the exemplar. |
| `usage/INPUT-brief-on-the-merits.md` | The markdown sample (frontmatter contract below). |
| `usage/OUTPUT-brief-on-the-merits.typst.pdf` | From the repository root: `bash tools/render.sh courts/first-circuit/new-hampshire/state/supreme-court/brief-on-the-merits usage/INPUT-brief-on-the-merits.md` (44 pages, US letter). The wrapper uses Bash options, so run it with `bash`, not `sh`. |
| `usage/OUTPUT-brief-on-the-merits.latex.pdf` | The same sample through the latex engine. |

## Governing rules

Primary source: Rules of the Supreme Court of the State of New Hampshire, Rule 16, as posted on the court's site; read from the archived copy cited in `../rules.md` (<https://web.archive.org/web/20251115205141/https://www.courts.nh.gov/rules-supreme-court-state-new-hampshire>; the live courts.nh.gov page returns HTTP 403 to non-browser clients). The text quoted or paraphrased below was re-read on 2026-11-28. Electronic filing: SCR-EF Rule 11 (URL in `../rules.md`).

| Rule | Requirement | Where the template uses it |
|---|---|---|
| SCR 16(1) | 8½ by 11 paper; "a minimum margin of one and one-half (1½) inch on all sides" (NH-FORM-001, -002) | `margin: 108` on all four sides; US letter page |
| SCR 16(11) | "standard size typewriter characters or size 13 font", one side of each leaf (NH-FORM-003) | `size: 13`; footnotes also 13 pt (`footnote.size`) |
| SCR 16(11) | "The lines of text shall be spaced at a setting of 1.5"; text left-aligned (NH-FORM-004) | `pitch.body: 22.45` (Word's 1.5 lines at 13 pt) for body, headings, quotations and the contents and authorities tables; body not justified |
| SCR 16(11) | Pages numbered in sequence from the cover as page 1, Arabic numerals, contents and authorities included; the cover's number may be suppressed (NH-FORM-005) | `page_number: {align: center, from: 2}` |
| SCR 16(11) | Briefs other than replies: 9,500 words, exclusive of the table of contents, tables of citations and any addendum. In a cross-appeal, the moving party's opening and answering briefs stay at 9,500 words and the cross-appellant's opposing brief may run to 14,000 words, with the same exclusions (NH-FORM-006) | Not counted by the template; the filer states the count (the sample's conclusion states about 9,230 words). See Known gaps |
| SCR 16(2) | Cover: court and docket number; case title; nature of the proceeding and court below; document title; names, addresses and NH Bar identification numbers of counsel; name of counsel to argue (NH-COVER-001) | `cover` blocks: `court`, `docket`, `case_title`, `proceeding`, `title`, `filed_by`, `counsel`, `argument` |
| SCR 16(1); SCR-EF 11(b) | Cover colors (blue for the appealing party) apply to paper briefs; colored-cover and binding rules do not apply to electronic filings (NH-COVER-002, NH-ELEC-001) | Not produced (white PDF) |
| SCR 16(3)(a)-(h) | Order: table of contents with page references and a table of authorities; questions presented; provisions involved; statement of the case and facts; summary of argument; argument; conclusion stating the relief sought; oral-argument statement; decisions below (NH-SEC-001) | `contents` and `authorities` on their own pages after the cover; the body sections come from the markdown in the filer's order |
| SCR 16(3)(b) | Each question presented cites where the issue was raised (NH-SEC-002) | Filer's text (the sample: "All issues raised in interlocutory statement.") |
| SCR 16(3)(i) | Certification on decisions below, immediately before the signature line (NH-SEC-003) | `closing`: every certificate that is not `type: service` prints before the signature block, never split |
| SCR 16(10) | Party's and lawyer's names at the end; lawyer signs; certificate of service on other counsel (NH-SIG-001, NH-CERT-001) | `closing`: date, "Respectfully submitted,", `/s/ {signature.signer}`, `signature.lines`; then the `type: service` certificate |

## Frontmatter contract

| Key | Required | What |
|---|---|---|
| `title` | yes | Document title on the cover (e.g. `BRIEF FOR THE DEFENDANT`). |
| `court` | yes | Court name, one list item per cover line. |
| `docket` | yes | Docket number line. |
| `case_title` | yes | Caption, one list item per line. |
| `proceeding` | yes | Nature of the proceeding and the court below. |
| `filed_by` | no | A "filed by" line under the title. |
| `counsel` | yes | List of `{names: [...], lines: [...]}`; names include the NH Bar number. Printed two to a row. |
| `argument` | no | Oral-argument line on the cover (put the name of arguing counsel here, SCR 16(2)(f)). |
| `date` | no | Date above "Respectfully submitted,". |
| `signature` | yes | `{party: [...], signer, lines: [...]}`. |
| `certificates` | no | List of `{type, heading, text, lines?, signer?}`; `type: service` prints after the signature, any other type before it. |
| `authorities` | for a TOA | Map of key to `{kind, cite, sort}`, `kind` one of `cases`, `statutes`, `rules`, `other`; the body marks each citation `[text](toa:key)`. |

## Page review (Gate 2)

Reviewed 2026-11-28: every page of `usage/OUTPUT-brief-on-the-merits.typst.pdf` (sha256 `f9984cd8c9142d6f250d082b6799046f437aad398b0c02d30b29ac12f953be24`) rasterized at 55 dpi with `pdftoppm` and viewed, 44 of 44, beside the exemplar where the content pairs. Embedded fonts (`pdffonts`): Times New Roman regular, bold, italic and bold italic only.

| Page | Content | Result |
|---|---|---|
| 1 | Cover | ACCEPTED: every SCR 16(2) field the sample carries is present and fits one page. The exemplar draws rules above and below the proceeding and around the title and sets counsel at the right; with one filer this is tier 3. |
| 2 | Table of contents | ACCEPTED: page column aligned. Where a wrapped heading ends close to the page column (entries I and III.), the leader shrinks to one or a few dots; legible, cosmetic. |
| 3-5 | Table of authorities (Cases, Statutes, Rules, Other Authorities) | PASS. Page lists right-aligned; "passim" for six or more pages; no page reference alone on a line. |
| 6 | Questions presented; Text of relevant authorities | PASS. |
| 7 | Authorities (end); Statement of the case and facts | PASS. |
| 8 | Facts; footnote 1 | PASS. Footnote at 13 pt, single-spaced, on the page of its reference. |
| 9-10 | Facts; Summary of the argument (numbered list) | PASS. |
| 11 | Summary (end); Argument heading; heading I; block quotation | PASS. |
| 12-14 | Argument I; footnotes 2-5 | PASS. |
| 15-20 | Argument I | PASS. |
| 21 | Argument I (end of introduction) | OPEN: the page ends about 40% empty because heading A. and the block quotation after it move together to page 22. The exemplar sets heading A. under the same text on its p. 27. Pagination is decided in `lib/typst/xdoc.typ` (shared), not in this folder. |
| 22 | Heading A.; quotations of RSA 632-A:2 and RSA 626:6 | PASS. |
| 23-30 | Argument I.A; footnotes 6-7 | PASS. |
| 31 | I.A (end); heading B.; footnote 8 | PASS. |
| 32-34 | Argument I.B | PASS. |
| 35 | Heading II | PASS. |
| 36-39 | Argument II | PASS. |
| 40 | Argument II (end); heading III | PASS. |
| 41-42 | Argument III; block quotation | PASS. |
| 43 | Conclusion (relief, oral-argument request, decisions-below statement, word-count statement) | PASS. |
| 44 | Date, signature block, certificate of service | PASS. |

Tier-2 findings: page 21 (OPEN, owned by the shared library), pages 1 and 2 (ACCEPTED, as stated above).

## Known gaps

1. Only one filed exemplar (one filer). EVAL-LOOP requires 2 or 3 exemplars from different filers to finish tier 2, so the tier-2 judgments above are provisional.
2. Page 21: a heading followed by a block quotation moves to the next page as a unit and leaves a large gap. The fix belongs in `lib/typst/xdoc.typ`, which a unit PR may not change.
3. The word limits (SCR 16(11): 9,500 words; 14,000 for a cross-appellant's opposing brief) are not counted or enforced by the template; the default checks have no word-count check.
4. The cover has no separate field for the name of counsel to argue (SCR 16(2)(f)); the filer writes it in `argument`.
5. The addendum of decisions below (SCR 16(3)(i)) is not transcribed in the sample.
6. docx: BLOCKED (reason in `eval.yaml`).
