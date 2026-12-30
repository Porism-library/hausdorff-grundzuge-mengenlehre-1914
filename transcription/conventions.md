# Transcription conventions: Grundzüge der Mengenlehre

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/hausdorff-grundzuge-mengenlehre-1914-glyphs.png`.

## Glyphs

- **set inclusion ⊂ / order <**: The set-inclusion sign is flatter and wider with a rounded vertex (like a squashed ⊂); the ordinary order sign < has straight arms meeting in a sharp point. Hausdorff says (PDF 17) the set signs only resemble < > and are to be kept distinct. Write the set sign \subset / \supset, and the order sign < / >. Context agrees: the set sign stands between sets, the order sign between numbers, types or elements of an ordered set. Write: `\subset, \supset; <, >`. (see PDF 17, 18, 84)
- **set inclusion ⊆ / ≦**: The double-barred set sign (A ≦ B, 'A ist Teilmenge von B') is a separate glyph. At 300 dpi its upper part has the rounded vertex of the set sign ⊂, while the numeric ≦ (PDF 26, 'p + q ≧ i') has straight arms meeting in a point. Hausdorff also says (PDF 17) the set signs are to be kept apart from < >. At 150 dpi the two look alike, so decide by meaning: between sets write \subseteq / \supseteq; between numbers, order types, ordinals or elements of an ordered set write \leqq / \geqq (double bar, as printed). Write: `\subseteq, \supseteq; \leqq, \geqq`. (see PDF 17, 26, 40) Settled in review of ch1; do not flag occurrences.
- **Misprinted punctuation**: A comma (or other mark) that the page plainly leaves out or adds, in a list or a display, is kept as printed and not supplied. Put an XML comment next to it saying so. A mark that is only faint or broken is read as the mark, with a comment. (see PDF 23, 32, 34, 44)
- **a / α**: Italic a has a straight right stem and leans; α is rounder, nearly upright, with the right side open and a small tail ending to the right. α is an ordinal or order type, a an element. Write: `a, \alpha`. (see PDF 118)
- **o / σ**: σ has a horizontal tail out to the upper right; o (and the digit 0) is a closed oval with no tail. Write: `o, \sigma`. (see PDF 37)
- **w / ω**: ω is round with two bowls and no serifs, sitting on the line like a wide w with curved strokes; it is always the ordinal ω (also ω_1, ω_α, ω*). Lower-case italic w is not used as a variable in the passages seen; capital italic W is the set W(α). Write: `w, \omega`. (see PDF 118)
- **Fraktur small letters (cardinals)**: Cardinal numbers are Fraktur 𝔞, 𝔟, 𝔠, 𝔡 ..., heavier and more angular than italic a, b. Write \mathfrak{a}, \mathfrak{b}. Not to be read as italic letters. Write: `\mathfrak{a}, \mathfrak{b}, \mathfrak{c}`. (see PDF 61)
- **Fraktur capitals 𝔖 𝔇 𝔛 𝔜**: Sum and intersection are Fraktur 𝔖 and 𝔇; systems and limit sets use Fraktur 𝔛, 𝔜, 𝔐, 𝔅 ... Write \mathfrak{S}, \mathfrak{D}, \mathfrak{X}, \mathfrak{Y}. The plain Greek Σ is used only for a sum of disjoint sets and for numeric sums. Write: `\mathfrak{S}, \mathfrak{D}, \mathfrak{X}, \mathfrak{Y}`. (see PDF 40, 20)
- **⋚ (stacked less-equal-greater)**: A three-line sign: < over = over >, meaning 'according as less, equal or greater'. Write \lesseqgtr (and \gtreqless for the inverted form). Write: `\lesseqgtr`. (see PDF 118) The full-size photograph of PDF 118 shows the sign plainly: < over = over >, slanted. (Settled 2026-12-30 from the list of open questions.)
- **η / n**: η (order type of the rationals) has a long descender on its right stroke below the baseline; italic n (a finite type or natural number) sits entirely on the baseline. Both occur side by side in 'η = η + η = η2 = ηn' (PDF 114). The OCR reads η as n throughout; always read from the image. Write: `\eta, n`. (see PDF 114, 118)
- **ℵ (aleph)**: Hebrew aleph, 'Alef', for infinite cardinals: ℵ_0, ℵ_1, ℵ_α, 2^{ℵ_0}; ℵ without subscript is the power of the continuum. Write \aleph. Write: `\aleph_0`. (see PDF 13, 73)

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
