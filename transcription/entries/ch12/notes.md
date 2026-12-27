# Notes: ch12, Zwölfter Abschnitt (PDF 275–300, printed 258–283)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, the ch1 review and the pilot
  ch1.ptx, whose markup this entry follows (letter-spaced words as `<em>`, `<!-- Original: footnote N -->`
  before each `fn`, empty `<caption/>` on figures, `number="yes"` on numbered displays).
- Every page was read on its 150-dpi image beside the OCR; mathematics and doubtful words on zooms
  (in `zoom/`).  Prose comes from the OCR, corrected against the image; ß for the printed ſs ligature.
- Eight figures cropped with `./scan crop`, named by their printed numbers (ch12-figure-43 … -50) and
  each checked on the crop.
- `./scan validate`: clean, every reference has its target.
- Counts in the file: 15 displays (PDF 276: 1, 281: 3, 285: 2, 290: 2, 291: 4, 292: 2, 299: 1, which
  agrees with the pages), 24 footnotes, 8 figures, 9 numbered display lines.

## Misprints in the original, kept as printed (each confirmed on a zoom)

- PDF 275, footnote 1, last lines: "werde ich ihm Verlauf" ("ihm" for "im").
- PDF 279, "verpflichlet gefühlt" (for "verpflichtet").
- PDF 289, "durch Kegleschnitte geschaffen".
- PDF 290, "deren Aflösbarkeit davon abhing".
- PDF 292, "die Gleichunge (3) und (5)" (the final n missing at the line end).
- PDF 275, footnote 1: "Apollonius Kegelschnitten" without an apostrophe (the page has none).

## For the reviewer to check

1. **Equation numbering (PDF 281, 290–292).**  The chapter numbers (1), (2) on PDF 281 and again
   (1), (2) on PDF 290 (the same two curves, restated), then (3), (4), (3'), (4'), (5).  Following the
   book rule, all nine have `number="yes"` and print as 12.1 … 12.9; the printed labels, primes included,
   are in the `Original` comments, and every "(n)" in the text is an `xref` to the display it means
   (the later "(1)", "(2)" to the second set, ch12-eq-3/-4).  The primes of (3'), (4') are not visible in
   the output.  If the book prefers hand labels here, `\tag{3'}` etc. would be the place.
2. **PDF 292, "die Gleichungen (3) und (4) zwei Hyperbeln"** and **PDF 295 "zwischen den Gleichungen
   (3) und (4)"**: the page prints the labels without primes, though the hyperbolas in z are (3'), (4').
   Kept as printed: the xrefs go to (3), (4) (ch12-eq-5/-6), with a comment.  "Die Hyperbel (4')" on
   PDF 292 goes to ch12-eq-8.
3. **PDF 285, first display**: a dot follows the first "=" ("=."), read as a stray mark and left out
   (comment in the file).
4. **Faint marks read as blemishes** (comments in the file): PDF 278, a comma-like mark between "Stück"
   and "von" and a speck between "Tannery" and its footnote mark; PDF 282, a speck between "gewesen" and
   "sein"; PDF 296, specks between "B" and "gehen", "von" and "k"; PDF 297/299, dots in "in dem . der",
   "von den . Veränderungen", "sie ·entstanden".
5. **Letter-spacing judged on the image**: emphasised spans on PDF 278 ("durch einen gegebenen Punkt …
   abgeschnitten wird"), 279, 297 ("solche Fälle zu entdecken … lösen lassen"), 299, 300; "Analysis" on
   PDF 285 is not spaced and is plain.  "a posteriori" (PDF 299) is italic, `<em>`.
6. **Titles**: journals and books printed without quotes are `<pubtitle>` (Zeitschr. f. Math. u. Phys.,
   Bulletin des Sciences mathématiques, Mémoires de l'Académie / de la Société de Bordeaux, Arithmetica
   universalis, Descartes' "Geometrie" on PDF 299); quoted ones `<q>` (Appendix de aequationum
   constructione lineari, "Archimedes' Wahlsätzen").  "Geometrie" as a pubtitle is a judgment.
7. **Small-type line numbers** in Hultsch citations ("270, 28–272, 4" PDF 275; "272, 12–14" PDF 284)
   written on the line, with a comment.  "2me série": raised ending written on the line.
8. **Greek** (PDF 275, 278, 288): νεύσεις, νεῦσις, στερεὰ, κύκλου, στερεοῦ, κύκλον, αἱ λαμβανόμεναι
   στερεαὶ νεύσεις, read on a 300-dpi zoom.
9. **Figure placement**: Figs. 43, 44, 47, 50 are set into the text with the lines running round them;
   each is placed after the paragraph it interrupts (Fig. 47 after the paragraph ending on PDF 288,
   Fig. 50 after the paragraph ending on PDF 299, Fig. 46 after the paragraph ending on PDF 286).

## References to other entries

- PDF 276, "(S. 111)": `<!-- XREF: ch5, page 111 (PDF 128), … -->` (ch5 not yet transcribed).
- PDF 289, "S. 21": `<!-- XREF: ch1, page 21 (PDF 38), the paragraph introducing the Diorismus -->`
  (ch1 has no `xml:id` on that paragraph).
- PDF 300, "(S. 211)": `<!-- XREF: ch10, page 211 (PDF 228), … -->`.
- Whole-entry references as `xref text="custom"`: "des folgenden Abschnittes" (PDF 275 fn) and
  "im folgenden Abschnitt" (PDF 296) → ch13; "im vorhergehenden Abschnitt" (PDF 295) → ch11;
  "unseren vierzehnten Abschnitt" (PDF 297) → ch14; "im zehnten Abschnitt" (PDF 300) → ch10.
- PDF 294, footnote 1, "die Anmerkung zu Beginn dieses Abschnittes" → xref to ch12-fn-hultsch-270.

## Renumbered divisions

None.

## Conventions to add

- Product dot "BD . DC" written `BD\cdot DC` (as the survey proposes).
- Polytonic Greek words in the prose as `<foreign xml:lang="el">`, also in a chapter title.
- Whole-chapter references in words ("im folgenden Abschnitt") as `<xref ref="chN" text="custom">`.

## Other

- A stray crop `assets/ch12-figure-1.pdf/.svg` (a first crop of Fig. 43 before I chose the printed
  numbers as names) is not used by the source; I have no command to delete it, so it should be
  removed by the worker.
