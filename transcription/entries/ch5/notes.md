# Notes: ch5, Fünfter Abschnitt. Apollonius' zweites Buch (printed pp. 104-114, PDF 121-131)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, the survey, and ch2.ptx
  with its notes and review, to follow the book's practice (ß for the ſs ligature, Sperrdruck
  as `<em>`, chapter references as `xref text="custom"`, figures with empty captions,
  `number="yes"` on printed (1), (2), stress accents "éin"/"éine" kept).
- Pass 1: manifest.md. Pass 2: prose from `./scan pagetext 121 131` checked line by line
  against every page image; every formula, every footnote and each doubtful word read on
  300-dpi zooms (in `zoom/`). Pass 3: `./scan validate` is clean, and every reference has
  its target.
- The entry begins at the heading "Fünfter Abschnitt." partway down PDF 121 (after the
  end of ch4) and stops after "durch eine Parallele zur O'N' bestimmen." on PDF 131, before
  "Sechster Abschnitt."  Running heads and the signature mark "8" (PDF 130) are left out.
- Counts in ch5.ptx: 11 page comments (pp. 104-114); 12 displays, the same as on the pages
  (PDF 123: 2, 124: 1, 125: 1, 126: 3, 127: 4, 131: 1); 2 numbered display lines
  (ch5-eq-1, ch5-eq-2 = printed (1), (2)); 3 footnotes; 3 figures (Fig. 22, Fig. 23, Fig. 24
  with subfigures 24 a and 24 b), cropped without their printed captions as
  assets/ch5-figure-22, -23, -24a, -24b.
- No macros added to main.ptx.

## References

- To other entries, as `xref`: ch1 ("im ersten Abschnitt", PDF 129), ch3 ("dritten
  Abschnittes"/"dritten Abschnitt", PDF 125 twice, 126 twice), ch4 ("vorigen Abschnitt",
  footnote PDF 125).
- Into ch3, not yet transcribed, written as printed with an XREF comment:
  "Gleichung III" (PDF 125), "Fig. 14" (PDF 126), "I b" (PDF 126).
- Into this entry: ch12.ptx line 47 cites "S. 111" with `<!-- XREF: ch5, page 111 (PDF 128),
  use of a drawn conic in Apollonius' second book -->`.  The paragraph it means
  ("Von Satz 44 an löst Apollonius Aufgaben, welche vollständig gezeichnete
  Kegelschnitte betreffen, und diese werden, wenigstens teilweise, bei den Konstruktionen
  selbst benutzt", PDF 127-128) has `xml:id="ch5-p-gezeichnete"` for the link script.
- Bracketed numbers ([in 2], [10], [2tes Buch 1], [Satz 3]) are propositions of Apollonius'
  second book: plain text, as printed.

## Renumbered divisions

None. (Printed equations (1), (2) appear as 5.1, 5.2 under the book's numbering; every
reference to them is an `xref` with the printed "(1)", "(2)" as its text. The figures get
PreTeXt's own numbers, as in ch1 and ch2.)

## Looks wrong in the original (kept as printed)

Nothing confirmed. The OCR's "MI" (PDF 124, for HI), "Fig. 25" (PDF 125, for Fig. 23),
"Fig. 94 a" (PDF 130), "gehenem" (PDF 128, for gegebenem), "Unrichtiekeit" (PDF 129) are
all OCR errors; the page prints the right forms.

## Faint or broken marks (sensible reading kept, with a comment)

- PDF 127: "Grund-" at a line end has a broken d that looks like c; written "Grundlage".
- PDF 127: a speck before the △ in the second denominator of the △OBE/△TOM display.
- PDF 131: "erhält .man", a speck before "man"; not a stop.
- PDF 124 ("Tange°nte") and PDF 130 ("Augen· springt"): specks, ignored without comment.

## Judgments for the reviewer

1. PDF 123, footnote: the formula y² = (p/a) x'x'' (= (b²/a²) x'x'') is printed as a display
   inside the footnote; PreTeXt allows no `md` in `fn`, so it is inline, with a comment (as
   ch1 did).  The sign at the end, printed as > over < with a gap, is `\gtrless`.
2. PDF 126: the two ratios PR/MR = OS/QS and PR/OR = NS/QS form one display of two lines,
   with "woraus" at the left margin of the second; written as two aligned `mrow`s with
   `\text{woraus}\qquad` in the second (ch2's practice with "und").
3. PDF 127: "folglich" stands at the left margin on the line of a one-line display; written
   as a word of the paragraph before the `md`, with a comment.
4. The ratio MP²/(OM . MN) = p/a at the foot of PDF 130 stands at the end of a line of
   text, and the sentence continues on the next page: inline.  Likewise BC = CD = b/2
   (PDF 122), the two y² equations and (y' − y)(y' + y) = (b/2)² (PDF 124), c/2, OQ (= d/2)
   and 2 . QD/QE . QN (PDF 126) all stand in lines of text: inline.
5. Figures: Fig. 22 stands at the left of the paragraph "Die Beweise für die beiden Sätze"
   (PDF 123) and is placed after that paragraph (which ends on PDF 124); Fig. 23 stands at the
   top of PDF 126, in mid-sentence, and is placed after its paragraph; Fig. 24 a and 24 b,
   side by side at the foot of PDF 130, are subfigures in a `sidebyside` after the last
   paragraph. Each has a comment.
6. Sperrdruck read as `<em>`: "zweiten Buch", "konjugierten Durchmessern", "Asymptoten",
   "konjugierten Hyperbeln" (PDF 122), "Die Asymptoten" (PDF 122), "etwas" (footnote PDF
   123), "Konjugierte Hyperbeln" (PDF 125), "wenn" (PDF 128), "Housel" (footnote PDF 128),
   "nicht mehr", "haben könne" (PDF 129). "Abweichung" (PDF 130) looked spaced on the page
   image but is ordinary on the zoom.
7. PDF 129: "éin Paar Axen" and "éine Axe" keep their stress accents (as ch1, ch10, ch11).
8. PDF 128 footnote: "Liouville" (for Liouville's Journal de Mathématiques) is written
   `<pubtitle>`, being a journal cited by name without quotes (conventions).
9. PDF 122: "elementar-geome-/trischen" keeps its hyphen after "elementar", which is inside
   the line; the line-end hyphen is dropped.
10. PDF 129: "[in 49—53]" is a range: `<ndash/>` (as ch1 writes ranges).

## Conventions to add

- A product printed with a baseline dot ("p . a", "EF . FI") is `\cdot` (as ch1, ch2).
- △ and ∠ before point letters are `\triangle`, `\angle` (as ch12).
- The sign > over < (PDF 123) is `\gtrless` (ch10, ch13 use `\lessgtr` for < over >).

## Unreadable

Nothing.
