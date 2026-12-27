# Notes: appendix-2 (Anhang II, printed pp. 506–507, PDF 523–524)

## What was done
- Pass 1: manifest written (`manifest.md`). Entry begins under the rule after Anhang I on PDF 523
  and runs to the foot of PDF 524. PDF 525 is the digitizer's end leaf ("Hosted by Google"), so
  the scan ends on PDF 524.
- Pass 2: German prose from the OCR checked line by line against 300-dpi zooms; the Greek column
  read entirely from zooms (300 dpi, 600 dpi for breathings, accents and iota subscripts), since
  the OCR of the Greek is useless.
- Pass 3: `./scan validate` clean; every reference has its target.

## Layout
- The original prints the Greek text of Pappus (left) and Zeuthen's translation (right) in
  parallel columns. Each printed page is one `sidebyside` (48% / 48%), Greek `<foreign
  xml:lang="el">`. The page split keeps the PDF layout manageable (a single sidebyside cannot
  break across a PDF page).
- The Greek word "τεμνο-/μένων" is divided across the page turn (PDF 523/524); the whole word is
  put in the first sidebyside, with a comment.

## Could not settle / for the reviewer
- **The entry is incomplete in the scan.** The German translation breaks off mid-word, "wird das
  an-", at the foot of p. 507 (PDF 524); the volume's remaining page(s) are not in the scan.
  Transcribed as far as the scan goes, "an-" kept, with a comment.
- **Title**: printed "Pappus' Mitteilungen²) über Apollonius 8 Bücher über die Kegelschnitte."
  (no apostrophe after Apollonius, digit 8). The placeholder/survey title ("Apollonius' acht
  Bücher") was replaced by the printed one (PDF 523). The `Original` comment was updated to
  match. The survey's entry title may need the same correction.
- **Footnote on the title** (mark ²) on "Mitteilungen", PDF 523): PreTeXt allows no `fn` in a
  title, so it hangs on the Greek column's heading "Κωνικῶν ή.". Footnote 1 on that page
  ("In Halley's Ausgabe steht plura …") belongs to Anhang I and was left out.
- **Greek numerals** (PDF 523, 524): the page prints "δ'" and "γ'" with a following stroke, the
  same glyph as the elision mark of "δ'"; numerals are written with the Greek numeral sign ʹ
  (U+0374), elisions (ἐπεὶ δ', οὐδ') with the plain apostrophe U+0027 (the validator rejects
  U+2019). The numeral letters for 8 and 5 are printed as ή and έ, with an acute, in "Κωνικῶν ή",
  "ή κωνικῶν τεύχη" and "τεύχη έ" (PDF 523, confirmed at 600 dpi); kept as printed.
- **Iota subscripts** (ἑκάστῳ PDF 523; τῇ, τομῇ, τετραγώνῳ PDF 524) are small and faint; read as
  present (the mark is visible at 600 dpi under ἑκάστῳ and τετραγώνῳ, less clearly under the
  η's of τῇ/τομῇ). Do not change the sense.
- Breathings checked at 600 dpi: ὃς (PDF 523), ἣν, οἱ, αἱ, αὐτοῦ (PDF 524).

## Looks wrong in the original
- Nothing found.

## Conventions followed / to add
- Followed: ſs → ß (Anschluß, hieß, groß); letter-spaced names → `<em>` (Hultsch at its first,
  spaced occurrence, Heiberg; the second, unspaced "Hultsch" plain); book titles none.
- **Conventions to add**: (1) Greek numerals printed with a following stroke → U+0374 ʹ; Greek
  elision → U+0027. (2) Parallel Greek/German columns → one `sidebyside` per printed page,
  Greek in `<foreign xml:lang="el">`.

## Renumbered divisions
- None.

## Counts
- Displays: 0 on PDF 523, 0 on PDF 524. Figures: 0. Footnotes: 1. xml:ids: `appendix-2`,
  `appendix-2-fn-1`.
