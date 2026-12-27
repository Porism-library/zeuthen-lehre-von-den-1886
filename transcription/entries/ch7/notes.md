# Notes: ch7, „Der Ort zu drei oder vier Geraden“

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, figures.md), the book's
  conventions.md and ch2/ch10 as models for the book's markup.
- Pass 1: read all 25 pages (PDF 143–167) as images with the OCR beside them; manifest in
  `manifest.md`.
- Pass 2: wrote `source/entries/ch7.ptx` from the heading on PDF 143 to just before
  "Achter Abschnitt." on PDF 167.  Prose from the OCR, checked line by line against the page
  images (letter-spaced words marked `<em>`); every display and all dense inline mathematics
  read from 300-dpi zooms.  Four figures cropped (`assets/ch7-figure-28` … `-31`).
- Pass 3: `./scan validate`: clean, every reference has its target.
- Counts checked against the page: 20 displays (6 numbered), 12 footnotes, 4 figures,
  25 page comments.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 145: the footnote mark in the text is "1)", the footnote itself "2)" (only note on the
  page).  The note is attached to the mark; the comment records the mismatch.
- PDF 145: "dieserVorzüge" (no space); "gometrischen" (for "geometrischen").
- PDF 147, footnote 2: "lafst" without umlaut, written "laßt".
- PDF 151, footnote: "dargestelle" (for "dargestellte").
- PDF 152, footnote: "Kenntniss" (the book's usual spelling elsewhere is "Kenntnis"); kept.
- PDF 150: "den Satz von einbeschriebenen Vierecken" ("von", not "vom") – as printed.
- PDF 144: "daß" before "Apollonius eine vollständige Lösung besaß" is set in a bold face
  (wrong font); transcribed as plain text with a comment.
- PDF 161: the inline relation is `O'U'·U'T' = (a'/2)^2`, while the display a few lines below
  has `O'U'·O'T'` in its denominator.  Both are as printed; the reviewer may want to note it.
- PDF 164: "der zu AC parallele Halbmesser b", although b is elsewhere the length of the whole
  conjugate diameter.  As printed.

## Judgments for the reviewer

- Title: the placeholder's `<q>Der Ort zu drei oder vier Geraden</q>` kept; the printed full
  stop after the closing quote dropped (PDF 143).
- Run-in cases "1)" – "4)" (PDF 158–160) are kept as text at the start of their paragraphs
  (`p` with ids `ch7-case-1` … `-4`), not as `paragraphs` with titles, because PreTeXt would
  print "1)." with an added full stop.  ch10 used titled `paragraphs` for its "1." – "7.".
  Change if the reviewers prefer one form for the book.
- Equation (1) (PDF 162): two lines under one right brace with one number: one `mrow`
  holding `\left.\begin{aligned}…\end{aligned}\right\}`, `number="yes"`.  References
  "Gleichung (3)" and "Gleichung (6)" (PDF 165, 166) are `xref`s to `ch7-eq-3`, `ch7-eq-6`;
  PreTeXt prints its own numbers (7.3), (7.6).
- Footnotes printed in several paragraphs (PDF 151–152, three paragraphs) are joined into one
  `fn`, with comments where the paragraphs began.  The footnote of PDF 147 runs onto PDF 148
  and that of PDF 151 onto PDF 152; the page comments for those pages stand in the main text,
  and a comment inside the footnote marks the continuation.
- Figures are placed after the paragraph in which the page sets them (Fig. 28 and Fig. 31 sit
  beside the text in the original; Fig. 29 and Fig. 30 interrupt a paragraph).  Captions empty,
  as in the other entries.
- Letter-spaced book titles: *Principia* (PDF 152) and *Data* (PDF 157) are `<pubtitle>`
  (titles printed without quotes, conventions.md); *Geometria* (PDF 145) and
  *Litterargeschichtliche Studien über Euklid* (PDF 144, 147) likewise.
- PDF 149: "die specielle Form ist" – "Form" may be very slightly letter-spaced; the zoom does
  not show it clearly, so it is left plain.
- PDF 166: "nur éinen Satz" – the accent is printed (emphasis on "one"); kept as é.
- References to whole chapters ("im nächsten/folgenden Abschnitt", "vorigen Abschnitts",
  "neunten Abschnitt", "dritten Abschnittes") are `xref`s to ch8, ch6, ch9, ch3 with the printed
  words; "Anhang 1/2" are `xref`s to appendix-1/appendix-2.
- References into other entries, left as printed with XREF comments:
  - PDF 149 and PDF 158 (footnote): "Fig. 27" → ch6, Fig. 27.
  - PDF 157: "S. 113" → ch5, page 113 (PDF 130).
  - PDF 161: "III b" → ch3, III b (a labelled theorem of the first book in ch3).
  - PDF 161 footnote: "S. 106" → ch5, page 106 (PDF 123), proof of Satz 1 of the second book
    (probably).
- Radicals printed short (√λ, PDF 158, 159, 160) cover λ alone: `\sqrt{\lambda}`.
- No letter needed the a/α decision: all are Latin a by shape (zoomed on PDF 162, 163, 167);
  λ is clearly Greek.

## Renumbered divisions

None.

## Conventions to add

- Number ranges printed with a long dash ("54—56", "[24—29]", "S. 84—85") are written with
  `<ndash/>` (as ch1, ch14, ch15 already do).
- Run-in case numbers of the form "1)" kept as text (see Judgments) – or, if the reviewers
  prefer, titled `paragraphs` as ch10 does; one choice for the book is wanted.
- Multi-paragraph footnotes joined into one `fn`, with a comment where each paragraph began.

## Unreadable

Nothing.
