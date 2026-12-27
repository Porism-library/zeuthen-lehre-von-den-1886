# Notes: preface (Vorrede), pp. VII-XIV, PDF 10-17

## What was done

- Read all eight page images. Took the prose from `./scan pagetext 10 17` and checked it
  against the images line by line; zoomed in on the epigraph (PDF 10), the letter-spaced
  passages (PDF 11, 13), the footnotes (PDF 13, 15) and the doubtful words (PDF 11, 17).
- Wrote `source/entries/preface.ptx`: an epigraph, prose paragraphs, four footnotes, place/date
  and signature. Page comments `<!-- page VII (PDF 10) -->` … `<!-- page XIV (PDF 17) -->`;
  one extra comment marks where the second footnote runs onto PDF 15.
- `./scan validate`: clean, and every reference has its target.

## OCR errors corrected (the page prints the right word)

"dals/dafs/mufs" etc. are the ſs ligature, written ß (conventions.md); "allen m" → "allein in"
(PDF 11); "Vollständiekeit" → "Vollständigkeit" (PDF 13, twice); "leıne"/"zennt" → "lerne"/"kennt";
"Zusammenhanes" → "Zusammenhangs"; "Inmhaltes" → "Inhaltes"; "kurzeefalst" → "kurzgefaßt"
(PDF 13); "Flülfsmitteln" → "Hülfsmitteln", "inachen" → "machen", "welehe" → "welche"
(PDF 14); "Gantor" → "Cantor", "sabe/segenüber" → "gabe/gegenüber", "hineinleste" →
"hineinlegte", "bitte ich." → "bitte ich," (PDF 15); "Kuklid" → "Euklid", "Physiqwes" →
"Physiques", "geüht" → "geübt" (PDF 16); "3isten" → "31sten", "2Ö0sten" → "20sten",
"senau" → "genau", "Kjsbenhavn" → "Kjøbenhavn" (PDF 17).

## Looks wrong in the original (kept as printed)

- PDF 10, epigraph: "les grand géomètres" (for "grands").
- PDF 17, line 4: "naturwissenschafliche" (no t before -liche), confirmed on a zoom.

## Judgments for the reviewer

1. **Epigraph (PDF 10).** PreTeXt allows no `epigraph` in a `preface` (validation refused it),
   so it is a `blockquote` with a two-line `attribution`. "Paul Tannery" is letter-spaced → `<em>`;
   "Bulletin des sciences math." (roman) → `pubtitle`.
2. **Letter-spaced words → `<em>`** (same as ch1): Inhalt, Chasles, Euklid (PDF 11); die Lehre
   von den Kegelschnitten; the whole phrase "eine geometrische Wiederherstellung … zu geben und
   zu begründen"; Apollonius (first instance only), Euklids, Archimedes, Housels (PDF 13);
   finden, Pappus (first instance) (PDF 14); Proklus, Eutokius, Halleys, Cantor, Hankel, Chasles
   (PDF 15); Bretschneider, Allmanns, Paul Tannery, Heibergs, Maximilien Marie, Marie,
   Apollonius (PDF 16); Fischer-Benzon, Höst (PDF 17). I checked "Form" (PDF 11) on a zoom:
   normal type.
3. **Titles → `pubtitle`**: the italic book titles (Cantor, Hankel, Bretschneider, Allman, Marie)
   and the roman journal names "Liouville's Journal" (PDF 13) and "Hermathena" (PDF 16). The
   italic comma after "Mittelalter" and "Euklid" is left outside the title. "Schriften der
   Gesellschaft" (PDF 17) is left as plain text, since it reads as a description and not a title.
4. **References to other entries (PDF 11, 17).** "Im Schlußabschnitte dieses Buches" →
   `xref` to ch22 (the last Abschnitt) with the printed word as custom text; "im 12ten und 19ten
   … im 20sten und 22sten Abschnitt" → `xref`s to ch12, ch19, ch20, ch22 with custom text.
5. **The short centred rule** under the last paragraph on p. XIII (PDF 16) is kept only as a
   comment; PreTeXt has no element for a thematic break.
6. **Place/date and signature** (PDF 17) are two plain paragraphs. The original sets the date in
   small type and the signature in bold sans-serif at the right.
7. **Footnotes** are all printed "1)" (numbered afresh on each page). The second runs from
   PDF 14 to PDF 15 and is one `fn`.
8. Raised ordinal endings ("31sten", "3ten", "6te", "12ten", …) are written on the line, as in ch1.
9. Words split at a line end are joined: Darstellungsform, Darstellungsmittel, Lehrgebäude and
   Gedankengang follow the forms the entry prints mid-line. "historisch-geometrische" and
   "Fischer-Benzon" are hyphenated mid-line and keep their hyphen.

## Renumbered divisions

None.

## Conventions to add

- An epigraph in front matter where PreTeXt refuses `epigraph` becomes a `blockquote` with
  `attribution`.
- Roman (unquoted) journal names such as "Liouville's Journal" and "Hermathena" are `pubtitle`.
