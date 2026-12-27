# Notes: ch18, Apollonius' siebentes und achtes Buch; die Längen konjugierter Durchmesser

Printed pages 393–407, PDF 410–424.  File: `source/entries/ch18.ptx`.

## What was done

- Read the job, SKILL.md, scans.md, pitfalls.md and `conventions.md`; used ch13 and ch10 as
  the model for house style (empty figure captions, `xref text="custom"` for "Fig. N" and
  "(N)", `<em>` for letter-spaced words, ordinal endings on the line, hand tags in `mrow`).
- Pass 1: `manifest.md`.
- Pass 2: prose from the OCR checked against every page image; all mathematics read from
  300-dpi zooms (600 dpi for doubtful words), zooms in `zoom/`.  Page comments at each
  printed page start.  The chapter begins below the rule after ch17's last paragraph on
  PDF 410 and ends at the rule at the foot of PDF 424.
- Two figures cropped without their "Fig. N." labels: `assets/ch18-figure-70` (PDF 411) and
  `assets/ch18-figure-71` (PDF 418), each with a `description`.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Counts: 25 displays (by PDF page: 411: 1, 412: 3, 413: 6, 414: 4, 415: 4, 417: 1, 418: 5,
  419: 1, the same as the pages), 2 figures, 3 footnotes, 2 numbered equations ((1), (2) →
  18.1, 18.2), 3 hand-tagged lines ([8], [9], [10]).

## Cross-references

- Into other entries, as printed text with a comment:
  - PDF 411: "vergl. S. 95" → `<!-- XREF: ch4, page 95 (PDF 112), ... -->` (ch4 not yet
    transcribed).
  - PDF 421: "vergl. S. 21" → `<!-- XREF: ch1, page 21 (PDF 38), ... -->`: the paragraph
    "Daß dies nicht der Fall gewesen ist ..." of ch1 (it has no `xml:id`, so no `xref`).
- Inside the entry: "Fig. 70", "Fig. 71", "Gleichung (1)", "(2)", and "Gleichung 1"
  (PDF 415, printed without brackets, kept so as link text) are `xref`s.
- Bracketed numbers [4], [31], [2 und 3], [21–23], [in 15], "Satz 8", "Satz 18" etc. cite
  propositions of Apollonius' seventh book; "[Satz 4]" (PDF 410) Archimedes' Konoide und
  Sphäroide; "Satz 27 … 28" (PDF 421) Euclid VI; "Satz 11 des 5ten Buches" (PDF 424): all
  outside the book, plain text.

## Renumbered divisions

None.

## Looks wrong in the original (kept as printed, each confirmed on a zoom, with a comment)

- PDF 411 (p. 394): "letzgenannten" (for letztgenannten).
- PDF 414 (p. 397): "Geichung (1)".
- PDF 417 (p. 400): "hedeuten" (h for b), 600-dpi zoom.
- PDF 419 (p. 402): "Durchmessr".

## Judgments for the reviewer

1. **α versus a, PDF 413–414 and 419.**  The constant of "1 + α", "(α + 1)x²", "α = ∓ p/a"
   is printed with the stemless Greek form; the axis a, "± a", "a/p" with the stemmed Latin
   form, as conventions.md describes.  Settled by shape on each zoom.
2. **PDF 417: "a ⋛ b", "a' ⋛ b'"** print > above a double bar above <: written
   `\gtreqqless`.
3. **PDF 414: the similarity sign ∽** in "△ALC ∽ △DBO" written `\sim` (the plain standard
   form).
4. **Multiplication dots.**  Following ch13: low dots kept as "." (EB . OD, p . a, μ . CY);
   dots standing at the height of a fraction bar between fractions or after one are
   `\cdot` (PDF 412 "OE/ES · EB . OD", "b/a · (a/2)²"; PDF 415 "OE/ED · BD²/OB²",
   "CM/MA · AL²/CL²").  PDF 411 "2 BI/BN . BD": the dot sits below the bar, kept as ".".
5. **PDF 412 display with "oder"**: the two lines are one `md` with `<intertext>oder</intertext>`
   (the page sets "oder" at the left margin on the second line).  PDF 413: the words
   "oder, da", "durch", "Man erhält also" stand at the left of displays XA = …, XA/XC = …,
   and above CL²/(CM . XM); written as prose between separate displays.
6. **PDF 415 labels [8], [9], [10]** at the right of the three lines are Apollonius'
   proposition numbers, written `\tag*{[8]}` etc. in each `mrow` (ids ch18-eq-8 … -10).
7. **PDF 421 footnote inside a quotation**: PreTeXt allows no `fn` in a `q`, so the quoted
   passage „mehrere¹) Beispiele … bewiesen sind“ is marked with `<lq/>` … `<rq/>`; the other
   quotations are `<q>`.
8. **PDF 423 "…. p'"** is printed with four dots (PDF 420 has three, written `\ldots p'`);
   written as four spaced dots, with a comment.
9. **PDF 423 line 3, "Beweisen der Diorismen im siebenten"**, looks slanted on the scan;
   the letter shapes are roman, so I take it for a distortion of the scan, not italic.
   Please confirm.
10. **Letter-spaced words** as `<em>`: Archimedes (410), beider (411), konstant, nicht (417),
    Mittel and the clause "um in einem gegebenen … Werte erhalten" (420), Halley and the
    clause "das verlorene 8te Buch … gemacht waren" (420–421), Halley, Pappus, Gemeinschaft,
    Halley (422), Edmund Halley (423), wenn, gegebenen (424).  "Halley" unspaced elsewhere is
    plain.
11. **"konjugierteDurchmesser"** (PDF 420) prints with no space inside the spaced clause;
    written with a space.
12. Titles: the Archimedes title on PDF 410 and Halley's Latin phrases are not set off as
    titles on the page; plain text and `<q>` respectively.
13. The Greek of PDF 415 („δύναται“) and of footnote PDF 424 (κώνου τομῆς δοθείσης) is
    `<foreign xml:lang="el">`.

## Faint marks (kept at the sensible reading)

- PDF 413: a small speck before the second fraction of "XC = … = p . a/(a ∓ p)" is not a
  sign (comment in file).
- PDF 424: a speck inside "entfernen" (comment in file).
- PDF 424 fn: a raised dot between "hierin" and "Recht" is not transcribed.

## Conventions to add

- ∽ (similar triangles) → `\sim`.
- ≥ over = over < (PDF 417) → `\gtreqqless`.
- A footnote inside a quotation: the quotation is written `<lq/>…<rq/>`.
- Labels of displays that are Apollonius' proposition numbers in brackets ([8]) →
  `\tag*{[8]}`.
