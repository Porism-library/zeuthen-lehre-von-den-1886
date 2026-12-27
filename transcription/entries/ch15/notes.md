# Notes: ch15, Fünfzehnter Abschnitt (printed pp. 343–365, PDF 360–382)

## What was done

- Pass 1: read every page image of PDF 360–382 next to the OCR text; manifest in `manifest.md`.
- Pass 2: transcribed the chapter into `source/entries/ch15.ptx`, with page comments at each printed page.
  Prose from the OCR, checked against the page images; every formula, the Greek terms, the footnote
  fractions and every doubtful mark were read on 300- or 600-dpi zooms (`zoom/`).
- Figures: Figs. 60, 61, 62, 63, 64 cropped (`assets/ch15-figure-60 … 64`), and the repeat of Fig. 62 on
  PDF 373 (`assets/ch15-figure-62r`). Crop edges were checked on zooms of the same boxes (60, 63) and on
  the page images. Captions are empty (the page prints only the label); each has a description.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Displays counted per page against the scan: 345: 1, 346: 4, 347: 2, 348: 3, 350: 1, 353: 5,
  354: 1, 355: 1, 356: 2, 358: 2, 359: 1 = 23; the file has 23 `md`. Footnotes: 12, matching the scan.
- No macros added to `main.ptx`.

## Start and end

- Starts at the heading "Fünfzehnter Abschnitt." partway down p. 343 (PDF 360). The four lines above it
  belong to ch14.
- Ends with "… erreicht worden sind." on p. 365 (PDF 382), before the rule and the heading
  "Sechzehnter Abschnitt." (ch16).

## Looks wrong in the original (kept as printed, checked on a zoom)

- PDF 378, footnote 2 (continued from PDF 377): "Wiederherstellung von Apol-/lonius beiden kleineren
  Schriften", with no apostrophe after "Apollonius" (elsewhere "Apollonius'"). Kept.
- PDF 369, footnote 1: "den gestellten Bedindungen genügt" (for Bedingungen), confirmed at 600 dpi.
  Kept, with an "As printed" comment.

No other misprints found. These OCR errors were corrected from the image: "45—59" → 45–52 (PDF 360),
"Punkteleichungen" → Punktgleichungen (374), "kErzeugung" → Erzeugung (378), "Grenzhedingungen" →
Grenzbedingungen (369), "dahei" → dabei (361), and the like.

## Faint marks (sensible reading kept, not questions)

- PDF 372: an ink blot over the "es" of "Dieser" (start of "Dieser Satz giebt"). Comment in the file.
- PDF 374: a speck over the z of "zwei" ("auf zwei verschiedene Arten"). Comment in the file.
- PDF 378, footnote 2: the mark after "berücksichtigt" is faint; at 600 dpi it has a small tail, and the
  sentence goes on, so it is a comma. Comment in the file.
- PDF 380: "unrichtig sein," checked at 600 dpi: a comma (the OCR read a full stop).

## Judgments for the reviewer

- **Title**: the placeholder's "41<mdash/>43" in the title is now `<ndash/>`, as are all numeric ranges
  in the text (41–43, 45–52, S. 640–643, S. 660–662), following ch1's use of `<ndash/>` for ranges.
  The printed glyph is the same long dash in both places.
- **Theorem on PDF 372**: the unheaded statement "Wenn eine Tangente AM einer Parabel … so ist
  A'₁M² = A'₁A·A'₁B." is set as a paragraph of its own and cited next as "Dieser Satz", so per the
  standing rule it is a `theorem` (`ch15-thm-parabel`); PreTeXt adds a heading and number the page lacks.
  The statement of Satz 41 on PDF 362 ("Satz 41 sagt aus, daß, …") runs on in the author's sentence
  and is left as prose.
- **Equation labels (I), (II)** (PDF 370): `number="yes"` with the printed label in an `Original`
  comment (book numbering). The references "Relation (I)", "Relation (II)" and "Resultates (I)"
  (PDF 371) are `xref`s to `ch15-eq-I` and `ch15-eq-II`.
