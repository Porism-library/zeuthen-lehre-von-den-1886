# Notes: ch19, Neunzehnter Abschnitt (PDF 425–449, printed 408–432)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, the reviews in `transcription/review/`
  and ch17.ptx, whose markup this entry follows (letter-spaced words as `<em>`, `<!-- Original: footnote N -->`
  before each `fn`, empty `<caption/>` on figures, `\cdot` for the product dot of segments, ß for ſs).
- Every page looked at once on its 150-dpi image beside the OCR; every display, inline fraction, doubtful
  word and the Greek read on zooms (in `zoom/`).
- The entry runs from the heading at the top of PDF 425 to "… bewahrt hat." at the top of PDF 449, above
  the heading "Zwanzigster Abschnitt." (ch20).
- Figures cropped (commands in manifest.md) and checked on zooms of the same boxes.
- `./scan validate`: clean, every reference has its target.
- Counts: 13 displays (2 numbered), 10 footnotes, 3 figures (as in manifest.md, per page).

## For the reviewer to check

1. **Numbered displays (1), (2) (PDF 439)**: `number="yes"`, so the build shows (19.1), (19.2) (book
   numbering); the printed labels are in `Original` comments, and the one reference, "Gleichung (2)", is an
   xref with custom text "(2)".
2. **a / α (PDF 438)**: in "x' = αz, wo α eine Konstante", "(ϰ − α²)z²" and "α² < ϰ" the letter has no stem
   and an open tail (Greek α); in "a²/4" on the same lines it has the stem and foot (Latin a).  Written so.
   Elsewhere (PDF 429, 430, 437) a is Latin.
3. **ϰ** throughout is `\varkappa`, λ (PDF 427) `\lambda`; ≦ on PDF 430 is `\leqq` (conventions).
4. **"1 =" (PDF 437)**: the display begins "1 = x²/pz = …", read on a zoom.
5. **Final dots of displays**: PDF 429 and 438 end their displays with a raised dot after the formula, read as
   a full stop.
