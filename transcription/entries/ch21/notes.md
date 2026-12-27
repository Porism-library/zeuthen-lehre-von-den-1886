# Notes: ch21, Einundzwanzigster Abschnitt (PDF 472–486, printed 455–469)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, the reviews in `transcription/review/`,
  and ch17.ptx/ch10.ptx for the book's markup (letter-spaced words as `<em>`, `<!-- Original: footnote N -->`
  before each `fn`, empty `<caption/>` on figures, `\cdot` for the product dot of segments, `(1)` references
  as `xref text="custom"`).
- Every page read on its 150-dpi image beside the OCR; mathematics, footnotes, letter-spacing and doubtful
  marks on zooms (in `zoom/`).  Prose from the OCR, corrected against the image; ß for the printed ſs ligature.
- The entry runs from the heading low on PDF 472 (after ch20's last paragraph and a rule) to "halte ich für
  unannehmbar." on PDF 486, above the rule and the heading "Zweiundzwanzigster Abschnitt." (ch22).
- Figures cropped (label "Fig. N." left out of each crop), boxes checked on zooms of the same area:
  Fig. 78 `./scan crop 479 236 262 164 94 78`; Fig. 79 `./scan crop 480 252 518 134 112 79`;
  Fig. 80 `./scan crop 481 247 458 137 138 80`.
- `./scan validate`: clean, every reference has its target.
- Counts: 10 displays (PDF 475: 1, 476: 1, 478: 1, 479: 1, 480: 1, 481: 3, 482: 2), two of them numbered
  (1), (2), with `number="yes"` (the build shows them chapter-prefixed); 8 footnotes (474: 1, 477: 1,
  478: 2, 479: 1, 483: 2, 485: 1); 3 figures.  No macros added.

## For the reviewer to check

1. **Figure placement**: Fig. 78 (PDF 479) and Fig. 80 (PDF 481) are printed inside sentences; Fig. 79 at
   the foot of PDF 480, inside a sentence that runs on to PDF 481.  Each is placed after the paragraph (or
   the paragraph-part) it interrupts, with a comment giving its printed position.  Fig. 80 is placed after
   "wenn GH ∥ KC." (PDF 482), where the paragraph ends.
2. **The two-line display on PDF 481** ("½x² − ½y² = Viereck OSMU = Rechteck ORMN, / da △NMU = △RSO.")
   is one `md` with two `mrow`s; the word "da", printed at the left margin, is `\text{da}\qquad` inside
   the second row.  The two-line display on PDF 482 is aligned on the second "=", as printed.
3. **Letter-spacing** judged on zooms: was, wie, wozu, geometrische, Entwicklung (473), historischen (473),
   Menächmus (474), Eratosthenes, Proklus, Geminus, Cantor, Demokritus (474 fn), die (475, "Schon die
   Thatsache"), the clause "es nicht als … Kenntnis besaß" (476), Hippokrates (476), geometrische,
   aufzustellen, Archytas, Eudoxus (477), Plato, wenn, Bretschneider (478 fn), Tannery, Allman (479 fn),
   halbe Parameter (482), „das Stück bis zur Axe“, drei, Cylinderschnitt (483), "sobald man nur auf die
   Idee kam danach zu fragen", Definition, "hieran sich anschließenden Benennungen" (484), Aristäus',
   einzigen (485), allen (486).
4. **Titles** as `<pubtitle>`: Vorlesungen (474 fn, 478 fn), Mémoires de la Société de Bordeaux (477 fn),
   Die Geometrie und die Geometer vor Euklid (478 fn), Bulletin des Sciences Math., Hermathena (479 fn),
   Litterargeschichtliche Studien über Euklid (483 fn), and the bracketed citation "[Über Konoide und
   Sphäroide 3 und anderswo]" (479).  Descriptive mentions in running prose ("der Schrift über Konoide und
   Sphäroide", "Euklids Kegelschnitte", "Aristäus' körperliche Örter", "Eutokius' Kommentar zu Archimedes'
   Schrift über die Kugel und den Cylinder") are left plain.  A judgment.
5. **"2me série"** (PDF 477 fn): the raised "me" is written on the line, with a comment.
6. **Greek word** θυρεός (PDF 483), read at 600 dpi, written as text (acute on the omicron).
7. **Glyphs**: the a of "p = a" (483), "½a" (481) and x² = ay, xy = ab (475) is Latin italic a (conventions).
   Parallel sign `\parallel` (478, 482); product dots "GP . PH" `\cdot`; radicals printed with a bar over
   the 2 are `\sqrt{2}`.
8. **Faint marks** (comments in the file): PDF 475, a raised speck after "ab" in display (1), read as no
   punctuation (the sentence continues "konstruierte"); PDF 476, a speck after "Das" ("Das Ziel"); PDF 477,
   a period-like speck after "konnte" ("so konnte man ruhig"); PDF 478 fn 1, the small worn mark after
   "unbillig" read as a comma (lower-case "unter" follows); PDF 480, the 8 of "Euklid II, 8" printed slanted
   and partly broken.
9. **OCR corrections confirmed on the image**: "Euklids" (474, OCR "Buklids"), "stereometrischen" (478, OCR
   "stereo-inetrischen"), "Erzeugenden" (483, OCR "Erzeugsenden"), "Kegelschnitte" (485, OCR
   "Kegelschnitie"), "S. 92—98" (474 fn, OCR "99—98"), "S. 422" (479 fn, OCR "8.492"), "T. II" (477 fn,
   OCR "T. I").

## What looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 473: "Rüchsicht" for "Rücksicht" (comment in the file).
- PDF 478: "mit den Spitze T" for "der Spitze" (comment in the file).
- PDF 477: "bei Archytas Lösung" without the apostrophe the entry uses elsewhere ("Archytas' Cylinder");
  comment in the file.
- PDF 478 fn 1: "daß Plato Archytas, Eudoxus und Menächmus" with no comma after "Plato"; kept without comment.

## References to other entries

- PDF 475 "in unserem zweiten Abschnitt" → `xref` ch2; "im zweiten und neunzehnten Abschnitt" → ch2, ch19;
  PDF 477 "im elften Abschnitt" → ch11; PDF 485 "im zweiten Abschnitt" → ch2.
- PDF 485 fn "Vergl. Anhang 2." → `xref` appendix-2 (as ch1 does for Anhang 1).
- "Euklid II, 8" (480), "[Über Konoide und Sphäroide 3 …]" (479) and the editions cited in footnotes are
  outside the book; left as text.  "Wie bereits früher angeführt" (476, Hippokrates) names no place.

## Renumbered divisions

None.

## Conventions to add

- A single word or phrase printed in a mathematical display beside the formula ("da" at the margin, "Viereck",
  "Rechteck") is `\text{…}` inside the `mrow`.
