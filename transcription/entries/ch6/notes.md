# Notes: ch6, Sechster Abschnitt (printed pp. 114-126, PDF 131-143)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, the survey, and ch2.ptx
  with its notes and review, so as to follow the book's practice (ß for the ſs ligature,
  Sperrdruck as `<em>`, chapter references as `xref text="custom"`, figures with empty
  captions, `\cdot` for a product dot, `\varkappa` for ϰ).
- Pass 1: manifest.md. Pass 2: prose from `./scan pagetext 131 143` checked against every
  page image; every display, the Greek, the letter-spaced passages and every doubtful word
  read on zooms (in `zoom/`). Pass 3: `./scan validate` is clean, and every reference has
  its target.
- Counts in ch6.ptx: 13 page comments (pp. 114-126), 15 displays (PDF 134: 4, 137: 4,
  140: 1, 141: 2, 142: 4, the same as on the pages), 4 footnotes, 3 figures (Fig. 25-27,
  cropped as assets/ch6-figure-25, -26, -27). No numbered equations.
- The entry begins at the heading "Sechster Abschnitt." partway down PDF 131 (the lines
  above it end ch5) and stops after "... zieht . . . ." on PDF 143, before "Siebenter
  Abschnitt.".
- No macros added to main.ptx.

## References to other entries

- `xref`: appendix-1 ("Anhang 1", PDF 131 fn), ch4 ("vierten Abschnitt", PDF 132 and 133),
  ch2 ("zweiten Abschnitt", PDF 133), ch7 ("nächsten Abschnitt", PDF 136), ch15 ("dem
  15ten", PDF 139), ch16 ("dem 16ten", PDF 139).
- XREF comments (targets in entries without an id at the place):
  - PDF 133 "S. 53": ch2, page 53 (PDF 70), the paragraph where the Newtonsche Satz is named
    the Potenzsatz (ch2.ptx's paragraph "Diese legt er auch an den Tag ...").
  - PDF 134 fn "vergl. d. Anm. S. 94": ch4, page 94 (PDF 111), the footnote there on the
    Umformungen in the third book (ch4 not yet transcribed).
- PDF 132 "wie die im ersten und zweiten Abschnitt": left without a link, with a comment.
  The sense is the theorems of Apollonius' first and second books (discussed in this book's
  ch3 and ch5), not this book's ch1 and ch2; a reviewer may prefer links to ch3/ch5 or none.

## Renumbered divisions

None.

## Looks wrong in the original (kept as printed; each confirmed on a zoom or the page image)

- PDF 132 "wie die im ersten und zweiten Abschnitt" (see above).
- PDF 136 "diesen Bestimmungen von Örtern nachspüren" (no "zu").
- PDF 136 "welche in 30—40 wieder aus dem Flächensatze abgeleitet worden" (sense: werden).
- PDF 138 "Der letzgenannte Satz" (for letztgenannte).
- PDF 138 "der Sehne DO": in Fig. 26 the horizontal chord through D ends at U, and O is the
  point where it crosses the axis; kept, with a comment.

## Faint or broken marks (sensible reading kept, with a comment)

- PDF 136: the Z in "die Endpunkte D und Z" is set in upright type; written `<m>Z</m>`.
- PDF 140: a speck after "welcher" ("welcher. durch AMP"); no punctuation written.
- PDF 142: "In dem den allgemeinen Sätzen": the n of "In" is broken (OCR "Ihı").
- PDF 139: the n of "im dritten Buch" is damaged; written "dritten".

## Judgments for the reviewer

1. Letter-spaced passages written `<em>` (PDF 132 "Flächensatzes", "zusammenfassendes
   Aussprechen", "allgemeinen Satzes"; 133 "Potenzsatz" and the whole statement "wenn man
   (Fig. 25) ... konstant ist", including the inline fraction and the figure reference; 134-135
   the three spaced descriptions of the ratio, the last running over the page turn; 136 the
   polar theorem "wenn man von einem Punkte ... harmonisch geteilt wird"; 139 "die
   Erzeugung", "durch eine bewegte Gerade", "Brennpunkte"; 140 "die Kegelschnitte als
   geometrische Örter ... Büscheln"; 142 "gleich"; 135 fn "Housel"). "Der Satz ist also
   bewiesen" (PDF 137) is only loosely justified, not spaced: plain.
2. The Potenzsatz (PDF 133) and the polar theorem (PDF 136) are stated inside running
   sentences, not set off as statements; they stay in the paragraph as `<em>`, not as
   `theorem` blocks.
3. Inline fractions: ZD·ZT/(ZE·ZK) (PDF 133), RC²/(RN·RM) (PDF 141) and CP·AQ/AC² (PDF 142)
   stand in lines of text: inline `<m>`.
4. Two-line displays (PDF 134 twice, PDF 141) are `md` with two `mrow`s and no alignment;
   the print centres the second line, not under a sign of the first.
5. The baseline dots of products (ZD . ZT, CP . AQ) and the raised dots between fractions
   (PDF 141, 142) are all `\cdot`; "4 EG²/BE² . BA . BC" (PDF 142) is `4\,\frac{..}{..}\cdot BA\cdot BC`.
6. "constans." in the display on PDF 140 is `\text{constans.}` as in ch2.
7. ϰ (PDF 141, 142) is the curly kappa of the conventions, written `\varkappa`.
8. "éinen" (PDF 133) keeps its stress accent, as ch1 and ch2 did.
9. Ranges of propositions ("1—15", "[18—20]", "30—40") are printed with a long dash; written
   `<ndash/>` as the other entries do. The chapter title keeps the `<mdash/>` the placeholder
   had.
10. The last sentence (PDF 143) ends with four spaced dots ". . . ."; written `<ellipsis/>.`,
    with a comment.
11. "Liouville" in the footnote on PDF 135 stands for the journal (Journal de Liouville):
    `<pubtitle>`. "Halleys Ausgabe" (PDF 137 fn) is descriptive: plain.
12. Greek "τόποι στερεοί" (PDF 131) is `<foreign xml:lang="el">`, read on a zoom (acute on
    the ό, acute on the final οί).
13. Figure placement: Fig. 25 after the paragraph it follows (PDF 133); Fig. 26 (top of PDF
    137) after the paragraph whose closing display stands below it; Fig. 27 (top of PDF 141,
    mid-sentence) after the paragraph ending with the two-line display. Descriptions name
    only what is drawn.

## Conventions to add

- `\triangle` for the printed triangle sign before a triangle's letters (PDF 134, 137).
- A range of proposition numbers printed with a long dash is `<ndash/>` (already the practice
  in other entries).

## Unreadable

Nothing.