6. **Italic, not letter-spaced (PDF 447)**: "und von Ebenen" is set in italic; written `<em>` with a comment.
7. **Letter-spacing** judged on the image: Kegelflächen, Euklid, Archimedes (425); falls (426); neue
   stereometrische Bedeutung (429); the long spaced runs on 430 ("die Richtung … voraussetzt", "die Lage …
   angeben", "eine andere … Konstruktion", "der Grenzbedingung … Schnitte", "der" included); Apollonius,
   Serenus, Tannery (431); Hyginus, Cantor, die Cylinderflächen, Blume, Lachmann, Rudorff and the title of the
   Feldmesser edition (432); Serenus, Archimedes, Euklid, the three Umdrehungs- words, um die erste Axe (433);
   kann, elliptischen Schnitte, Potenzsatzes (434); Berührungsebene (435); analytische Geometrie mit drei
   Dimensionen (439); Euklids Oberflächenörter, Heiberg, transscendenten, Hultsch, cylindrisch (440); falls,
   Pappus', ersten Hülfssatze, Tannery (441); was für, so großer, Euklid (444); den Ort für Punkte / deren
   Abstände … stehen (445, "zu bestimmen" between them is not spaced); Chasles, ersten (446); nicht,
   Archimedes (447).
8. **Faint marks kept at their sensible reading** (comments in the file): PDF 427 speck after "die"; 428 specks
   over "erhält" and "Dagegen"; 440 a blot between "man" and "schon", a speck after "wird"; 442 the mark after
   "sein können" looks like a full stop and is read as a comma; 447 speck after "specielles".
9. **Quotation marks**: „Phänomenen“ (425, 433), „vollständig und klar“ (431), „bewiesen sei“ (444), the quotation
   of Tannery's reading (441) are `<q>`; ‚gleichschenklig‘ (425) and ‚Konoide und Sphäroide‘ (446) are `<sq>`.
10. **Figure placement**: Fig. 10 (PDF 427) is printed inside the sentence "der diesem / parallel ist"; placed
    after that paragraph.  Fig. 73 (PDF 441) is set at the left of the quotation, which runs round it; placed
    after the quotation.  Fig. 10 is a repeat of ch2's Fig. 10 (PDF 69); the two references "Fig. 10" in this
    entry point to this repeat (`ch19-figure-10`), as ch17 did for its repeat of Fig. 13.
11. **Footnotes running over a page** (440→441, 442→443): each kept whole in its `fn`, with a comment where
    the next page begins inside it, and the main text's page comment where the text of that page begins.
12. **Book titles**: "Die Schriften der Römischen Feldmesser" (432, spaced), "Bulletin des Sciences math."
    (431, 441), "Litterargeschichtliche Studien über Euklid" (440) are `<pubtitle>`.  "Schrift über Konoide und
    Sphäroide", Euklid's "Optik", "Elementen" are not spaced or quoted and are left as plain words.
13. **Greek (PDF 440)**: τόπος πρὸς ἐπιφανείᾳ (iota subscript), τόποι, and in the footnote τόπος ἀναλυόμενος,
    as `<foreign xml:lang="el">`.
14. **Line numbers in small figures** in the Pappus citations (S. 258, 24; S. 260, 13–14; S. 362, 3; S. 260, 1;
    262, 16) written as ordinary numbers.

## What looks wrong in the original (confirmed on zooms, kept as printed with a comment)

- PDF 431: "einen Umdrehungskegel mit gegebenen Winkel" (for "gegebenem").
- PDF 432: "übrigensunmöglich" (no space).
- PDF 439: "die wie hier y genannt haben" (for "wir").
- PDF 441, footnote 2: "Ausg. v. Hultch" (for "Hultsch").
- PDF 442: "aufstelt" (for "aufstellt"); "daß er er den erwähnten … Ort" (doubled "er").
- PDF 443: "ein gegebene Richtung" (for "eine").
- PDF 432, footnote 1: "Feldmesser. herausg." (full stop, then lower case) and PDF 440 footnote "Hultsch. S. 258"
  (full stop for a comma) are kept without comment.

OCR errors corrected on the image (not misprints): "Gantor" → Cantor, "Gylinder" → Cylinder throughout,
"DC" → BC (PDF 432, "Die Punkte F' und G' liegen beziehungsweise auf BC und BD"), "hatle" → hatte, "Ruklids"
→ Euklids, "Hülissatz" → Hülfssatz, "S. 159— 191" → S. 189–191.

## References to other entries

- "im zweiten Abschnitt" (425, 426 twice) → `xref` ch2; "im folgenden Abschnitt" (434) → `xref` ch20.
- "Hülfssatz (S. 51)" (429): `<!-- XREF: ch2, page 51 (PDF 68), … -->` (ch2 not yet transcribed; the Hülfssatz
  stated at the foot of p. 51 with Fig. 10).
- Footnote "Vergl. Anhang 1." (431) → `xref` appendix-1 (custom text "Anhang 1").  The note is about
  Apollonius' preface to Book VI, which is `appendix-1-section-book-6`; a reviewer may prefer that target.
- Bracketed numbers [in 7], [in Satz 8 …], [in 11], [12, 13 und 14], [15–17], [in 3], "Satz 7 und 8", "Satz 9"
  are propositions of Archimedes' book on conoids and spheroids; "Satz 36" of Euklid's Optik: outside the book,
  left as plain text.

## Renumbered divisions

None.

## Conventions to add

- Greek α inside formulas (not only in Greek text) occurs in this entry (PDF 438), told from Latin a by the stem;
  the conventions entry "a / α" says formulas use Latin a unless inside Greek text, which does not hold here.
- Italic (not letter-spaced) emphasis in the prose (PDF 447) written as `<em>`, like letter-spacing.
