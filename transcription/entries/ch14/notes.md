# Notes: ch14, Vierzehnter Abschnitt (printed pp. 309–343, PDF 326–360)

## What was done

- Pass 1: read every page image of PDF 326–360 beside `./scan pagetext`; manifest in
  `manifest.md`.
- Pass 2: `source/entries/ch14.ptx`, from the heading on p. 309 (PDF 326) to the end of the
  paragraph above the heading of ch15 on p. 343 (PDF 360). Prose from the OCR, checked line by
  line against the page images; Sperrdruck (letter-spaced) words read from the images and set
  as `<em>`; all mathematics read from zooms (300 dpi, 600 dpi for the a/α question).
  Page comments for every printed page 309–343.
- Figures cropped with `./scan crop`: `ch14-figure-1` (Fig. 57, PDF 341), `ch14-figure-2`
  (Fig. 57 printed again, PDF 347), `ch14-figure-3` (Fig. 58, PDF 350), `ch14-figure-4`
  (Fig. 59, the whole of PDF 353). Crop boxes checked against zooms of the same areas.
- Pass 3: `./scan validate` clean; every reference has its target.
- Counts in the file: 23 displays (p. 321: 2, p. 325: 8, p. 330: 1, p. 331: 5, p. 332: 1,
  p. 333: 1, p. 334: 4, p. 339: 1, the same as on the pages), 16 footnotes, 4 figures,
  4 numbered equations (printed (1)–(4), `number="yes"`, ids `ch14-eq-1` … `ch14-eq-4`;
  PreTeXt shows them as 14.1–14.4 and the references "(1)", "Kegelschnitt (2)" etc. are
  `xref`s to them).
- No macros added to `main.ptx`.

## Judgments for the reviewer

- **a or α** (PDF 342, 350, 351). The constant ratio in y_1^2 = x_1(p + ax_1), y^2 = pk + ax^2
  (p. 325), x = ay + d (p. 333) and the formulas of p. 334 is written Latin *a*, following
  conventions.md ("in formulas this book's a is Latin a"). At 600 dpi the glyph on p. 334
  (PDF 351) shows the upright stem with a foot of Latin a. The isolated one in "Da a nur ein
  konstantes Verhältnis ist" (p. 325, PDF 342) looks more like α (slanted loop, open tail);
  written *a* for consistency with the same quantity in the formulas. Please check.
- **Commas that print like full stops** (their tails barely print): read as commas where the
  sentence runs on: p. 315 fn (PDF 332) "Verhältnisschnitt, die" (comment in file), p. 318
  (PDF 335) "verloren gegangen sind, und" (comment in file), p. 320 (PDF 337) "daran, wo",
  "gethan, und", "vornehme, und". A zoom of "daran," on PDF 337 shows the faint tail.
- **"können." in bold** (p. 320, PDF 337): a wrong-font sort; written in ordinary type, with a
  comment.
- **Fig. 57 printed twice** (PDF 341 and 347, same block). Both kept as figures; the text's
  "Fig. 57" on p. 323 points to the first, on p. 330 to the second, and on p. 335 to the first.
  The second is placed after the paragraph it interrupts; Fig. 59 (a page of its own, p. 336)
  after the paragraph that runs across it.
- **Wider space between paragraphs** on p. 318 (PDF 335) before "Es wird also teils …": kept
  as an ordinary paragraph break, with a comment.
- **Fig. 59 labels the point *J*** that the text calls *I* (pp. 338–339, PDF 355–356; *I*
  confirmed on a zoom). Text kept as *I*; the description says *J* as drawn.
- Display (1) prints "AC . AH" with a baseline dot: written `AC\,.\,AH`.
- Hultsch's line numbers printed in small figures ("S. 662, 17", "S. 672, 21", "662, 18",
  "652, 8") written in ordinary figures (head comment).
- "2me série" (p. 320 fn 2) and "7ten", "6ten": raised endings written on the line.
- Page references to other chapters, with `XREF` comments (targets read from survey.yml page
  ranges; the content of each target is my guess, marked "probably"):
  p. 309 fn "S. 129, 130" → ch7 (PDF 146–147); p. 329 "S. 286" → ch13 (PDF 303);
  p. 332 "S. 209" → ch10 (PDF 226); p. 333 "S. 84" → ch3 (PDF 101);
  p. 342 fn "S. 188–189" → ch9 (PDF 205–206). "Anhang 1", "Anhang 2" are `xref`s to
  `appendix-1`, `appendix-2`. "S. 636", "S. 652", "S. 662", "S. 672", "S. 84" in the
  Pappus footnotes are pages of Hultsch's edition, not of this book.
- "im folgenden Abschnitt", "am Schlusse des vorhergehenden Abschnittes" left as words (no
  printed label).

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- p. 314 (PDF 331) "in Apollonius vier ersten Büchern" (no apostrophe).
- p. 322 (PDF 339) "angeschlosen".
- p. 324 (PDF 341) "ensprechenden"; again p. 341 (PDF 358).
- p. 326 (PDF 343) "bineingeschoben".
- p. 327 (PDF 344) "Kegelchnitte".
- p. 330 (PDF 347) "zwisen".
- p. 337 (PDF 354) "Hyberbel".
- p. 340 (PDF 357) "konnen".

## Unreadable

Nothing.

## Renumbered divisions

None (the chapter has no divisions).

## Conventions to add

- Greek words in the German prose and footnotes: `<foreign xml:lang="el">…</foreign>`, with
  accents and breathings as printed (as appendix-1 already does).
- A word set by mistake in a bold font of another face: ordinary type, with a comment.
- Commas whose tails barely print: read as commas where the sentence runs on; a comment only
  where the mark looks most like a full stop.
