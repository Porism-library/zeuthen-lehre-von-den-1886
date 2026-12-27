# Notes: ch20 (Zwanzigster Abschnitt), PDF 449–472

## What was done

- Read the job, conventions.md, the skill (SKILL.md, scans.md, pitfalls.md) and the finished
  ch1, ch16 and ch17 for the house style (figure markup, page comments, XREF comments, `<em>` for
  letter-spaced words).
- Pass 1: OCR text of PDF 449–472, each page image viewed once for its layout, manifest written.
- Pass 2: prose taken from the OCR and checked against the page images; every formula read from
  300-dpi zooms (600–900 dpi where a glyph was in doubt).  Figures 74–77 and the repeated
  Fig. 11 cropped with `./scan crop`.
- Pass 3: `./scan validate` is clean ("validation: clean", "references: every one has its
  target").
- I counted the displays on every page against the file: 29 on the pages, 29 in the file.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 453 (p. 436): "hinterherher besprechen". Comment in the source.
- PDF 457 (p. 440): "letzgenannte" (for "letztgenannte").
- PDF 459 (p. 442): second line of (4 b) ends "< n²/2 · h²"; the sense needs h.  Checked at 600 dpi.
- PDF 460 (p. 443): first line of (5 b) ends "> n³/3 · h²"; the sense needs h³ (the second line
  has h³).  Checked at 600 dpi.
- PDF 467 (p. 450): "hedeutet" (for "bedeutet"), and "bennutzt" (for "benutzt").  Both checked at
  600 dpi.
- PDF 469 (p. 452): "Dürftigheit" (for "Dürftigkeit").  Checked at 600 dpi.
- PDF 469 (p. 452): the display ∫₀ᶜ x(a − x)dx = c²(½a − ⅓c) is printed with a minus, where (6)
  has a plus.  Read as printed.  It is probably intended (the ellipse case, where + becomes −),
  so the source has no comment on it.

## Judgments for the reviewer

- **Equation labels.** (1)–(7) use `number="yes"`, so the build numbers them 20.1–20.7.  They are
  the only numbered displays and come in order.  (4 b) and (5 b) are hand-labelled `\tag{4b}`,
  `\tag{5b}`.  Each is one mrow with `\left.\begin{aligned}…\end{aligned}\right\}` because the
  page joins its two lines with one brace.  References keep the printed text ("(4 b)") as
  `text="custom"`.
- **α against a** (PDF 458): the factor in (1), (2) and in footnote 2 is α (an open loop with an
  upward tail); the limits a, b are Latin.  On PDF 464, `a∫₀ᵃ y dx` is Latin a (= AC).
- **ϰ** (PDF 467): the curly kappa is `\varkappa`, as conventions.md says.
- **φ** (PDF 469–470): the curly form is `\varphi`.
- **Upper limit of (3)** (PDF 459): read as r, the same glyph as r in r², at 900 dpi.  The lower
  limit is s.
- **Repeated Fig. 11** (PDF 463): set as an `image` with no `figure`, as ch1 did for its repeats,
  so that it is not numbered again.  "(Fig. 11)" in the text is the printed words with
  `<!-- XREF: ch2, Fig. 11 -->`.  The image comes after the paragraph that the woodcut interrupts
  on the page.
- **Fig. 74, 75, 77** each interrupt a sentence on the page.  Each is placed after that paragraph.
  Fig. 76 opens p. 451 and is placed there.
- **Line-end "gleich-/groß"** (PDF 465): written "gleich groß", the entry's spelling elsewhere
  (PDF 464, twice).
- **Letter-spaced titles** of Archimedes' works ("Quadratur der Parabel" PDF 453,
  "schwimmende Körper" PDF 470) are `<pubtitle>`.  The unspaced mentions ("Schrift über Konoide
  und Sphäroide", "über die Spiralen") are left as plain text.  "Vorlesungen" (Cantor) and
  "Éléments de Calcul infinitésimal" (Duhamel) are `<pubtitle>`.  Hermite's „Cours d'Analyse de
  l'École Polytechnique“ is printed in quotes, so it is `<q>`, as conventions.md says.
- **Italic French quotation** in the Hermite footnote (PDF 458) is `<em>`.
- **Small line numbers** in Heiberg citations ("S. 204, 2", PDF 457; "S. 397, 9 und 11",
  PDF 470) are written in ordinary figures, with a comment, as ch14 does.
- **"woraus"** (PDF 455) stands at the left on the second line of the display.  It is
  `\text{woraus}` inside that mrow.
- **XREF comments:** S. 81 ff. → ch3, page 81 (PDF 98); S. 59 ff. → ch2, page 59 (PDF 76);
  S. 103 → ch4, page 103 (PDF 120).  "zweiten Abschnitt" → `xref` ch2; "vierten Abschnittes"
  (twice) → `xref` ch4.  Two vague references carry XREF comments marked "probably":
  - "wie wir später zeigen werden" (PDF 458) → ch22.
  - "einige Beispiele für körperliche Aufgaben … haben entnehmen können" (PDF 470) → ch11.

  A reviewer may drop either.
- Bracketed proposition numbers ("[18–24]", "[2]", "[in 10]") refer to Archimedes' own works,
  which are outside the book.  They are kept as printed, with `<ndash/>` in the ranges.

## Renumbered divisions

None.

## Conventions to add

- △ (triangle before point letters) → `\triangle`.
- The curly φ → `\varphi`; ϑ → `\vartheta`.
- An equation label with a letter, printed "(4 b)", is written `\tag{4b}`.  References to it keep
  the printed "(4 b)".
- Letter-spaced titles of ancient works in the prose → `<pubtitle>`.

## Unreadable

Nothing.
