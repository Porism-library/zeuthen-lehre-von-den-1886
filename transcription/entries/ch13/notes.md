# Notes: ch13, Körperliche Aufgaben (Fortsetzung); Apollonius' fünftes Buch

Printed pages 284–309, PDF 301–326.  File: `source/entries/ch13.ptx`.

## What was done

- Read the job, the skill (SKILL.md, scans.md, pitfalls.md) and `conventions.md`, and used
  ch1 as the model for the house style (empty figure captions, `xref text="custom"` for
  "Fig. N" and "(N)", `<em>` for letter-spaced words, straight apostrophes in
  "Apollonius'").
- Pass 1: manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against the page images; all
  mathematics read from the images, zoomed at 300 dpi for every display and dense inline
  formula (zooms in `zoom/`).  Page comments `<!-- page N (PDF M) -->` at each page start.
- Six figures cropped (`assets/ch13-figure-51` … `-56`), each without its printed
  "Fig. N." label, with a `description`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts in the file: 19 displays (page by page: 302: 3, 304: 3, 307: 1, 308: 8,
  312: 3, 315: 1, the same as the pages), 6 figures, 9 footnotes, 2 numbered equations.

## Cross-references

- Whole entries, as `xref`: "vorhergehenden Abschnitt" → ch12 (PDF 320, 322);
  "folgenden Abschnitt", "nächsten Abschnittes" → ch14 (PDF 323 fn, 324);
  "Anhang 1" → appendix-1 (PDF 313, 316, 317, 320 footnotes).
- Into other entries, as printed text with a comment:
  - PDF 303 fn: "S. 258" → `<!-- XREF: ch12, page 258 (PDF 275), ... -->` (the quoted
    passage from Pappus' fourth book).
  - PDF 312: "S. 91, Gleichung (2)" → `<!-- XREF: ch4, page 91 (PDF 108), Gleichung (2) -->`.
  - PDF 324: "S. 169" → `<!-- XREF: ch8, page 169 (PDF 186), ... -->`.
- Bracketed numbers like "[51]", "[5tes Buch, 51 und 52]", "[1—3]" cite propositions of
  Apollonius' fifth book (not in this book) and stay plain text; so do "Satz 19",
  "Satz 51", "Satz 52".

## Looks wrong in the original (kept as printed, both confirmed on zooms)

- PDF 312 (p. 295): "Hätte man in der Figur *F* auf der entgegengesetzten Seite von *T*
  angenommen": Fig. 54 has no point F (the sense suggests T on the other side of H).
  Kept with an "As printed" comment.
- PDF 318 (p. 301): "Weitläfigkeit" (missing u; PDF 310 has "Weitläufigkeit").  Kept, with
  a comment.

## Judgments for the reviewer

1. **PDF 314 (p. 297), twice: "ON ≦ OM".**  The page prints = set *above* < (the
   reverse stacking of ≦).  It means "not greater than"; written `\leqq`, matching the
   book's ≧ → `\geqq` rule, with a comment at each place.  Please confirm (conventions:
   see below).
2. **PDF 306 (p. 289): "je nachdem HO ≶ HO'"** is < above > → `\lessgtr`.
3. **PDF 302, 304, 309, 312: low dots as multiplication** ("y_1 . p/2", "CA^2 . CE",
   "2 . Viereck") are kept as "." on the line; the centred dots of PDF 308 ("CN/CA ·
   CA/CL") and PDF 309 ("CH/CN · EN/HE") are `\cdot`, as the page prints them.
4. **PDF 309 (p. 292)**: the run "Rechteck (O'G) = Rechteck (CG) oder Rechteck (O'E) =
   Rechteck (CD) = … Rechteck (EM)" is set in the line, not displayed, so it is two inline
   `m`s (the second runs across a line break as printed).
5. **PDF 323–324: φ, ψ** read as Greek \varphi (open form, as printed) and \psi.
6. **PDF 318 (p. 301): "Orts zu vier Graden"**: the page prints "Graden" (an older
   form of "Geraden"); kept without comment as a spelling of the time.
7. **PDF 310 fn**: "Satz VII des 2ten Buches über die Kugel und den Cylinder (Ausg. v.
   Heiberg, I, S. 232)": the title of Archimedes' work is not set off on the page; left as
   plain text rather than `pubtitle`.
8. **Paragraph breaks with extra space** (PDF 310 before "Hiermit haben wir", PDF 315
   before "Wenn alle Schriftsteller") are kept as ordinary paragraphs, each with a comment;
   they could be read as section breaks without headings.
9. **Footnote running over a page** (PDF 309 → 310): the note is kept whole at its mark,
   with a comment where its text crosses to page 293; the page comment for page 293 in
   the main text follows the footnote.
10. Raised ordinal endings ("5tes Buch", "6ten Buch", "5tem Buche", "2ten Buches",
    "5—7tes Buch") written on the line, as in ch1.

## Faint marks (kept at the sensible reading)

- PDF 304: speck over the final n of "Voraussetzungen" (OCR "Setzungeh").  Comment in file.
- PDF 319: speck on the h of "welche".  Comment in file.
- PDF 303: a stray mark before "als" ("Parameter 'als") is not transcribed.

## Conventions to add

- The sign = above < (PDF 314) is written `\leqq` (meaning ≤), like ≧ → `\geqq`.
- Low (baseline) multiplication dots in formulas are kept as "." ; centred dots as `\cdot`.

## Renumbered divisions

None.
