# Notes: ch16, Sechzehnter Abschnitt (printed pp. 365–383, PDF 382–400)

## What was done

- Pass 1: read every page image (PDF 382–400) with the OCR text; manifest in `manifest.md`.
  The chapter starts partway down PDF 382, after the end of ch15 and a rule, and ends at the foot of
  PDF 400 (closing rule); ch17 starts on PDF 401.
- Pass 2: prose from the OCR, checked line by line against the page images; every formula read from
  zooms (`zoom/`). Five figures cropped by hand (`assets/ch16-figure-1` … `-5` = Fig. 65 … 69).
  Page comments `<!-- page N (PDF M) -->` at every page start.
- Pass 3: `./scan validate` clean; every reference has its target. (One warning on the first run, a
  typed degree sign on PDF 395, replaced by `<degree/>`.)

## Counts (checked against the pages)

- Displays: PDF 383: 1; 384: 2; 389: 1; 392: 1. The file has 5 `md`. Everything else is in-line in
  the original (angle chains on 383, 384; the fraction DF/GF = b/a on 399 is set in the line).
- Figures: 5 (Fig. 65–69), ids `ch16-figure-65` … `ch16-figure-69`, empty captions as in ch1 (the
  printed caption is the label only).
- Footnotes: 17, numbered per page; each has an `Original: footnote N` comment. The footnote on PDF
  390 runs on to PDF 391 and is one `fn`.
- No numbered equations, no theorem-like blocks, no divisions.

## References

- `zehnten Abschnitt` (PDF 385) → `xref` to ch10; `achten Abschnitt` (PDF 391) → `xref` to ch8.
- Page references to other entries, written as printed with an XREF comment:
  S. 83 (PDF 384) → ch3, page 83 (PDF 100); S. 213 (PDF 384) → ch10, page 213 (PDF 230);
  S. 212 (PDF 385) → ch10, page 212 (PDF 229); S. 168 (PDF 391) → ch8, page 168 (PDF 185).
  None of these target entries was transcribed when this was written, so the targets could not be
  checked in their files.
- Figures of this entry: `xref text="custom"` with the printed label ("Fig. 67", etc.).
- Apollonius' propositions ("Satz 45", "[in 46]", "[49]") are the ancient work's numbering and
  stay plain text.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 384: "∠MRF = ∠MTF = ∠F₁TM₁ = F₁RM₁": the last member has no angle sign.
- PDF 384: "Das dies indessen unrichtig ist" ("Das" for "Daß").
- PDF 389: "erreichtet" (for "errichtet").
- PDF 391: "Vermutuug" (turned n, for "Vermutung").
- PDF 391: "Man hatte also Zeit genug gehabt auch an die Parabel denken" (no "zu").

## Faint marks read at their sensible reading (no question for a person)

- PDF 384: "M₁, F₁, T. R": the page prints a point after T; written as the list comma, with a comment.
- PDF 390: a speck after "gewesen ist," ("ist,. zu" in the OCR) ignored.

## Judgments for the reviewer

- PDF 382: the OCR reads "Satz 49 des 3ten Buches"; the page prints "Satz 42" (zoomed). Transcribed 42.
- PDF 385: the stacked sign < over = over > after "das Verhältnis" is written `\lesseqgtr`
  (ch1 writes the reversed stack as `\gtreqless`).
- PDF 383: the display "AF.FA₁ = AF₁.F₁A₁ = ¼ der Figur, d. h. = ¼ ap," has German words inside
  it, set with `\text{}`. Dots between segments are `\cdot` (survey notation rule).
- PDF 389: "AM.A₁M₁ = A₁F.FA." sits on its own line in the narrow column beside Fig. 66; taken as a display.
- PDF 397: an extra blank line before "In Verbindung mit den Brennpunktseigenschaften …", where the
  topic turns to Apollonius' books on tangencies. No heading is printed, so there is no division,
  only a comment.
- Letter-spaced words (Sperrdruck) are `<em>`, each spaced run separately: e.g. PDF 385 the long
  spaced statement of the focus–directrix locus; PDF 394 "Wenn" and "die" spaced with "also"
  between them not spaced. "Euklids" (end of PDF 384) and "Oberflächenörtern" (start of PDF 385)
  are two `em`s with the page comment between them.
- Journal and book titles in footnotes are `<pubtitle>`: Zeitschr. f. Math. u. Phys.; Hermes;
  Quaestiones Archimedeae; Tidsskrift for Mathematik; Grundriss einer elementar-geometrischen
  Kegelschnittslehre (italic on the page, PDF 397). "Ausg. v. Hultsch" (an edition of Pappus) is
  left as plain text. "Grundriss" is printed with two round s, not the ſs ligature, so it stays "ss".
- "Fragmentum Bobiense" on PDF 392 is printed letter-spaced inside quotation marks: written
  `<q><em>Fragmentum Bobiense</em></q>`; elsewhere it is printed plain.
- Greek on PDF 397: συνήθη, in `<foreign xml:lang="el">`; no breathing is visible on the zoom.
- Ranges printed with a dash (title "45—52", "S. 128—129", "S. 466—467") are `<ndash/>`, as in
  ch1. The placeholder title had `<mdash/>`; I changed it to `<ndash/>` because it is a range.
- Line-end hyphens dropped wherever the entry prints the word whole elsewhere or it is an ordinary
  compound (Brennstrahlen, Kreisperipherie, Senkrechten, …). Kept: "analytisch-geometrische",
  "projektivisch-geometrische" (mid-line), and "elementar-geometrischen" in the footnote on PDF 397
  (split at the line end there, but printed with a hyphen mid-line in the book title a few lines on).
- Figure widths as a share of the ≈286 pt text block: 53%, 38%, 48%, 27%, 83%. Figures that sit in
  the middle of a sentence or beside the text on the page come right after that paragraph.

## Renumbered divisions

None.

## Conventions to add

- The stacked relation < = > (PDF 385) is `\lesseqgtr`; its mirror image > = < is `\gtreqless` (ch1).
- Printed dash ranges (in titles too) are `<ndash/>`.
