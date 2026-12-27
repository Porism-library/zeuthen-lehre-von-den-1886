# Notes: ch4, Vierter Abschnitt (printed pp. 86–104, PDF 103–121)

## What was done

- Read every page image (PDF 103–121) beside the OCR text.  Wrote prose from the OCR, checked
  against the image, with the letter-spaced words (Sperrdruck) marked `<em>`.  Read all mathematics
  from zooms at 300 dpi (zooms in `zoom/`).
- Wrote `source/entries/ch4.ptx` from the heading "Vierter Abschnitt." to the end of the paragraph
  before "Fünfter Abschnitt." on p. 104 (PDF 121), with a page comment at each printed page.
- Cropped Figs. 17, 18, 19, 20, 21 and the repeat of Fig. 18 (`assets/ch4-figure-*.pdf/.svg`),
  and checked each crop by eye.
- `./scan validate`: clean, and every reference has its target.
- Display count per page checked against the file: 103:1, 107:1, 108:4, 110:2, 111:2, 113:3,
  115:2, 117:3, 118:2, 119:1, 120:3, 121:1 (25 displays in all).

## Looks wrong in the original (kept as printed)

- **PDF 118 (p. 101):** the display "△GBT = Trapez (LH')" is labelled "(5)", the label already
  used on PDF 117 (p. 100) for "HMM'P = H'PTT'".  Confirmed on a zoom.  Kept as a hand tag
  `\tag{5}` (`ch4-eq-5-second`); the first (5) is the PreTeXt-numbered `ch4-eq-5`.
- **PDF 120 (p. 103):** "dem Durchmsser BK".  Confirmed on a zoom.  Kept.

## Judgments for the reviewer

- **PDF 103:** In "y² = px + αx²", "αx . x" and "x(p + αx)" the coefficient is Greek α (open,
  upward-flicking tail, no stem), unlike the Latin a of "AB = a" (PDF 105) and of a/2, a/p
  (PDF 106–110).  This agrees with ch1, ch10 and ch18, which read the same coefficient as α.
- **PDF 115, 116, 118:** the coefficients of "αx² + βxy + γy² = K" and of
  "αx² + βxy + γy² + dx + ey = 0" are Greek α, β, γ.
- **PDF 114 (p. 97):** "der Seite HT in dem Viereck HMCT": the T ends in a small hook that could
  be taken for a prime.  Read as HT, without a prime: it means the side HT of HMCT, and no other
  place prints a prime on it.  Comment in the source.
- **PDF 113 (p. 96):** a speck above the M of the first "SHM" in "△SHM = △SH'M'" is ignored.
- **PDF 120 (p. 103):** "so lässt sich" is printed with two round s, not with the long s + s
  ligature that the book uses for ß everywhere else (e.g. "läßt" on the same page).  Kept as
  "lässt".
- **PDF 114–115:** the Apollonian area theorem ("Das Viereck HMCT …, hat einen konstanten
  Flächeninhalt.") and its converse ("Wenn ein Viereck HMCT … eine Ellipse oder Hyperbel.") are
  letter-spaced statements that run on inside the paragraphs ("… läßt dieser Satz sich
  folgendermaßen ausdrücken: Das Viereck …"; "Die Umkehrung dieses Satzes ist folgende: Wenn …").
  They have no heading and are not set off from the text, so they are kept as emphasised prose
  rather than `theorem` blocks.  A reviewer may prefer `theorem` blocks (titled
  "Apollonischer Flächensatz" and its converse).  That would split the two sentences.
- **PDF 110 (p. 93):** the letter-spaced run "dem Flächeninhalt des eigentlichen oder
  uneigentlichen¹) Vierecks HMCT sein. Diese Fläche bleibt also konstant" is split into several
  `<em>` pieces around the footnote and the formula.
- **PDF 104:** "welche nicht-" / "gezeichneten" at a line end is joined as "nichtgezeichneten".
- **Products** printed with a dot ("ET . TD", "SM . MH", "CZ . ZD") are written `\cdot`, as the
  survey advises.
- **Two-line display on PDF 113:** the second line has only "△H'K'T =" and, far to the right,
  "Trapez (BM')" under "Trapez (BM)".  `\phantom` is used to keep that alignment.
- **Repeated Fig. 18 (PDF 112):** set as a bare `image` (`ch4-figure-18r`) with a short
  description, not a numbered figure, as ch1 does with its repeated woodcuts.
- **Figures** are placed after the paragraph they interrupt.  Fig. 20 is set beside the text on
  PDF 117, and Fig. 21 sits mid-sentence on PDF 119.
- **Raised ordinals** ("1stes", "1sten", "3ten") are written on the line, as ch1 does.
- **Equation references** "(1 b)", "(2 b)" keep the printed space in the link text; the tags
  show "1b", "2b".

## Cross-references

- "S. 32" (PDF 103) → `xref` to `ch1-eq-5` (the equation y² = px ∓ (p/a)x² on p. 32), link text
  "S. 32".
- "S. 60" (PDF 104) → ch2 not yet transcribed: `<!-- XREF: ch2, page 60 (PDF 77), … -->`.
- "im zweiten Abschnitt" (PDF 105) → `xref` to `ch2`.
- "vergl. Gleichung (III)" (PDF 108) → `<!-- XREF: ch3, Gleichung (III) -->`.
- "(3) und (2) des vorhergehenden Abschnittes" (PDF 112) → XREF comments to ch3's (3) and (2), and
  "vorhergehenden Abschnittes" / "vorigen Abschnitt" → `xref` to `ch3`.
- "S. 96" (PDF 119) → `xref` to `ch4-eq-trapez` (the display on p. 96).
- Bracketed numbers [41], [43], [37], [1stes Buch, 50] etc. are Apollonius' propositions, kept as
  printed text.

## Renumbered divisions

None.

## Conventions to add

- Greek α, β, γ as coefficients of quadratic forms (αx² + βxy + γy²): Greek, by the glyph
  (PDF 103, 115).
- `\cdot` for the product dot between segments (the survey's suggestion, used here throughout).
- `\text{Trapez}\ (BM)` for the named trapezium; `\triangle` for △.
