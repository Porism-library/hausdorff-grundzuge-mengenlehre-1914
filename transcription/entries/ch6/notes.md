# Notes: ch6, Beziehungen zwischen geordneten und wohlgeordneten Mengen (printed 139-209, PDF 153-223)

## What was done

- Pass 1: OCR text of PDF 153-223 with `./scan pagetext`; section titles from the contents page
  (PDF 14); manifest in `manifest.md`.
- Pass 2: every page read from two zooms at about 280-300 dpi (upper and lower half). Relation
  signs, doubtful subscripts and broken marks were re-read at 500-900 dpi. Prose was checked
  against the image line by line. On many pages the scan cuts off the last letters of lines at the
  right margin (PDF 156, 158, 160, 164, 174, 176, 182, 188, 192, 200, 202, 204, 206, 208, 210, 212,
  216). The cut letters were taken from the OCR, which saw a little more of the page, and from the
  sense. Each such page has a comment at its page marker.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts in `source/entries/ch6.ptx`: 11 sections, 71 page comments (pages 139-209), 306 `md`
  displays, 51 automatically numbered equations and 10 hand-tagged ones, 8 theorems, 31 footnotes,
  2 XREF comments.

## Structure and numbering

- §§ 1-11 are sections 6.1-6.11. **Renumbered divisions:** none.
- Theorems printed I, II, ... (restarting in each §) keep their block, with the numeral as
  `title`. References to them are `xref text="custom"` with the printed wording.
- Equations printed (1), (2), ... (restarting in §§ 4, 5, 6, 7, 9, 10, 11) have `number="yes"`,
  as in ch5, so PreTeXt numbers them through the chapter. The printed label is in the `Original`
  comment. Primed and lettered labels are hand-tagged: (9′) and (12′) in § 5, cases (a)-(d) in § 6
  (PDF 184) and § 7 (PDF 191).
- **§ 5 prints "(10)" twice**: on PDF 178 (A_k = Y_k + Z_k) and on PDF 180 (A = Σ A^(h) + Ā). Both
  are numbered automatically, with ids ch6-eq-5-10 and ch6-eq-5-10b, and the second has a comment.
  No later reference in the § points to either (10), so nothing is ambiguous.
- Page references inside the chapter ("S. 146, 158, 166, 167, 170, 171, 181, 203, 204") are
  `xref text="custom"` to paragraphs, footnotes or displays on those pages. Where a page
  reference points to a passage inside a paragraph that began earlier, the xref points to the
  nearest element with an id on that page: "S. 170" (PDF 191) points to case display (a) of § 6,
  and "S. 171 oben" points to the paragraph that ends at the top of p. 171.
- References out of the chapter: Kap. II § 2-3, Kap. III § 5, Kap. IV §§ 2, 3, 4, 7 (and Sätze
  I, II of IV § 4), Kap. V §§ 2, 4, 6, 7 (and V § 6, II and IV) are xrefs. "S. 39" points to
  ch2-eq-3-6, "S. 107" to ch5-p-partialsummen, "S. 109" to ch5-p-limeszahl-omega-eta, "S. 126" to
  ch5-fn-reste. Two page references have no target id yet and carry XREF comments: "S. 76"
  (PDF 164, ch4 § 2, p. 76) and "S. 131" (PDF 194 footnote, ch5 § 6, p. 131).
- Ids that other entries point at: the appendix cites "S. 146", "S. 158" and "S. 199", which are
  ch6-p-spezies-existenz, ch6-p-zwei-omega-stern and ch6-p-hahn. ch4 and ch5 cite Kap. VI §§ 3, 4,
  8 and 9, which are the section ids above.

## Judgments for the reviewer

