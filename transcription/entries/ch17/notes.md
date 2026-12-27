# Notes: ch17, Siebzehnter Abschnitt (PDF 401–410, printed 384–393)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, the reviews in `transcription/review/`
  and ch12.ptx, whose markup this entry follows (letter-spaced words as `<em>`, `<!-- Original: footnote N -->`
  before each `fn`, empty `<caption/>` on figures, `\cdot` for the product dot of segments).
- Every page read on its 150-dpi image beside the OCR; the mathematics, the footnotes and doubtful marks
  on zooms (in `zoom/`).  Prose from the OCR, corrected against the image; ß for the printed ſs ligature.
- The entry runs from the heading at the top of PDF 401 to the end of the paragraph on PDF 410, above
  the rule and the heading "Achtzehnter Abschnitt." (ch18).
- Fig. 13 cropped with `./scan crop 408 212 210 198 194 13` (label "Fig. 13." left out of the crop), checked
  on a zoom of the same box.
- `./scan validate`: clean, every reference has its target.
- Counts: 1 display (PDF 408; the page has one, the other formulas there are in the line), 4 footnotes
  (PDF 402: 1, 403: 2, 409: 1), 1 figure, no numbered items.

## For the reviewer to check

1. **Title (PDF 401)**: written as the scan prints it, "Apollonius' 6tes Buch" (raised "tes" written on the
   line), where the placeholder and the contents have "sechstes".
2. **OCR corrections confirmed on the image**: PDF 407 "Parabel [28]" (OCR "[25]"); PDF 403 "gemeinsam"
   (OCR "gemeinsan"); PDF 409 "gegebenen" (OCR "segehenen"), "gegebener" (OCR "cegebener").
3. **Faint marks read as blemishes** (comments in the file): PDF 403, a speck after "Mathematikern" and a
   speck over the a of "half man"; PDF 405, a short vertical mark between "früher" and "behandelt", and an
   apostrophe-like speck before "Geraden".
4. **Letter-spacing** judged on the image: Archimedes' (402), Euklids, praktischen (403), alle, Satz,
   Archimedes (404), Apollonius (405, 406, 409), alle (407), geraden (409).
5. **Book titles** printed letter-spaced and without quotes, written as `<pubtitle>`: PDF 402 "Buch über
   Konoide und Sphäroide" (after `<em>Archimedes'</em>`; the whole run is spaced, and "Buch" is kept inside
   the title), PDF 405 Eratosthenes' "Örter für Mittelgrößen" ("Eratosthenes'" is not spaced).  A judgment.
6. **Single low quotes** ‚ähnlich‘, ‚gemeinsamen‘, ‚Ähnlichkeit‘ (PDF 403–404) are `<sq>`; „Figuren“
   (PDF 404, 405) is `<q>`.
7. **Glyphs**: the a in y² = px + ax² (PDF 406) and in p/a (PDF 408) is Latin italic a (stem with foot,
   conventions.md).  The parallel sign in "AD ‖ TZ" (PDF 408) is `\parallel`.  Product dots "CD . DB",
   "AD . DE" are `\cdot`.
8. **Fig. 13 placement**: printed at the top of PDF 408 inside a sentence ("so / wurde"); placed after that
   paragraph (which ends "für die Ellipse immer."), with a comment.  It is a repeat of ch3's Fig. 13
   (PDF 83); both references to "Fig. 13" in this entry point to this repeat (`ch17-figure-13`).
9. **Bracketed numbers** [Def. 2], [11], [12], [28]–[33] and "Satz 13" are Apollonius' Book VI propositions,
   outside the book; left as plain text.
10. **"Vorrede zum 6ten Buche" (PDF 402) and "Vorrede zum fünften Buch" (PDF 405)** name Apollonius' prefaces,
    which Anhang I prints (`appendix-1-section-book-6`, `appendix-1-section-book-5`); the text does not cite the
    Anhang, so they are left as plain words.  A reviewer may prefer an xref.

## What looks wrong in the original

Nothing confirmed.  (PDF 402 "die für besondere Untersuchungen bestimmten letzten Büchern" has the dative
"Büchern" after "unter die"; it is printed so and kept without comment.)

## References to other entries

- PDF 402 "im dreizehnten Abschnitt" → `xref` ch13; PDF 405 "im siebenten Abschnitt" → ch7, "im vierzehnten
  Abschnitt" → ch14; PDF 406 "im dritten Abschnitt" → ch3.
- PDF 409, footnote "Vergl. S. 74.": `<!-- XREF: ch3, footnote 1, page 74 (PDF 91), … -->` (ch3 not yet
  transcribed; the footnote there explains why Fig. 13 was kept and refers forward to this Abschnitt).

## Renumbered divisions

None.

## Conventions to add

- Letter-spaced book titles without quotes: `<pubtitle>` (as here), the name of the author before them `<em>`
  if spaced.
