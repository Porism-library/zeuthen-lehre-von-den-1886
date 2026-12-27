# Notes: ch8, Achter Abschnitt (printed pp. 150–184, PDF 167–201)

## What was done

- Read the job, the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, the survey, and a
  finished chapter (ch5) and the reviewers' decisions, to follow the house style.
- Pass 1: manifest in `manifest.md`.
- Pass 2: `source/entries/ch8.ptx`, prose from `./scan pagetext` checked line by line against
  each page image; every formula, every Greek word and every doubtful letter read on zooms
  (300–600 dpi).  All 35 page comments are in place, from p. 150 (PDF 167) to p. 184 (PDF 201).
  The entry starts at the heading "Achter Abschnitt." and stops before "Neunter Abschnitt."
- Three figures cropped: `assets/ch8-figure-32`, `-33`, `-34` (PDF and SVG), each with an empty
  caption (the printed caption is the label only, as in the other chapters) and a description.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts: 8 displays (6 numbered, (1)–(6), and 2 unnumbered), which matches the pages: PDF 170: 2,
  172: 1, 173: 3, 174: 2.  There are also 2 formulas printed as displays inside footnote 1 of
  p. 157, set inline (see below).  The entry has 20 footnotes and 3 figures.

## Choices made (for a reviewer to check)

- **Letter-spaced words** (Sperrdruck) are `<em>`, including long spaced passages (PDF 168, 175,
  180, 182, 184, 191).  On PDF 180 the spaced run is taken to begin at "die Alten" (the "daß"
  before it looks unspaced).
- **Bold "dafs"** on PDF 195 (p. 178, "daß nämlich gewisse geometrische Örter ...") is the only
  bold word in the chapter.  It is written `<alert>`, as ch11 did for its bold word, with a
  comment.  It may be a wrong-font slip by the printer.
- **Footnote 1 of p. 157 (PDF 174)** holds two formulas that the page prints as displays
  (AC.BD = AB.CD + AD.BC, and a three-line chain AC.B'D' = … = … = …), with Fig. 33 set beside
  its text.  A footnote can hold neither a display nor a figure.  So the formulas are inline
  `<m>`, each with a comment, and Fig. 33 is a figure placed after the paragraph that holds the
  footnote.  The footnote's words "die nebenstehende Figur" are the link text of an xref to it.
- **Footnote 1 of p. 180 (PDF 197–198)** has three paragraphs in print ("Es ist mir …", "Das
  stimmt …", "So weit ich sehe …", "Selbst wenn …"; strictly four paragraph starts, the first
  three on p. 180 and p. 181).  A footnote holds no paragraphs, so they are joined, with a
  `<!-- New paragraph in the original. -->` comment at each break.
- **Fig. 32 and Fig. 34** are set in the text in the original (Fig. 32 across the page in the
  middle of a sentence on p. 153; Fig. 34 at the right of eleven lines on p. 169).  Each figure
  stands after the paragraph it interrupts, with a comment saying where it was printed.
- **Blank line on PDF 190** (p. 173) before "Für den Augenblick …", with no heading: kept as an
  ordinary paragraph break with a comment.
- **Product dots** (λ . CE/AE, B'F' . D'M', AC . BD) are `\cdot`, as the survey says.
- **Greek** is `<foreign xml:lang="el">`, read at 500–600 dpi: πόρισμα (PDF 191); εἰς πορισμὸν
  αὐτοῦ τοῦ προτεινομένου, πορίζειν (192); τόποι (195, 197); τόποι διεξοδικοί, ἀναστροφικοί,
  τόποι ἐφεκτικοί (twice), τόπος (twice), τόπος διεξοδικός (196); διορισμός (197).
- **Latin** "corollarium" (PDF 191, italic) is `<em>`, as ch22 does with its Latin words.
- **Titles** printed without quotes are `<pubtitle>`: Les trois livres de porismes d'Euclide …
  (PDF 178, 181, 187, 195), Litterargeschichtliche Studien über Euklid (187, 195, 197), Apollonii
  Conica (195), Aperçu historique (182), Géométrie supérieure (183).