1. **Three-line relation signs** (the ⋚ rule in conventions.md is unsettled, so every occurrence
   is listed). All were read at 600 dpi.
   - `\lesseqgtr` (< over = over >, usually slanted): PDF 154 (a′ ⋚ b′); 162 (a ⋚ b and the three
     lines of the lexicographic definition); 163 (a ⋚ b, a_i ⋚ b_i); 166 (a ⋚ b); 175 (x ⋚ y für
     x_i ⋚ y_i); 205 (a ⋚ b); 207 (a ⋚ b, ⋚ 0, ⋚ 1); 211 ((α,p) ⋚ (β,q) für qα ⋚ pβ, α(⋚)β,
     |α|(⋚)|β|); 212 (a(⋚)b); 214 (α ⋚ β, a ⋚ b); 215 (α−β ⋚ 0, a−b ⋚ 0, α ⋚ β, a ⋚ b); 216
     (f(α) ⋚ f(β)); 218 (α ⋚ rε_i).
   - `\gtreqless` (> over = over <): PDF 212 (je nachdem f(a) ⋛ f(b)) and PDF 216 (je nachdem
     α(⋛)β). In both places the inversion is what the sense requires.
   - `\gtrless` (> over <, two parts and no bar, read at 900 dpi): PDF 219 (β′ ≷ β für α ≷ β) and
     PDF 220 (a ≷ b, je nachdem α ≷ β).
