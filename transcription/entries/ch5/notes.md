# Notes: ch5, Wohlgeordnete Mengen. Ordnungszahlen (printed 101-139, PDF 115-153)

## What was done

- Pass 1: read the OCR of PDF 115-153 with `./scan pagetext`; manifest in `manifest.md`.
- Pass 2: every page read from zooms at about 300 dpi, in two halves per page; relation signs
  and doubtful glyphs re-read at 600 dpi. Prose was checked against the image line by line. The OCR
  loses the left edge of lines on several recto pages (PDF 127, 145, 147), and those lines were
  read from the image only.
- Pass 3: `./scan validate` is clean. Every reference has its target.
- Counts in `source/entries/ch5.ptx`: 7 sections, 39 page comments (pages 101-139), 167 `md`
  displays, 17 numbered equations, 12 theorems plus 1 principle, 15 footnotes, 1 image.

## Structure and numbering

- §§ 1-7 are sections 5.1-5.7; no division was renumbered beyond PreTeXt's own chapter prefix.
  **Renumbered divisions:** none.
- Theorems printed I, II, ... (restarting in each §) keep their block, with the numeral as `title`.
  References to them are `xref text="custom"` with the printed wording ("§ 2, II", "III").
- Equations printed (1)... (restarting in §§ 2, 4, 5) have `number="yes"`. PreTeXt numbers them
  through the chapter (5.1-5.17), and plain `xref`s show PreTeXt's number. The printed label is in
  the `Original` comment. This follows the practice of ch1 and ch3.
- Page references within the chapter ("S. 103", "S. 106", "S. 107", "S. 109", "S. 120",
  "S. 125") are `xref text="custom"` to paragraphs given ids on those pages.
- "S. 59" (PDF 142) points into ch3, page 59 (PDF 73), whose paragraph has no id: printed text plus
  an XREF comment. "Kap. VI, § 4" and "Kap. VI, § 9" are XREF comments, because ch6 is not yet written.

## Judgments for the reviewer

1. **Three-line relation signs (convention unsettled).** Read at 600 dpi each time:
   - PDF 118, display `α ⋛ β`: the top stroke is `>` and the bottom `<`. Written `\gtreqless`.
   - PDF 118 `(a_ξ ⋚ a_η für ξ ⋚ η)`, PDF 136 `α ⋚ β`, PDF 137 `𝔞 ⋚ 𝔟`, `α ⋚ β`, PDF 144
     `a_ξ ⋚ a_η`, PDF 151 `A ⋚ B für …`: `<` over `=` over `>`, often slanted. Written `\lesseqgtr`.
   - PDF 150, 151 (Zermelo's proof): the stacked *set* signs ⊃ over = over ⊂ (`also ⋛ A`, `⋛ A'`,
     `B ⋛ A_i`, `für A ⋛ B`) are written `\gtreqless`, and ⊂ over = over ⊃ (VIII, `A ⋚ B`) is written
     `\lesseqgtr`. No standard glyph exists for the set form. Each place has a comment.
2. **Unnumbered spaced statements.** A statement set as a paragraph of its own became a block: the
   transfinite induction principle (`theorem`, PDF 127), the inductive definition (`principle`, since
   no proof follows, PDF 127) and the bold Wohlordnungssatz (`theorem`, PDF 147). A spaced statement
   run into a paragraph with its proof after it in the same paragraph stays `em` inside the paragraph.
   These are on PDF 116 (Summe/Produkt wohlgeordneter Mengen), 137, 144 and 145.
3. **Zermelo's steps I-X** (PDF 150-152) are set in ordinary type as numbered paragraphs of the
   argument, not as spaced theorems. They are paragraphs that begin with their numeral, with ids for
   the internal references ("in II", "nach IV", "Aus VI, VII"). The numbered conditions 1.-3. are `ol`.
   On PDF 151, item 2 has two more clauses on lines of their own ("A' ist ein W." / "W' ⊂ W ⊆ A' ist
   ein W."). They are kept inside item 2, with a comment.
4. **"Das Schema"** (PDF 139) is a diagram of braces with no label or caption. It was cropped as
   `ch5-figure-1` and placed as a bare `image` with a description, not as a numbered `figure`,
   since the original prints no "Fig." for it.
5. **g'(α)** (PDF 129, display `κ_α = g(α) = μω + α`): the opening parenthesis is broken in the
   print and looks like a prime. It is read as `g(α)`, with a comment.
6. **ϰ** (PDF 129, 130, 135, 145): the print uses the curly kappa. It is written `\kappa`, the plain
   form.
7. **ν**: the finite-ordinal letter (PDF 120 ff.) has the shape of Greek nu, not italic v. Compared
   at 600 dpi on PDF 120 with the upright v of "von".
8. **≠** printed as + with a vertical stroke (PDF 149, 152): written `\neq`, as scans.md directs.
9. Sets vs order: `⊃ 0`, `A ⊃ X`, `A ⊂ B`, `W_α ⊂ A`, `W ⊆ Z`, the chain relations, etc. are written
   with set signs. `α ≦ β`, `𝔞 ≦ 𝔟`, `> W` (an ordinal above a set of ordinals) are written with
   order signs.
10. A faint dot after the first α in the inductive-definition principle (PDF 127) is not
    transcribed; there is a comment.
11. PDF 147 display `(α−1)+(α−1) > (α−1)+1 = α`: read at 600 dpi as a plain `>`.

## Looks wrong in the original (kept as printed, each confirmed on the image)

- PDF 129: "trivalen Fall" (for trivialen).
- PDF 143: `{μ_0, μ_1, μ_2, …` with no closing brace, and `W(ω_α` with no closing parenthesis,
  both at line ends.
- PDF 126 `ν_0 ν_1 … ν_m` and PDF 141 `(ξ, ξ+1) (ξ, ξ+2) …`, `(η, 0) (η, 1) …` without
  separating commas.

## Footnote displays

The footnote on PDF 130 has a display of its own (`f(μ^ω) = μ·μ^ω = μ^{1+ω} = μ^ω`). A footnote holds
no display in PreTeXt, so it is inline, with a comment, as in ch4.

## Conventions to add

- ⋛ (order, > over = over <): `\gtreqless`. ⋚: `\lesseqgtr`, also when slanted.
- Stacked set signs ⊃=⊂ / ⊂=⊃ (PDF 150-151): `\gtreqless` / `\lesseqgtr`, unless a reviewer wants a
  macro.
- Curly kappa ϰ: `\kappa`. Greek ν for finite ordinals (the shape tells it from v).
- φ: `\varphi` (as ch4 uses).
- ≠ printed as +| : `\neq`.
- Fraktur small 𝔵 𝔶 𝔪 and capitals 𝔎 𝔘 𝔙: `\mathfrak{…}`.
