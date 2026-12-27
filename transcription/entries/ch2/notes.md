# Notes: ch2, Zweiter Abschnitt (printed pp. 39-63, PDF 56-80)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, figures.md),
  conventions.md, the survey, and ch1.ptx with its review, so as to follow the book's
  practice (ß for the ſs ligature, Sperrdruck as `<em>`, chapter references as
  `xref text="custom"`, figures with empty captions, `number="yes"` on printed (1)-(4)).
- Pass 1: manifest.md. Pass 2: prose from `./scan pagetext 56 80` checked line by line
  against every page image; every formula, the Greek and every doubtful word read on zooms
  (in `zoom/`). Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts in ch2.ptx: 25 page comments (pp. 39-63), 10 displays (p67: 2, p69: 1, p73: 1,
  p74: 2, p77: 2, p78: 2, the same as on the pages), 4 numbered equations (ch2-eq-1 to -4 =
  printed (1)-(4)), 18 footnotes, 3 figures (Fig. 9 with subfigures 9 a and 9 b, Fig. 10,
  Fig. 11), cropped as assets/ch2-figure-9a, -9b, -10, -11.
- The entry stops after "zu Gebote gestanden hat." on PDF 80, before "Dritter Abschnitt."
- No macros added to main.ptx.

## References to other entries (all `xref`, the targets exist)

ch1 ("ersten Abschnitt" PDF 61 fn 1 and PDF 73; "vorigen Abschnitt" PDF 62;
"vorhergehenden Abschnitt" PDF 67), ch1-figure-6 and ch1-figure-7 ("Figuren 6 und 7",
PDF 73), ch3 ("folgenden Abschnitt", PDF 66), ch4 ("4ten Abschnittes", PDF 79 fn), ch7
and ch8 ("siebenten und achten Abschnitt", PDF 78), ch19 ("dem 19ten", PDF 70), ch20
(PDF 78), ch21 (PDF 71, 72), appendix-2 ("Anhang 2", PDF 59 fn and PDF 61).

## Renumbered divisions

None. (Printed equations (1)-(4) show as 2.1-2.4 under the book's numbering; every
reference to them is an `xref` with the printed "(1)" etc. as its text. Fig. 9-11 get
PreTeXt's own numbers, as in ch1.)

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 56: "Definiton" (for Definition).
- PDF 60: "ausschließlich an Veränderung dieselbe von Benennungen" (sense wants "derselben"
  or similar).
- PDF 62: "in der stereometrische Untersuchungsmethode" (for stereometrischen).
- PDF 63: "zn deuten" (turned u); footnote "Mann kann nicht sagen".
- PDF 65: "das Werk eines einzelnes Mannes"; "solchen Uuterschied" (turned n).
- PDF 71: the denominator of y²/(x . x) has no subscript on the second x (the sense
  wants x . x₁, as in (2)); kept, with a comment.
- PDF 74: "welches zischen dem Scheitelpunkt" (for zwischen).
- PDF 77: "die mitlere Proportionale" (for mittlere).
- PDF 59 "musste" and PDF 78 "Verhältniss" are printed with plain ss and kept.

## Faint or broken marks (sensible reading kept, with a comment)

- PDF 66: "vor Apollonius" prints "Apcllonius", the o broken; written Apollonius.
- PDF 75: "Parabel" at the start of the page has a damaged l (looks like "Parabe!").

## Judgments for the reviewer

1. PDF 78, `y_1 (= \alpha(a - x))`: the first letter inside the bracket has the round loop
   with no upright stem of this book's Greek α; the second is the Latin a with a stem
   (zoom p78alpha, 600 dpi). Written α, a. Please check; it changes the formula.
2. PDF 73, "Gröfze": the page prints long s + z, the older ſz form of ß, not the usual ſs
   ligature. Written "Größe" with a comment, on the same ground as the ſs rule; if the
   reviewers prefer the letters as printed, it would be "Gröſze".
3. PDF 77, second display: the page prints the first and last ratios (AD/DZ and ZT/TE) in
   bold type. Written in ordinary type (clarity over typography), with a comment.
4. PDF 69, "Hyperbelastes": only "astes" is letter-spaced; written
   `Hyperbel<em>astes</em>`.
5. PDF 69, the fraction PM·PM₁/(PN·PN₁) begins a line of text ("... konstant.") and is
   therefore inline, not a display. On PDF 71 and 72 the fractions a/2, b/2, b²/a²,
   y²/(x.x), p/AA₁ and y²/(x.x₁) = ϰ also stand in lines of text: inline.
6. PDF 78: the two equations EZ·ZD = ET·ZA / "und" EZ·ZC = EL·ZA are one display of two
   lines with "und" at the left margin of the second; written as two aligned `mrow`s with
   `\text{und}` in the second.
7. Figures: Fig. 9 a and 9 b stand one above the other at the left of the text on PDF 67;
   as in ch1's Fig. 5 a/b they are subfigures in a `sidebyside`. Fig. 9 is placed after
   the paragraph it stands beside, Fig. 10 after its paragraph, Fig. 11 (printed mid-
   sentence on PDF 77) after the paragraph that ends on PDF 78. Each has a comment.
8. Wider gaps between paragraphs on PDF 66, 71, 74 and 75 have no heading or mark; only a
   comment records them.
9. Titles: `<pubtitle>` for Archimedis opera omnia, Zeitschr./Zeitschrift f. Math. u.
   Phys., Bulletin des Sciences mathématiques, Die Geometrie und die Geometer vor Euklid,
   Litterargesch. Studien ü. Euklid, Cantor's Vorlesungen, and "Über Konoide und Sphäroide"
   where it is cited as a title in brackets (PDF 74, 75). "Litterargeschichtliche Studien
   über Euklid" (PDF 58) is printed in „…“ and is `<q>` (conventions). Heiberg's
   article title on PDF 67 is `<articletitle>`. Descriptive mentions ("seiner Schrift über
   Konoide und Sphäroide") are left plain; "die Quadratur der Parabel" (PDF 76) and "Data"
   (PDF 73) are letter-spaced and therefore `<em>`.
10. PDF 63 "éiner Geraden" keeps its stress accent, as ch1 kept "éine".

## Conventions to add

- A product printed with a baseline dot ("x . x₁", "EZ . ZD") is written `\cdot` (ch1 does
  the same).
- The ſz form of ß (PDF 73 "Gröfze") is ß, like the ſs ligature (if the reviewers agree).
- Bold type inside a formula used only for emphasis (PDF 77) is written in ordinary type.
- The book's ϰ in this chapter (PDF 72, 73) is `\varkappa`, as the conventions already say.

## Unreadable

Nothing.
