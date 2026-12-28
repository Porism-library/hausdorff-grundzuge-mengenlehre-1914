# Notes: Register (index), printed pp. [474]–476, PDF 488–490

## What was done
- Read the OCR (`./scan pagetext 488 490`) and checked every entry against 300-dpi zooms
  of both columns of each page (600 dpi for the places listed below).
- Wrote `source/entries/index.ptx`: the root `preface` (`xml:id="book-index"`, kept), title
  "Register" (the printed final full stop is dropped, as PreTeXt titles have none), the subheading
  "(Verweisung auf Seitenzahlen.)" as a paragraph, then one `p` holding one `ul marker=""`
  for each letter group, one `li` for each index entry. Entries continued over a line break
  are joined. The text is read column by column, as printed.
- Page comments: `page [474] (PDF 488)` before the heading material, `page 475 (PDF 489)`
  before "Index", and `page 476 (PDF 490)` inside the S group, before "Summe".
- `./scan validate`: clean, and every reference has its target.

## OCR corrections (the image was followed)
"Abschnitt 103" (OCR 108), "abzählbar 34" (84), "Index 35", "inverse … Ordnung 71" (Tl),
"Sprung 90" (W.), "Weg 336" (3386), "Rand" (Band), "δ-, σ-System" (Ö-, o-), "α-, β-, γ-Punkt"
(«-, f-, y-), "geschl." (geschi.), "Kategorie … 328." (the page prints the full stop).
The swung dash of the index (the repeated headword) is printed as an em dash; it is written
`<mdash/>`, attached or spaced as on the page.

## Judgments for the reviewer
1. **Page numbers not linked** (all pages). Rule 4 asks for page references to be `xref`s or
   `XREF` comments. The index has several hundred locators, each pointing into whichever chapter
   holds that printed page. Most chapters have no `xml:id`s at page level, so the locators are
   kept as printed text, with one comment at the head of the file saying so. If the book
   should link them, a script that maps printed page to the element can do it later.
2. **"Mittel—"** (PDF 489, Strecke entry): the line ends "Mittel-" with a hyphen and the next
   line begins "— 83". Read as "Mittel<mdash/> 83", following "Anfangs—, End—" just before it.
3. **Letter groups as lists**: the bold initials are typography and are not reproduced. The
   two-column layout is not reproduced either: each group is one list, in reading order.
4. Greek letters α, β, γ (PDF 489) and δ, σ (PDF 490) were read by shape. They are clearly
   Greek on the zoom, and they match the book's α-, β-, γ-Punkte and δ-, σ-Systeme.

## Faint or broken marks (kept at the sensible reading, with a comment in the source)
- PDF 488, "Ableitung einer Menge": the first "einer" has a broken e and looks like "eincr" at 600 dpi.
- PDF 488, "divergent· 230": a speck after the word; it is not a mark of the text.

## Looks wrong in the original (kept as printed)
- PDF 489: "Kogredienz 215" has no final full stop; confirmed at 600 dpi.

## Left out
- Running heads "Register." / page numbers 475, 476.
- The library stamp "4724 4 0" at the foot of PDF 490.

## Renumbered divisions
None.

## Conventions to add
- An index entry's swung dash (repeated headword) is written `<mdash/>`, attached to a
  following suffix ("<mdash/>menge") or spaced as printed ("total <mdash/> 311").
- The Register's page locators are kept as plain text (see judgment 1), unless the
  reviewers decide to link them.
