# Notes: ch1, Erster Abschnitt (printed pp. 1–38, PDF 18–55)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, figures.md), `conventions.md`,
  `survey.yml`, the publication and project files.
- Pass 1: looked at every page image of PDF 18–55 beside the OCR text; manifest in `manifest.md`.
- Pass 2: transcribed the whole chapter into `source/entries/ch1.ptx`, prose from the OCR checked
  line by line against the page images, every formula from the images (zooms in `zoom/`).
  Page comments `<!-- page N (PDF M) -->` at each printed page; original numbers in comments.
- Cropped the figures (`assets/ch1-figure-*`), checked each crop by eye.
- Pass 3: `./scan validate` is clean ("validation: clean; references: every one has its target").
  No HTML/PDF build was made (not this job's).
- `source/main.ptx` was not changed (no macros needed).

## Counts (checked against the pages)

- Numbered displays: 5 ((1)–(5) → (1.1)–(1.5)); unnumbered displays: 17 (per page in the manifest).
  Display count matches the page images on every page, except PDF 45's footnote display (see below).
- Figures: 8 numbered (Fig. 5 as one figure with subfigures a, b), plus the repeat of Figs. 3 and 2.
- Footnotes: 28.

## Judgments a reviewer should check

1. **ß (conventions not settled).** Every ß in this file stands for the printed long-s + s ligature
   ("dafs", "Gröfse"); the file's head comment says so. Flagging each of the several hundred
   occurrences one by one would bury the text in comments, so the flag is one comment for the file;
   if the reviewer decides for "fs", every ß in `ch1.ptx` can be replaced mechanically (there is no
   other ß in the chapter).
2. **Letter-spaced type (Sperrdruck) → `<em>`**, including spaced personal names (Apollonius, Euklid,
   Cantor, Tannery, …), whose extent was read on zooms. Unspaced mentions of the same names are plain.
3. **Greek α vs Latin a.** PDF 26 (αx + βy + γz + … = d) and PDF 48 (αx² ± ax ± B = 0; "Multiplikation
   mit α", "αx", "αx²"): read as α from the glyph (open loop with tail, no stem/foot), different from the
   Latin a beside it on PDF 48, and in line with the author's footnote on PDF 26 (small Greek letters
   for ratios). PDF 26's α in the display is less distinct than PDF 48's; the footnote settles it.
4. **Euclid II list (PDF 29)**: the labels 1.–10. at the left are Euclid's proposition numbers, written as
   `\text{1.}` … in an unnumbered aligned display, not as equation numbers. Later "Gleichung 4",
   "Sätze 2 und 3", "[in 4]" are left as plain text (they name Euclid's propositions).
5. **Repeated Figs. 3 and 2 (PDF 47)** are set as two bare images in a `sidebyside`, with no `figure`, so
   that they are not numbered again; their printed captions "Fig. 3." / "Fig. 2." are therefore not shown
   (said in the comment and in their short descriptions).
6. **Figures with run-around text** (Fig. 4, PDF 33; Fig. 6, PDF 49; Fig. 8, PDF 54) are placed after the
   paragraph they stand in; Figs. 1–3 (PDF 30) after the paragraph they interrupt; Fig. 7 (head of PDF 50)
   after the paragraph that runs across the page break.
7. **Footnote displays.** PDF 45, footnote 2, prints x² − 3y² = 1 and 3y² − x² = 2 as a two-line display;
   PreTeXt allows no `md` in `fn` (validation rejects it), so they are inline, with a comment.
8. **Footnote of three paragraphs** (PDF 33–34, footnote 1) joined into one `fn`, with comments marking the
   paragraph breaks and the page turn.
9. **Quoted title**: Marie's „Histoire des Sciences Mathématiques et Physiques" (PDF 20, fn 2) is printed in
   quotation marks; written as `pubtitle` (no `q`), so it appears italic, not in quotes.
10. **Page reference** "(S. 18)" on PDF 48 → `<xref ref="ch1-eq-2" text="custom">S. 18</xref>`
    (equation (2) is on p. 18).
11. **Product dot** "a.b", "M.a", "EC.EB" written `\cdot`, as the survey's notation suggests.
12. "**z. B**" on PDF 54: no full stop is visible after the B on the zoom; kept as printed, with a comment.
13. Raised ordinal endings (17ten, 20sten, 7te–9te, 10tem) are written on the line.
14. Footnote 2 on PDF 45: its mark stands after the full stop of the display "AD² − 2CD² = 2AC² − BD².²)";
    the `fn` is placed right after that display.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 23: "allgemeinn" (for allgemein).
- PDF 24, fn 1: "bestimmer" (for bestimmter).
- PDF 26: "selbsverständlich".
- PDF 28: "durh" (for durch), in letter-spaced type.
- PDF 32, fn 1: "Mathetiker" (hyphenated "Mathe-/tiker", for Mathematiker).
- PDF 37: the solutions of x + y = a, xy = b² are printed x = (a + √(a² − b²))/2, y = (a − √(a² − b²))/2;
  for these equations the radicand would be a² − 4b² (the printed form fits xy = b²/4, the equation of
  PDF 42). Kept as printed.
- PDF 41: "übereinsimmt".
- PDF 44: "den fehlenden Sätzen 9–10" — printed so; possibly meant "folgenden"; kept.
- PDF 51: "desselben Buch" (for Buchs).
- PDF 54: "Apollonius Lehre" without apostrophe (elsewhere "Apollonius'").
- PDF 55, fn 2: "zn beweisen" (for zu).
- PDF 21: the display a₀/a₁ = a₁/a₂ = a₂/a₃ = …. aₙ₋₁/aₙ has no "=" between the dots and the last ratio.

## References to other entries

- `<xref ref="ch20">` "20sten Abschnitt" (PDF 27), `ch15` "15ten Abschnitt" (PDF 38), `ch3` "dritten
  Abschnitt", `ch4` "vierten Abschnitt" (PDF 51), `appendix-1` "Anhang 1" (PDF 38).
- "Fig. 15" (in ch3) and "Fig. 17" (in ch4), PDF 51, are left as printed with XREF comments in the source.

## Renumbered divisions

None.

## Conventions to add

- Letter-spaced type (Sperrdruck), including spaced personal names, is `<em>`.
- Raised ordinal endings ("17ten", "3tes") are written on the line.
- Greek words in the prose are `<foreign xml:lang="el">` with polytonic Unicode.
- The ⋛ sign (> over = over <, PDF 19) is `\gtreqless`.
- The small printed ½ is `\tfrac{1}{2}`; the product dot is `\cdot`.
- A woodcut printed again with its old number is a bare `image` (in a `sidebyside` when there are two),
  not a new `figure`, so that the figure numbering stays with the printed numbers.
- A display inside a footnote is set inline (PreTeXt allows no `md` in `fn`), with a comment.

## Files

- `source/entries/ch1.ptx` (the chapter), `transcription/entries/ch1/{manifest.md,notes.md,zoom/}`.
- `assets/ch1-figure-{1,2,3,4,5a,5b,3r,2r,6,7,8}.{pdf,svg}` used; `assets/ch1-figure-5.{pdf,svg}` is a
  stray first crop of Fig. 5 a, not referenced (the job's commands cannot delete it).

## Correction after the first check

- Fig. 5 (page 28, PDF 45): the `sidebyside` for Figs. 5 a and 5 b had widths `56% 64%`
  (120%), which broke the build. Now `46.5% 53.5%`, the same proportions, adding up to 100%.
