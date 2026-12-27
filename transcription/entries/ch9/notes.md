# Notes: ch9, Bestimmung von Kegelschnitten durch fünf Punkte; … „sectio determinata“ (pp. 184–202, PDF 201–219)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, and ch10 (file, notes, review) as the
  model for this book's markup.
- Pass 1: manifest.md.  Pass 2: every page image looked at; prose from the OCR checked against the
  image; every formula read from 300-dpi zooms (600 dpi for the ± on PDF 214 and the denominator on PDF 210).
  Letter-spaced words were read off the page images (and zooms where the extent was in doubt) and marked `<em>`.
- Two figures cropped without their printed labels: `assets/ch9-figure-1` (Fig. 35, PDF 207) and
  `assets/ch9-figure-2` (Fig. 36, PDF 209).  Not redrawn.  Both are set beside the text in the original;
  here each `figure` follows the paragraph that wraps round it.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Displays: 8 on the pages, 8 `md` in the file (PDF 209: 2, PDF 210: 4, PDF 215: 2).  Footnotes: 9
  (PDF 203, 205, 206, 209, 212, 213 one each; PDF 215 three).
- No macros added to main.ptx.

## Structure and numbering

- No divisions; plain paragraphs.  Running heads not transcribed.
- The one printed equation label (1) (PDF 209) is `number="yes"`, `ch9-eq-1` (prints as 9.1); the reference
  "in (1)" (PDF 209) is an xref with custom text "(1)".
- References to Apollonius' propositions ("4tes Buch 25", "In 36", "in 53", "wie in 25", "Satz 53") and to
  Pappus' lemma "Satz 40" cite the ancient works, not this book: no link or XREF.
- Whole-entry references made xrefs: "Anhang 1" (PDF 205 fn) → `appendix-1`; "im siebenten und achten
  Abschnitt" (PDF 212) → `ch7`, `ch8`; "am Schlusse des vierzehnten Abschnittes" (PDF 206 fn) and "im
  vierzehnten Abschnitt" (PDF 217) → `ch14` (the first means the end of ch14; linked to the chapter).

## Looks wrong in the original (each confirmed on a zoom, kept as printed)

- PDF 204: "unter einem Kegelschitt" (for "Kegelschnitt").
- PDF 204: "an einer anderen Stellen" (for "Stelle").
- PDF 207: "sich in fünf Punkte A, B, C, D, E … schneiden" (for "Punkten").
- PDF 210: the last denominator of the first display is printed "TQ QS" with no product dot (600 dpi);
  written `TQ\, QS` with a comment.
- PDF 212: "einer vorläufige Behandlung" (for "vorläufigen").
- PDF 215: "die Punktpaare A, C og B, D" — "og" is Danish for "und"; kept.
- PDF 217: "in einem ihren Punkte" (for "ihrer").
- Spelling varies as printed: "konstruiren" (PDF 202, 209) beside "konstruieren" (PDF 210); "kontrolieren" (PDF 217).

## Faint marks (sensible reading kept, comment in the file)

- PDF 217: a small raised dot after "der Porismen," before "welche": taken for a speck, not transcribed.
- PDF 214: the ± is worn (the lower bar faint); read as ±.

## Judgments for the reviewer

- Letter-spaced extents (all read on the images): PDF 202 "eines Kegelschnittes durch vier Punkte",
  "Faktisch", "einen Kegelschnitt durch fünf gegebene Punkte zu konstruiren"; 203 "anderen Form", fn
  "Halley" (first only), "nicht"; 204 "faktisch"; 205 "Konon", "Nikoteles", "Apollonius"; 206 "Konons" and
  "kann" (not "Beweis"), "Nikoteles", "Apollonius die Beweise", fn "beide"; 207 "Satz über Polaren"; 209
  "Potenzsatzes", "Pappus", "einer Ellipse durch fünf gegebene Punkte"; 212 "direkten Konstruktion … geraden
  Linie", "die beiden Bücher über den bestimmten Schnitt"; 213 "Pappus", "die Reihe"; 214 "jetzt", "Theorie
  der Involution", "Gesamtinhalt"; 216 "können"; 217 "Desargues" (first only), "kann", "wo", "Grenzen";
  218 "allgemeinerer Natur", "verschiedenen Formen", "Projektivität", "die Involution".
- PDF 210: "woraus" stands in the left margin of the line of the last display; written as a word between
  two `md`s.
- PDF 212: the fraction AP.CP/BP.DP is set inside the text line, so it is inline `<m>`, not a display.
- Products with a printed dot are `\cdot` (as ch10); the ratio sign on PDF 215 is `:`.
- Footnote numbers restart on each page; the markup carries `<!-- Original: footnote N -->`.

## Renumbered divisions

None.

## Conventions to add

None new; followed ch10's practice (Sperrdruck → `<em>`, ordinal endings on the line, `\cdot` for the
product dot).

## Unreadable

Nothing.
