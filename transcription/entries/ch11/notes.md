# Notes: ch11, Elfter Abschnitt. „Körperliche Aufgaben“ (printed pp. 226–257, PDF 243–274)

## What was done

- Pass 1: read every page image of PDF 243–274 next to the OCR text; manifest in `manifest.md`.
- Pass 2: transcribed the chapter into `source/entries/ch11.ptx`, one page at a time. The prose comes from
  the OCR text, checked line by line against the page image; every formula, every Greek word and every
  doubtful word was read on a 300-dpi zoom (`zoom/`). Page comments mark each printed page.
- Figures: Figs. 40, 41, 42 cropped (`assets/ch11-figure-40/41/42.pdf|svg`); each crop was checked against
  a zoom of the same box. Captions are empty (the original prints only the label), with a description each.
- Pass 3: `./scan validate` is clean, and every reference has its target. One warning along the way
  (a typed degree sign) was fixed with `<degree/>`.
- Displays counted per page against the scan: 233: 1, 235: 2, 236: 1, 237: 5, 238: 6, 240: 2, 241: 3,
  242: 1, 243: 1, 246: 2, 250: 2, 256: 2 (three lines), 257: 2. The file matches.
- No macros added to `main.ptx`.

## Start and end

- Starts at the heading "Elfter Abschnitt." partway down p. 226 (PDF 243). The text above it, and the
  footnote at the foot of that page (its mark "erwähnt¹)" is in ch10's text), belong to ch10 and are left out.
- Ends at the foot of p. 257 (PDF 274), with a closing rule. ch12 starts on PDF 275.

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 244 (p. 227): "Pappus' Außerung" printed with a capital A and no umlaut (elsewhere "Äußerung").
- PDF 246 (p. 229): "der geometrischer Örter".
- PDF 255 (p. 238): "zu elimineren".
- PDF 256 (p. 239): "gieichbedeutende" (i for l).
- PDF 262 (p. 245): "viele Aufgahen".
- PDF 264 (p. 247): "Bedin-" / "dungen" (for Bedingungen).
- PDF 265 (p. 248): "ein Versuch sein, der später eingeschobenen ist".
- PDF 271 (p. 254): "mußten dann forfallen".
- PDF 260 (p. 243): "so muß X kleiner als DB": the point letter X stands where a length (DX) is meant. Kept.
- PDF 267 footnote 2 (p. 250): "Vergl. Anhang 1." with an Arabic 1, though the appendix is headed
  "Anhang I.". Kept, and linked to `appendix-1`.

## Faint marks (sensible reading kept, not questions)

- PDF 250: a speck inside "bestimmt" (broken t).
- PDF 262: a speck before "verschieden".
- PDF 267: specks after "oder" and "weder". They are not commas, so none is printed.

## Judgments for the reviewer

- Letter-spaced words (Sperrdruck) are `<em>`, as in ch1. Long spaced passages (PDF 256, 260, 261, 266)
  are one `<em>` each, with inline maths inside where the page has it (PDF 260).
- PDF 244 (p. 227): "weil" is printed in **bold** type. This is the only bold word in the chapter. It is
  `<alert>`. See "Conventions to add".
- Greek technical terms (PDF 243, 244) are `<foreign xml:lang="el">`, as in ch1.
- The stressed forms "éiner" (PDF 251 twice, 274) and "éine" (PDF 260 twice) keep their acute accent,
  as the ch1 review asked for "éine".
- Double quotes „…“ are `<q>`, single ‚…‘ are `<sq>`.
- Equation numbering: the printed run (1)–(11) restarts at (1) for Diokles' solution (PDF 273–274). Per the
  rule for books, every printed number has `number="yes"`, so PreTeXt numbers them 11.1–11.11 and
  11.12–11.16. The second run's ids are `ch11-eq-diokles-1` to `-5`. References were sorted by sense:
  "der ersten Gleichungen (5) [S. 238 ...]" on PDF 273 points to the *first* run's (5) (`ch11-eq-5`), and
  "(1) und (3)", "in (3)" and "Gleichung (4)" on PDF 274 point to the second run. The page reference
  "S. 238" is an xref, with that text, to `ch11-eq-5`.
- PDF 273 (1) and (2): each printed line holds two equations under one number. Each line is one `mrow`
  with `\qquad` between the two equations.
- PDF 255: the display after (6) runs over two lines, the second beginning with "=". That is two `mrow`s,
  unnumbered and not aligned.
- PDF 254 "sowie 2r = h + h', (3)" and PDF 255 "oder (k − h + r)² = ...": the word printed at the left of
  the display line is put in the text before the display.
- Figs. 41 and 42 are set at the left of the text in the original. Here each comes after the paragraph
  around it (Fig. 42 comes before the paragraph that refers to it, because that paragraph begins beside it).
- Cross-references: "S. 203" (PDF 243) goes to ch10 and is an XREF comment. "zweiten und siebenten
  Abschnitt" (PDF 246), "21sten" (252), "13ten" (261), "15ten" (257), "neunten" (268) and "Anhang 1" (267)
  are xrefs to the whole chapters ch2, ch7, ch21, ch13, ch15, ch9 and appendix-1. "In den beiden folgenden
  Abschnitten" (PDF 272) and "zu Anfang dieses Abschnittes" (265) are left as plain text.
- Text-size fractions (⅔ a, 4/27 a³, ½ DB) are `\tfrac`. The radical on PDF 274 has a full overline over
  "2 m/n", written `\sqrt{2 \frac{m}{n}}`.

## Renumbered divisions

None.

## Conventions to add

- **Bold type in the prose** (only "weil", PDF 244): write `<alert>`, to keep it apart from the
  letter-spaced `<em>`.
- **Greek words in German prose**: `<foreign xml:lang="el">` (ch1 already does this).
- **Equation runs that restart inside a chapter**: give the second run's ids a descriptive infix
  (`ch11-eq-diokles-N`), and decide each reference by its sense.