- **Multi-line display** on PDF 370 (CA = …): one `md` of three `mrow`s aligned at "=", unnumbered.
- **Words at the left of a display line** ("oder", "aber" on PDF 365; "daß:" on 373; "also" on 375)
  are put in the text before the display, as in ch11. On PDF 363 the "oder" between the two equations
  of one display line is kept inside the display (`\quad\text{oder}\quad`).
- **Inline fractions** printed in the text line (ZB/BD, XB/BN, CX/XA, (EC/AE), the ratio on PDF 366,
  A'₁M'₁/AM, MC/AC = BA'₁/BM, (BC/2)², BP/AC, b/a, the fraction in the footnote on 369) are `<m>` with
  `\dfrac`, as printed at full size in the line. Text-size halves (½ YE etc., PDF 363) are `\tfrac{1}{2}`.
  The exponents ½ on PDF 371 are `\frac{1}{2}` in a superscript.
- **Radicals** (PDF 370): both have a full overline: `2\sqrt{A'_1 A \cdot A'_1 B}` and `2\sqrt{ax}`.
- **Primes with subscripts**: the page prints the turned-comma prime before the subscript (A'₁, M'₁,
  N'₁); written `A'_1`.
- **λ** (PDF 366, 367, 370, 371) is Greek lambda, clear on the zooms.
- **Products of segments** printed with a dot (AC.BD) are `\cdot`, as the survey's notation asks.
- **Figure placement**: each figure is placed after the paragraph in which the page sets it. Fig. 63
  is printed on p. 352 (PDF 369) inside a paragraph that runs on to p. 353, so it comes after "also auch
  C." on p. 353. Fig. 64 is printed at the head of p. 359; it follows the paragraph that ends there. The
  repeated Fig. 62 (PDF 373) is an `image` with no `figure` of its own, as ch1 does with its repeated
  woodcuts, placed after the paragraph it interrupts; the text's "in Fig. 62" there links to the first
  printing (`ch15-figure-62`).
- **Letter-spaced words** are `<em>`. Where a spaced passage includes a book title (PDF 377 "Newton …
  Principia", 381 "… Newtons Principia"), the title is `<pubtitle>` and the rest `<em>`. On PDF 381 the
  spacing seems to begin with "ganzen" rather than "den"; the `<em>` starts at "ganzen". The italic
  Latin "a posteriori" (PDF 377) is `<em>`.
- **Footnote titles**: the italic *Apollonii Pergaei de Sectione Rationis Libri duo, ex Arabico versi*
  (PDF 365) and *Ancient and modern Geometry* (377) are `<pubtitle>`; "Principia" in prose and footnote too.
- **Greek terms** (PDF 379, 380): τόποι διεξοδικοί, τόπος διεξοδικός, τόπος ἐφεκτικός, as
  `<foreign xml:lang="el">`. No breathing is visible on the δ of διεξοδικ- (none is needed).
- **Stressed "éine", "éiner"** (PDF 367, 368) keep their acute accent, as in ch11.
- **Cross-references**: "sechsten" (PDF 360), "neunten" (362), "achten" (380), "siebenten Abschnitt"
  (381) are `xref`s to ch6, ch9, ch8, ch7. "vergl. S. 61" (PDF 364) is written as printed with
  `<!-- XREF: ch2, page 61 (PDF 78), … -->`, since ch2 is not yet transcribed. "In diesem und dem
  folgenden Abschnitte" (360) and "dem vorhergehenden Abschnitt" (381) are left as plain text, as in ch11.
  The citations of Apollonius' propositions ([41], Satz 42, III, 42) and of Halley's and Hultsch's pages
  are outside the book and stay plain.
- **Footnotes that run onto the next page** (PDF 367→368, 372→373, 377→378) are one `fn` each, with a
  comment where the next page begins.

## Renumbered divisions

None.

## Conventions to add

- **Numeric ranges** ("41—43", page ranges): `<ndash/>`, in titles too (ch1 already does this in text).
- **A woodcut printed again**: an `image` without a `figure`, with a comment, as ch1 and ch15 do.