2. **Order sign between sets.** "A < B" (PDF 155), "P′ < Q′" (PDF 157) and "A < B" (PDF 156) are
   relations of order between subsets of an ordered set ("jedes Element von A geht jedem Element
   von B voran"). The glyph is the sharp order sign, so it is written `\lt`.
3. **Set signs** follow the conventions (between sets): ⊃ 0, J_k′ ⊃ 0, H ⊃ 0, J^k ⊃ H, G ⊂ J,
   F ⊂ G, H ⊂ J, 𝔇(K_ab, K_bc) ⊆ K_ac, 𝔖(J_ab, J_bc) ⊇ J_ac, H_0 ⊆ J, A_k0 ⊆ A_k, K_0* ⊆ J*,
   Δ ⊆ Γ, Δ′ ⊆ Δ_η, "Anfangsstück ⊆ J" (PDF 219). PDF 167 prints "aller Teilmengen (≧ 0)"; it is
   written `\supseteq 0` (set sign with double bar), as printed, though ⊃ 0 is what is meant
   elsewhere.
4. **Unnumbered spaced statements made blocks.** The Satz on cofinality of lexicographic complex
   sets (PDF 181) is a `theorem` without title. The two statements "Also: die Cantorschen Produkte
   ..." and "Speziell: die Cantorschen Potenzen ..." (PDF 186) are one `theorem` with two
   paragraphs, keeping "Also:" and "Speziell:" inside. Other spaced passages that run inside a
   paragraph (definitions, the case headings I and II on PDF 217-218, Hahn's theorem on PDF 213)
   stay `em` in the paragraph.
5. **Assumptions (A), (B), (C)** (PDF 185-186) are paragraphs beginning with their letter. They are
   conditions of the argument, not theorems.
6. **ν / v.** The type letter in § 7 (PDF 189-191) and the indices λ < μ < ν < π (PDF 206) are
   upright-looking ν, written `\nu`. They were compared with the italic v of "u < v" on PDF 218,
   which is a different, rounder glyph.
7. **ρ / ϱ.** The print uses the curly ϱ throughout. It is written `\rho`, the plain form.
8. **Fraktur letters**: 𝔴 (PDF 160), 𝔞 𝔟 (PDF 160, 165), 𝔪 𝔦 𝔢 (PDF 165), 𝔥 and 𝔶 (PDF 193-194).
   𝔶_ξ is read as Fraktur y (the cardinal of η_ξ).
9. **ζζ** in the main diagonal c_ζζ (PDF 159) is read at 600 dpi as ζ, not ξ, and kept, though
   the tableau uses ξ.

## Supplied or broken marks (each has a comment in the source)

- PDF 160: the "1" of 3^𝔴 − 1 lies beyond the scan edge (`UNREADABLE` comment, supplied from the
  OCR and the count). Footnote 2's "< ω_α": subscript half cut off, closing period lost.
- PDF 194: in "𝔶_{ξ+1} ≦ Σ 2^{ℵ_ξ} = ℵ_{ξ+1} · 2^{ℵ_ξ}" and the next display "… = 2^{ℵ_ξ}", the
  last exponent prints as a bare ℵ with a blank where the subscript should be. **Raise this one:**
  a bare ℵ means the continuum in this book. The subscript ξ is supplied (`UNREADABLE` comment)
  because the sum before it and the next line require 2^{ℵ_ξ}.
- PDF 219: the prime of the second β′ in "(α − β) − (α − β′) = β′ − β" did not print. It is
  supplied (`UNREADABLE` comment).
- PDF 205: the sign in "a ≡ (a_1, a_2, …)" is worn. It is read as ≡ because the footnote attached
  there defines ≡.
- PDF 200: in the last line of (5), "ρ_{m−1} = ξ_m", a blank and a dot stand before ξ_m, as if a 1
  had not printed. The value is the same either way.
- Minor marks, kept at their sensible reading: PDF 167 the double bar of ∥ printed as one broken
  stroke; PDF 171 "darstellt," (the comma looks like a period); PDF 178 two dots for three in
  "( .., x_h"; PDF 183 {x_h} with x broken like r; PDF 189 a worn ≡; PDF 192 the star of ω_ψ* half
  cut off; PDF 197 and 201 a point for a comma in a list; PDF 203 the bars of α|α_1, ω|1 etc. faint
  or missing; PDF 207 the = in "ma = (…)" worn to two dots; PDF 213 two worn ≡; PDF 220 "in"
  printed as "i:"; PDF 221 e_0 twice with a broken crossbar (looks like c_0), and a stray point
  after "kann".

## Looks wrong in the original (kept as printed, each confirmed on the image)

- PDF 180: a second equation label "(10)" in § 5 (see above).
- PDF 189: "απ = α(1 + ν + 1) + αν′ = α(1 + ν) + απ." is as printed (zoomed at 464 dpi).
- PDF 191: "Homogeneität" (twice) beside "Homogenität" (PDF 189, 203); PDF 201 "Grenzwerth"
  beside "Grenzwert" (PDF 200).
- PDF 202: the element characters "c_0σ c_σ0 c_1σ …" are listed without commas.
- PDF 203: "bei ungeradem α mit α_{m−1}" (for "bei ungeradem m α mit α_{m−1}").
- PDF 208: "R. Hamilton" (for W. R. Hamilton).
- PDF 214: "ein Element von Γ − ϱΓ″ (Γ″ = Γ − Γ′)" as printed (one might expect Γ′ − ϱΓ″).
- PDF 220: "zu zeigen, das jede dieser Summen" ("das" for "daß").

## Conventions to add

- Three-line order signs: `\lesseqgtr` for < over = over > (upright or slanted), `\gtreqless` for
  the inverted form; the two-part sign > over < (no bar) is `\gtrless` (ch4 already uses
  `\lessgtr` for < over >). Signs in parentheses for "infinitely small/large/finite" are written
  `({\lt})`, `(=)`, `({\gt})`, `(\lesseqgtr)`.
- Incomparability "a ∥ b" is `\parallel`; congruence of complexes "a ≡ b (ω_ξ)" is `\equiv`, and
  "≢" is `\not\equiv`; similarity ≃ is `\simeq` (as in ch4).
- Ditto marks („) in tables set as displays are written `\text{„}`.
- Proper names in letterspaced type ("G. Frobenius", "H. Hahn", "Cantorsche") are written with
  `em` on the name only, as in ch5 ("<em>Cantor</em>sche").

## Comparison and build

Not done: this job only validates. The worker and reviewer build HTML and PDF. Render risks worth
a look in the build: `\text{„}` inside mathematics (PDF 161, 204), `\cfrac` (PDF 200), and the
`alignat` tables (PDF 158, 161, 181).
