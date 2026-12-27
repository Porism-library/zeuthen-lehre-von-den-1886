# Notes: ch22, Verfall der griechischen Geometrie; Ausblick auf die spätere Entwickelung und Bedeutung der Lehre von den Kegelschnitten

Printed pages 469–498, PDF 486–515.  File: `source/entries/ch22.ptx`.

## What was done

- Read the job, SKILL.md, scans.md, pitfalls.md, identifiers.md and `conventions.md`; took ch18 and
  ch10/ch11 as the model for house style (`<em>` for letter-spaced words, `pubtitle` for titles
  printed without quotes, page comments inside a word split across pages, footnote comments).
- Pass 1: `manifest.md`.
- Pass 2: prose from the OCR (`./scan pagetext`) checked against every page image.  Mathematics and
  doubtful words checked on zooms (in `zoom/`).  Each letter-spaced (Sperrdruck) word was found on
  the page image, since the OCR does not show the spacing.  One page comment at the start of each
  printed page, 30 in all (469–498).  The chapter begins at the heading on PDF 486 (after ch21's
  last paragraph) and ends at the rule on PDF 515.
- Pass 3: `./scan validate`: "validation: clean", "references: every one has its target".
- Counts: 0 displays (none printed: all mathematics is inline, including the integrals with limits
  on PDF 509), 0 figures, 15 footnotes (PDF 487, 491, 492, 493, 494, 498 ×2, 499, 501, 506, 507,
  508, 509 ×2, 510), 0 numbered items, no macros added.

## Cross-references

- PDF 490 "im ersten Abschnitt" and PDF 495 "am Schlusse des ersten Abschnittes" → `xref ref="ch1"`
  with the printed words as custom text.
- PDF 501 "im elften Abschnitt" → `xref ref="ch11"`.
- No page references.  "Hülfssatz 3 zum dritten Buch", "Satz 50 des ersten Buches", "Hülfssatz 8"
  (PDF 494), "7–11 zum zweiten Buch, 12 zum dritten" (PDF 495) cite Pappus' lemmas and Apollonius,
  which are outside the book, so they stay plain text.

## Renumbered divisions

None.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 492 (p. 475): "Hülfssäten" (zoom `p492hs`).
- PDF 494 (p. 477): "derjenigeu": the last letter is printed as a u, a turned n (zoom `p494der`).
  Kept as printed, with a comment.

## Faint marks (kept at their sensible reading, with a comment)

- PDF 491, footnote: "bekannt war, bevor": the mark after "war" prints as a dot (zoom `p491fn`).
  Read as a comma whose tail did not print.
- PDF 498, footnote 1: a speck before "Brahmagupta" ("von ·Brahmagupta") is ignored.

## Judgments for the reviewer

1. **PDF 489, first line.**  "entbehrten, die wir in" looks slanted on the scan (zoom `p489top`).
   The letter forms are roman, so I take it for a warp of the page, not italic, and it is not
   marked.
2. **Italic Latin terms, PDF 502.**  latus, quadratum, cubus, planum, solidum, quadrato-quadratum,
   etc. are printed in italic.  They are written `<em>`, one per term, with the commas outside.
   Italic titles (Cantors *Vorlesungen* PDF 498, *Traité des Propriétés projectives* PDF 513,
   *Éléments de Calcul infinitésimal* PDF 515) are `pubtitle`.  Roman titles in footnotes
   (Vorlesungen, Revue Critique, Bulletin des Sciences Math., Tidsskrift for Mathematik,
   Geometria, Exercitationes geometricae sex, Histoire des Sciences Mathématiques et Physiques,
   Die irrationalen Quadratwurzeln …, Zur Geschichte der Mathematik) and Newton's Principia
   (PDF 511, roman) are also `pubtitle`, following conventions.md.
3. **Where long letter-spaced passages begin and end.**  PDF 503: the spaced passage is taken to
   begin at "Anwendung", not at the "die" before it at the line's end.  That "die" looks hardly
   spaced at all (zoom `p503sperr`).  In "die vierte Proportionale … suchen" the "die" is spaced
   and is included.  PDF 501: "einer Lösung der kubischen Gleichungen" is one spaced run.
   PDF 511: in „Theorem von Newton“ the words are spaced inside the quotes: `<q><em>…</em></q>`.
4. **PDF 507: "Kurve nᵗᵉʳ Ordnung"**: the raised "ter" is written on the line, as ch18 does with
   ordinal endings: `<m>n</m>ter`.
5. **PDF 509: "(1² + 2² + …. + n²)"** is printed with four dots (zoom `p509sum`).  They are written
   as four spaced dots, as ch18 did on PDF 423, with a comment.
6. **PDF 492, footnote: "2ᵐᵉ série"**: the raised "me" is written on the line ("2me"), with a
   comment.
7. **Stress accents** "éiner" (PDF 487, 507 fn), "éinem" (489), "auféinmal" (497) are kept as
   printed (zoom `p497einmal`).  Abû'l Wafâ (499) and Al Mâhânî (501) were checked at 600 dpi.
8. **Footnotes that cross a page.**  The footnotes of PDF 508 and 509 (2) run on at the foot of the
   next page.  Each `fn` holds its whole text, with a plain comment where it continues.  The page
   comment stays in the main text, at the place where that page's text begins (PDF 509 at the
   first integral, PDF 510 in "Be|wunderung").
9. **Footnote after a closing quote (PDF 487).**  The mark ¹) follows „Zeitalter der Epigonen“, so the
   `fn` comes straight after the `q`.
10. **Spellings that vary as the page prints them**: "Entwickelung" and "Entwicklung" (both occur,
    e.g. PDF 505 and 507), "Keppler", "brittischen", "kontrolieren", "in sofern", "Wieviel neues".
    All are as printed.

## Conventions to add

- Italic Latin technical terms in the prose (Vieta's latus, quadratum, …) are `<em>`.
- Raised letters after a number or a mathematical symbol ("nᵗᵉʳ", "2ᵐᵉ") are written on the line.
- Four printed dots in a sum are written `.\,.\,.\,.` (as in ch18).
