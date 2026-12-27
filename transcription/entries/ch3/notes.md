# Notes: ch3, Apollonius' erstes Buch über die Kegelschnitte

PDF pages 80–102 (printed 63–85). Transcribed into `source/entries/ch3.ptx`, from the heading
"Dritter Abschnitt." on p. 63 to the closing rule on p. 85. `./scan validate`: clean; every reference
has its target.

## What was done
- Pass 1: read every page image with the OCR text beside it; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against the page images; every formula read from
  zooms (300–600 dpi). Letter-spaced words (Sperrdruck) are `<em>`, as in ch1. ß written for the
  printed ſs ligature (conventions.md). Page comments at each printed page.
- Five figures cropped (`assets/ch3-figure-12` … `16`), each checked on a zoom of the same box; captions
  empty (the printed caption is only the label "Fig. N."), descriptions written.
- Displays counted page by page against the scan: 22 `md` in all, matching the page.
- Pass 3: `./scan validate` clean.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)
- PDF 82 (p. 65): "Sätzen [8—10)": square bracket opened, round bracket closed.
- PDF 91 (p. 74): "Von disen ist AU parallel BC" ("disen" for "diesen").
- PDF 100 (p. 83), footnote 1: "Das hahe ich genauer nachgewiesen" ("hahe" for "habe").

## Faint marks read at their sensible reading (comment in the source)
- PDF 86 (p. 69): a speck after "da" in "da er und der ihm konjugierte"; no comma.
- PDF 90 (p. 73): a speck after "und" in "liegen muß und das Verhältnis"; no comma.
- PDF 91 (p. 74), footnote: "zu erhalten, ohne Bedeutung": the comma looks like a full stop.
- PDF 101 (p. 84), footnote 2: a speck after "Werk" in "in dem Werk zu dem sie gehören"; not read.

## Judgments for the reviewer
- **α or a** (PDF 96, 98): in (4) `y^2 = px + αx^2 = x(p + αx) = xY`, in `Y = p + αx`, in the
  tangent condition on p. 81 (`x' + (α/p) x'^2`) and in "wo α = 0", the letter has an open loop with
  a flicked tail and no straight stem, unlike the Latin a of p/a on PDF 83 and of `ax − x^2 = b^2` on
  PDF 99. Written `\alpha`. (The sense agrees: α = 0 for the parabola.) Please confirm at PDF 96 and 98.
- **Equation (2)** (PDF 83): two lines ("y² = px + (p/a)x²," and "wo ZT = a und p/a = CD.DB/AD²,")
  joined by a brace on the right and one number; written as one numbered `mrow` holding
  `\left.\begin{aligned}…\end{aligned}\right\}`, with "wo" inside as `\text`.
- **Roman labels** (I), (II), (III), (IV), (III b), (I b) (PDF 101–102) are `\tag{…}` with ids
  `ch3-eq-I` …; references to them are `xref text="custom"`. (1)–(4) are `number="yes"` and print as
  3.1–3.4 under the book numbering.
- **Products**: a baseline period between factors (AB . AC) is `\,.\,`; a centred dot (AZ·BC²/…,
  2EJ/EL·ED) is `\cdot`, following each place on the page.
- **Groups of displays with words at the left** ("aber", "da", "mithin" on PDF 98; "oder" on PDF 99)
  are one `md` with an `mrow` per line, the word as `\text{…}` before the alignment point.
- **"Data"** (PDF 95, "in Euklids Data") marked `<pubtitle>` as a book title printed without quotes.
  "Geometrie" (footnote, PDF 80), "Liouvilles Journal", "Liouville's Journal" (letter-spaced
  "Liouville's", PDF 93), "Liouville" (PDF 100), "Tidsskrift for Mathematik" likewise `<pubtitle>`.
- **Letter-spacing on PDF 85**: "aber aus der Lehre von den konjugierten Durchmessern": "aber aus"
  looks unspaced, so only "der Lehre … Durchmessern" is `<em>`. On PDF 87 "Länge" and "Durchmessers,
  der die Kurve nicht schneidet" are spaced but "des konjugierten" between them is not: two `<em>`.
- **Paragraph break on PDF 94** before "Indem wir also nachgewiesen haben": a wider blank space with no
  heading; kept as an ordinary paragraph with a comment.
- **Page turn inside a word** (PDF 84–85): "Apol-|lonius" with the footnote mark after "lonius"; the page
  comment is placed after the word.
- **Fig. 16** (PDF 99) is set in the middle of a sentence ("… einer Ellipse oder Hyperbel [Fig. 16]
  anzuwenden."); the figure is placed after the paragraph.

## References to other entries
- S. 51 (PDF 84 and 91) → `<!-- XREF: ch2, page 51 (PDF 68), Archimedes' Hülfssatz (probably) -->`.
- Fig. 24, "Ende des 5ten Abschnitts" (PDF 90) → `xref ch5` and `<!-- XREF: ch5, Fig. 24 … -->`
  (the survey lists Fig. 24 a and 24 b on PDF 130).
- Fig. 21 (footnote, PDF 90) → `<!-- XREF: ch4, Fig. 21 -->`.
- "17ten Abschnitt" (PDF 91) → `xref ch17`; "Anhang 1" (PDF 80, 96) → `xref appendix-1`;
  "ersten Abschnitt … Figuren 6 und 7", "Fig. 6" (PDF 96, 97) → `xref ch1`, `ch1-figure-6`,
  `ch1-figure-7`; "nächsten Abschnitt" (PDF 102) → `xref ch4`.
- For other entries: ch1 cites "dritten Abschnitt (Fig. 15)" → `ch3-figure-15`; ch14 cites
  "S. 84" of this chapter → the paragraph `ch3-p84-harmonic` (or the displays (I)–(III) on that page).

## Renumbered divisions
None.

## Conventions to add
- Greek α occurs in formulas of ch3 (PDF 96, 98) as a constant, told from Latin a by its open,
  tail-flicked loop; written `\alpha`.
- A product printed with a baseline period is written `\,.\,`; a centred dot `\cdot`.
- Roman equation labels ((I), (III b)) are `\tag{I}`, `\tag{III b}`, referred to by
  `xref text="custom"`.

## Not done
No HTML or PDF build (left to the worker and reviewer, as instructed).
