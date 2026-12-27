# Notes: appendix-1 (Anhang I, Apollonius' Vorreden), printed pp. 499–506, PDF 516–523

## What was done
- Pass 1: looked at all eight pages; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/appendix-1.ptx`, from "Anhang I." (PDF 516) up to the line
  before "Anhang II." (PDF 523). The German comes from the OCR, checked line by line
  against 300-dpi zooms. **The Greek OCR was useless** (the survey marks PDF 516–521
  as weak pages), so every Greek word, accent and breathing was read from zooms at 400 dpi,
  with doubtful marks checked at 600–1200 dpi.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No mathematics, displays or figures (0 displays on every page, 0 in the file).
  Four footnotes, all present.

## Layout decisions
- **Parallel columns.** Sections 1–3 put the Greek and the German side by side. Each
  pair of matching paragraphs (the printed page lines them up) is one
  `<sidebyside widths="48% 48%">` holding a Greek `p` and a German `p`. The salutation
  lines are a pair as well. A page that turns inside a pair has a page comment in each
  column; the one in the German column is marked "German column". A page that turns
  between pairs (502, 504) has a single comment. The longest pair (§1, second pair) is
  about 47 printed lines of German. Please check in the PDF build that it fits on one page:
  LaTeX does not break a sidebyside across pages.
- The Greek is `<foreign xml:lang="el">`, as ch1 does. It is not italicized, though the
  Greek typeface is cursive.
- The salutation lines ("Apollonius grüßt den Eudemus.", and the Greek ones) are
  letter-spaced, so they are `<em>`, following ch1's rule for Sperrdruck. The words
  Maxima, Minima, Minimis and Maximis are letter-spaced in §4 and are `<em>`. In the
  first line of PDF 522, "Minimis" is not spaced and has no `<em>`.
- Spaced "Halleys" (fn, PDF 516) and "Halley's" (fn, PDF 523) are `<em>`. Italic
  *plura* is `<em>`.

## Footnotes moved (PreTeXt allows no fn in a title)
- PDF 516: footnote 1 on the appendix title ("Nach Halleys Ausgabe.") is hung on the
  Greek salutation of §1, the first words of the entry.
- PDF 521: footnote 1 on the heading of §4 ("Die letzten drei Vorreden …") is hung on
  the salutation of §4.

## Greek: readings a reviewer should check
- **Iota subscripts.** The printer sets them as a tiny stroke under ω, η or α. At 600 dpi
  that stroke is often invisible, but at 1000–1200 dpi it shows. I checked it at that zoom on
  τῷ, Εὐδήμῳ, Περγάμῳ, ἔκπλῳ (PDF 516), θαυμάσῃς, περιπίπτῃς (517), τῇ, περιφερείᾳ (518),
  Ἐφέσῳ, ἐπιβάλλῃ, αὐτῷ, ὑγιαίνῃς, Ἀττάλῳ (519) and τούτῳ (520), and found it every time.
  The remaining ones (τῇ, περιφερείᾳ, ἀντιγραφῇ, δεικνυμένῳ, τούτῳ on PDF 520; Εὐδήμῳ
  in §2) look the same at 400 dpi and are transcribed with the subscript.
- The typeface's curly theta (ϑ) and κ are written θ and κ (the plain, standard forms).
- Graves where a modern edition would put an acute, kept as printed: λοιπὰ, (PDF 516);
  αὐτὰ, (519); Περγαμηνὸν, (519); ἐκτεθεικὼς, (520); γὰρ, (521).
- PDF 521: ἡ δὲ. The mark over η is one hooked sign, read as a rough breathing. It
  looks like a breathing combined with an acute only at low zoom.
- PDF 516: Εἰ. The mark over ι is read as a smooth breathing alone.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)
- PDF 517, §1: **θεορήματα** with an omicron. The same word has an omega (θεωρημάτων) on
  PDF 518 and 520.
- PDF 519, §1: **εκδοθέντων**, with no breathing on the ε (the word is divided at a line end:
  "εκ-").
- PDF 520, §3 German: "weder von ihm **nach** von jemand anders" (for "noch").
- PDF 521, footnote to §4: "**Übersetznng**".

## Small judgments (not questions)
- PDF 517, German: "das" ends a line and "jenige" begins the next, with no hyphen. Joined
  as "dasjenige", with a comment.
- PDF 518, German: "richtig, vollendet". The mark after "richtig" is a small low dot. It
  looks like the worn comma of "das, was" one line below, so it is read as a comma, with a
  comment. Without it the phrase would read "richtig vollendet".
- PDF 522: raised specks after "Reihenfolge" and after "verhält" are not punctuation. Left
  out, with comments.
- Words divided at a line end are joined: dieselben, sobald, zusammenschreibend,
  durchzusehen, Vorherbestimmung, abgesehen, zusammenzufallen, and so on. "unter
  einander" and "kennen zu lernen" are printed as separate words and kept that way.
- The ſs ligature is written ß (daß, verfaßt, Fleiß, grüßt, muß, außerdem), as
  conventions.md says.
- Footnote PDF 518: "S. 676, 5-7" (the line numbers are in small type) is written with
  `<ndash/>`.
- Apostrophes ("Leb' wohl", "Halley's", "Apollonius'") are written as straight ', matching
  the placeholder title.

## References
- PDF 523, footnote: "Vergl. die Anmerkung S. 404" points to ch18, page 404 (PDF 421),
  to the footnote there on *plura*. ch18 is not transcribed yet, so the reference is written
  as printed, followed by `<!-- XREF: ch18, page 404 (PDF 421), … -->`.
- ch1 refers to the whole appendix ("Anhang 1"); its `xref` to `appendix-1` resolves.

## Renumbered divisions
| printed label | PreTeXt number | xml:id |
|---|---|---|
| Anhang I | the book's numbering for its first appendix | appendix-1 |
| 1. Vorrede zum ganzen Werk | section 1 of the appendix | appendix-1-section-whole-work |
| 2. Besondere Vorrede zum zweiten Buch | section 2 | appendix-1-section-book-2 |
| 3. Besondere Vorrede zum vierten Buch | section 3 | appendix-1-section-book-4 |
| 4. Besondere Vorrede zum fünften Buche | section 4 | appendix-1-section-book-5 |
| 5. Besondere Vorrede zum sechsten Buch | section 5 | appendix-1-section-book-6 |
| 6. Besondere Vorrede zum siebenten Buch | section 6 | appendix-1-section-book-7 |

PreTeXt prefixes the section numbers with the appendix's own number.

## Conventions to add
- Greek passages: `<foreign xml:lang="el">`, polytonic, with iota subscripts as printed.
  The cursive ϑ is written θ.
- Parallel Greek/German text: one `sidebyside` (48% 48%) for each pair of matching
  paragraphs. A page comment goes in each column when the page turns inside a pair.
- Salutation lines of letters, which are letter-spaced: `<em>`.

## Render risks for the worker
- Polytonic Greek (Greek Extended, U+1F00–1FFF) in the PDF build: check that no glyph is
  missing.
- The tall sidebyside pairs in §1 and §3 may overrun a page in LaTeX.