- **Quoted passages** „…“ are `<q>`.  The Pappus quotation on PDF 185–186 runs across the page
  break inside one `<q>`.
- **"Punkte sind, nur parallel BA und BC"** (PDF 171): the page shows a comma with a speck
  above it, so it looks like a colon, and a stray mark before "BC".  Read as a comma, with a
  comment.  This does not change the sense.
- **"der zweiten,"** (PDF 199): the final n is broken at the top and looks like "u"
  ("zweiteu").  It is read as n, with a comment.
- **Spellings kept as printed, not misprints:** "besassen" (PDF 185, round double s, checked at
  600 dpi), "Zweckmässigkeit" (PDF 201, round double s), "bewerkstellen" (PDF 169).

## What looks wrong in the original (kept as printed, each zoomed)

- PDF 168 (p. 151): "Lösung dieser **Ausgabe**" for "Aufgabe" (round s, checked at 600 dpi).
- PDF 173 (p. 156): "Der Übergang **vom einem** Viereck" for "von einem" (checked at 500 dpi).
- PDF 177 (p. 160): "(**nmgewandelt** in ein Theorem)": a turned u.
- PDF 193 (p. 176): "kein Grund **verhanden**" for "vorhanden".
- PDF 195 (p. 178): "ist geometrischer Ort . . . ." is printed with four dots.  It is written
  `<ellipsis/>.`.
- PDF 197 (p. 180, footnote): "[**διορισμός**)": an opening square bracket and a closing round
  one.
- PDF 198 (p. 181): "alle die **Thoreme**" for "Theoreme".
- PDF 199 (p. 182): "die durch C gehen **zoll**" for "soll".

## References

- "vorhergehenden Abschnitt" (PDF 167): `<!-- XREF: ch7, Siebenter Abschnitt -->`.
  "vorigen Abschnitt" (176) is an xref to ch7.  "nächsten Abschnitt" (174) and "folgenden
  Abschnitt" (199, footnote) are xrefs to ch9.  "zweiten Abschnittes" (168) goes to ch2,
  "zehnten Abschnitt" (181) to ch10, "16ten Abschnitt" (184, footnote) to ch16, and "Abschnitte
  über die Erzeugung von Kegelschnitten durch eine bewegte Gerade" (196) to ch15.
- "Vorrede" (PDF 179, Apollonius' preface): xref to `appendix-1-section-whole-work` (the
  preface to the first book, which speaks of the third book's theorems on solid loci).
- Page references to other entries, as XREF comments: "S. 61" (PDF 168) → ch2, p. 61 (PDF 78),
  the paragraph "Bei Apollonius werden wir …" with EZ·ZD = ET·ZA.  "S. 82" (PDF 184) → ch3, p. 82
  (PDF 99), the tangent at D with Fig. 16.  "S. 123" (PDF 199) → ch6, p. 123 (PDF 140),
  Apollonius III 53–56.  ch3 and ch6 are not yet transcribed.
- Page references inside the entry are xrefs to paragraphs given ids for the purpose:
  "S. 171" (PDF 193) → `ch8-p-171`; "S. 175" (PDF 197, footnote) → `ch8-p-175` (Proklus's
  definition); "S. 169" (PDF 201) → `ch8-p-169` (the proof for the 10 porisms).
- Bracketed proposition numbers ([53–56], [54], [55 und 56], [3tes Buch, 53–56], [54–56]) are
  Apollonius' propositions and have no target in the book.  They have no XREF comment, as the
  ch10 review ruled.

## Renumbered divisions

None.

## Conventions to add

- **Bold type in the prose**: `<alert>` (as ch11 proposed; one word here, PDF 195).
- **Displays and figures inside a footnote**: the formulas are set inline with a comment, and
  the figure goes after the paragraph holding the footnote, linked from the footnote's own words.
- **Footnotes of several paragraphs**: join them, with a `<!-- New paragraph in the original. -->`
  comment at each break.

## Not settled

Nothing unreadable.  No letter whose Latin or Greek reading was in doubt: the line names a, b,
c, d (PDF 186–188, 194, 199) have the Latin a with an upright stem, per the conventions.
