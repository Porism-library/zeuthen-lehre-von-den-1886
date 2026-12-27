# Notes: ch10, Über die Bestimmung körperlicher Örter (pp. 202–226, PDF 219–243)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers, article-elements), conventions.md, the ch1
  review and ch1.ptx as the model for the book's markup.
- Pass 1: manifest.md.  Pass 2: every page image looked at; prose from the OCR checked against the image;
  every formula read from zooms (300 dpi, 450–600 dpi for a/α and relation signs).  Letter-spaced words
  were read off the images and marked `<em>`.
- Four figures cropped (`assets/ch10-figure-1` … `-4`); not redrawn.
- Pass 3: `./scan validate` is clean, every reference has its target.  34 displays on the pages, 34 `md`
  in the file (page by page: 224:1, 225:2, 226:1, 227:2, 228:3, 229:2, 231:3, 232:2, 233:2, 234:3,
  235:2, 237:2, 238:6, 239:2, 241:1).  12 footnotes.
- No macros added to main.ptx.

## Structure (judgment)

The run-in numbers 1. to 7. (PDF 224, 225, 227, 232, 233, 234, 235) are `paragraphs` titled with the bare
number (`ch10-part-1` … `-7`); PreTeXt prints "1." in bold.  Each runs to the next number; part 7 ends
with the display (8) on PDF 239, where the page leaves extra space before "Die hier gegebene
Zusammenstellung …", which with what follows is plain paragraphs of the chapter.  The text cites one of
them ("der Gleichungsform 3", PDF 228): an xref to `ch10-part-3`.  The quotation of Pappus' Satz VI
(PDF 224–225, "Wenn man von einem Punkte …") is set in ordinary type as its own paragraph and is kept
as a plain `p`.

## Equation numbers (judgment)

The page numbers (1)–(3) on PDF 231 and restarts at (1) on PDF 237 ((1)–(6)).  Both runs are
`number="yes"` (book numbering: they print as 10.1–10.9); every reference is an xref with the printed
label as custom text.  "(a)" (PDF 229) is `\tag{a}`.  On PDF 239 the page prints "(8)" right after (6),
with no (7) anywhere in the chapter; it is hand-labelled `\tag{8}` (`ch10-eq-trapez-8`).  It may be the
label of the corresponding equation in ch8 or a misprint for (7); a reviewer may want to compare ch8.

## Latin a / Greek α (each read at 450–600 dpi)

The text (PDF 224) says Greek letters are ratios, small Latin letters segments, capitals areas; the glyph
shapes agree with that everywhere:
- Latin a: ax + by + C = 0 (224, 225, 226), Strecke a (226), Form ax (227), py = x² + ax + B and the
  reduction after it (232), p(y − B/p) = x(x + a) (233), xy + ax + by + C = 0 (233), h/h' = a/y and
  xy = a(2r − x) (234), the "− a" in both lines of the first pair on 239.
- Greek α: y = αx + c, y = αx, y² = px + αx², p + αx (224), x + αy = b and "α und b" (225),
  y² = αx² + bx + C, y² = αx² + D (227, 230, 232), αx² + βxy + γy² (234, 235), u = αx + y − b (238),
  αx, λα (239), z − λαy, u − αx (239).

## Relation signs

- PDF 230: "<" over "=" over ">" stacked → `\lesseqqgtr` (ellipse, parabola or hyperbola as ratio <, =, > 1).
- PDF 232: "<" over ">" → `\lessgtr`.
- Conventions to add: these two signs (`\lesseqqgtr` for the three-storey sign, `\lessgtr` for the two-storey one).

## Looks wrong in the original (confirmed on zooms, kept as printed)

- PDF 219: "von einer gegebenen Eigenschaften" (for "Eigenschaft").
- PDF 225: "zu Appollonius' Zeit" (double p).
- PDF 229: "Afmerksamkeit" (for "Aufmerksamkeit"); footnote: "letzgenannte".
- PDF 231: "wie gewönlich".
- PDF 239: the label (8) after (6) (see above).
- PDF 231: Fig. 39 draws no curve, though the text on PDF 232 says "eine Hyperbel (wie in Fig. 39)";
  there is a stray dot left of the vertical through F.  Kept in the crop.

## Faint marks (sensible reading, not a question)

- PDF 228: the display BD² = AE² − DE² prints a speck between B and D ("B.D²"); read BD² (comment in the file).
- PDF 227: a speck before "von einem festen Punkte" (". von"); ignored.
- PDF 228: "in éin Glied" has the stress accent; kept (as in the ch1 review).

## References

- Whole chapters: xref to ch1, ch2, ch3, ch4, ch7, ch8, ch11, ch14, ch19 ("im dritten Abschnitt", "11ten
  Abschnitt" …), with the printed words as custom text.
- PDF 221 footnote 2, "Vergl. die Anmerkung S. 181": printed text with
  `<!-- XREF: ch8, page 181 (PDF 198), the footnote on that page about Chasles' "Ortsprobleme" (probably) -->`;
  I did not open PDF 198 to confirm which note it is.
- PDF 241, "(Fig. 27)": `<!-- XREF: ch6, Fig. 27 -->` (survey: Fig. 27 is on PDF 141, ch6).
- PDF 237, "Wir kehren zurück zu Fig. 32": the page reprints Fig. 32 just below, so the xref goes to the
  reprint here (`ch10-figure-32`), with `<!-- XREF: ch8, Fig. 32 … -->` for the original in ch8.

## Figures

- The survey's figure list is off for this chapter: it puts Fig. 37 on 228 (right), Fig. 38 on 231 and
  Fig. 39 on 237.  The pages show Fig. 38 on PDF 229, Fig. 39 on PDF 231, and on PDF 237 a reprint of
  Fig. 32 (labelled "Fig. 32").  The figures job should take this into account.
- Captions are empty (`<caption/>`, as in ch1); the printed label is in the `Original` comment and in
  the custom xref text.  Crops exclude the printed label.

## Renumbered divisions

None (no divisions; the numbered parts are `paragraphs` keeping their printed numbers as titles).

## Conventions to add

- `\lesseqqgtr` and `\lessgtr` for the stacked comparison signs (PDF 230, 232).
- Run-in paragraph numbers inside a chapter (1., 2., …) as `paragraphs` titled with the bare number
  (first used here; other chapters may have the same).
- A woodcut reprinted from an earlier chapter (Fig. 32 here) is cropped again in the later entry with an
  id of its own and an XREF comment to the original.
