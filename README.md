# IZTECH (Izmir Institute of Technology) Master Thesis Template 

Following link provides necessary information for writing master/doctoral thesis according IZTECH rules and formats:
[IZTECH Master/Doctoral Thesis Writing Guide](https://lee.iyte.edu.tr/tezler-2)

This template follows the 2026 Thesis Writing Guide (Senate decision of 17.11.2026), its format checklist and the Graduate School's preliminary-pages sample. It is built on [Nuri Furkan Pala's IZTECH thesis template](https://github.com/nurifurkanpala/iztech-thesis-template) (MIT licence, see `LICENSE` and `CREDITS.md`). The sample content is a placeholder thesis; replace it with your own.

This is an unofficial template. Always check your PDF against the current guide and checklist.

## Where to write what

| File | Contents |
|---|---|
| `preferences.tex` | Everything you fill in: title, Turkish title, name, department, dates, abstract, Özet, keywords, acknowledgments, committee, and the switches below |
| `chapters/` | One file per chapter, included in `main.tex` |
| `chapters/appendices/` | `appendix_a.tex`, `appendix_b.tex`, …; set their number in `preferences.tex` |
| `chapters/curriculum_vitae.tex` | The CV, required for every thesis (no e-mail address or other contact details) |
| `preliminary_pages/` | Title, approval, abstract, Özet, acknowledgement and list pages; the symbol and abbreviation lists are filled in here |
| `references.bib` | The bibliography |
| `thesis_packages.tex` | The format rules of the guide, each marked with the guide or checklist item it implements |

## Switches in `preferences.tex`

- `\BibliographyPreferences`: `acs` (numbered, superscript citations) or `chicago` (author-date), the two styles the guide accepts.
- `\CDVersion`: `no` gives the bound copy. `yes` gives the copy for the compact disc: one-sided, with no blank pages and page numbers without gaps.
- Acknowledgments, dedication and preface pages; fourth and fifth committee members; co-supervisor; number of appendices (create `appendix_c.tex`, … if you need more than two).

## What the template applies

- **Page:** A4, 3.5 cm binding margin and 2.5 cm elsewhere, Times 12 pt, 1.5 line spacing, 1.27 cm paragraph indent and no space between paragraphs.
- **Printing:** double-sided printing from page 1. The Roman-numbered preliminary pages have blank backs. Chapters, the references, the appendices and the CV start on a right-hand page, after a numbered blank page if needed.
- **Page numbers:** centred at the bottom. No number on the title and approval pages; iii from the abstract; Arabic from chapter 1 to the end of the appendices; none on the CV.
- **Title and approval pages:** the title page at the positions of the guide's sample (title 18 pt bold capitals, single-spaced). The approval page in the institute's sample layout: each committee member on three lines with a signature line, the date centred under the signatures, and the head of department and the dean ("Dean of the Graduate School, İzmir Institute of Technology").
- **Abstract and Özet:** up to five keywords each.
- **Headings:** 16 pt bold capitals for chapters, at the top margin, with the guide's 2x1.5 spacing; 14 pt bold numbered headings "1.1." to three levels.
- **Contents and lists:** entries identical to the headings. The "Figure … Page" and "Table … Page" line is repeated on every page of the lists. List entries are in title case through the short caption: `\caption[Title Case Entry.]{Sentence-case caption.}`.
- **Floats:** table captions above and figure captions below, single-spaced, with no period after the number ("Table 1.1", "Figure 2.3"). Floats stand 2x1.5 lines from the text, and material larger than half a page gets its own page, centred. A table running over several pages ends each page with a bold "(cont. on the next page)" and continues under "Table A.1 (cont.)" (see Appendix A). For borrowed material, add "(Source: …)" with the citation at the end of the caption.
- **Text rules:** no text smaller than 9 pt in tables, figures and appendices; no single line of a paragraph at a page edge; no word hyphenated across two pages; every heading followed by at least two lines on its page.
- **Quotations and footnotes:** quotations of more than three lines in 10 pt, single-spaced and indented (Chapter 2 has an example). Footnotes in 10 pt below a 5 cm rule. With ACS the citation numbers are also superscripts, so use footnotes sparingly.
- **References:** every author listed, entries single-spaced with one blank line between them, and the text indented 1 cm. In ACS: "Journal Year, Volume (Issue), pages" and the DOI as https://doi.org/…
- **Appendices:** under APPENDICES, as APPENDIX A, APPENDIX B, …, listed in the contents.

## Building

Compile `main.tex` with pdfLaTeX and Biber, for example with `latexmk -pdf main.tex` (tested with TeX Live 2026). On Overleaf, upload the folder as a zip and keep the pdfLaTeX compiler. `IZTECH_Master_Thesis_Template_LaTeX.pdf` is the compiled example of the bound copy.

For printing, print the PDF double-sided, at actual size, and never with "skip blank pages", which would move the chapters to left-hand pages.
