# Notes: ch4, Viertes Kapitel. Geordnete Mengen. Ordnungstypen

PDF 83-115 (printed 69-101), transcribed into `source/entries/ch4.ptx`.

## What was done

- Read the skill's SKILL.md, scans.md, pitfalls.md, the book's conventions.md and survey.yml,
  and the style of ch3.ptx (the neighbouring entry, already reviewed).
- Pass 1: manifest in `manifest.md` (7 sections, 9 theorem blocks, 12 footnotes, no figures,
  no numbered equations).
- Pass 2: prose from the OCR checked against each page image; all mathematics from the page
  images, with zooms (in `zoom/`) wherever a formula was dense, a sign could be one of
  several, or the page was faint. Page comments for all 33 printed pages (69-101).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added to `main.ptx`. No figures.

## Structure and markup decisions (for the reviewer)

- **Theorems.** Roman-numbered statements in spaced type (§ 4: I-IV, PDF 100, 104; § 7:
  I-III, PDF 113, 115) are `theorem` blocks with the bare numeral as `title`, as in ch3. Two
  unnumbered statements set as separate spaced paragraphs (PDF 108 "Eine Summe über ein
  stetiges Argument ...", PDF 109 "Jede geordnete Menge ist entweder zerstreut ...") are
  untitled `theorem` blocks (standing rule). Spaced statements in the middle of a paragraph
  (PDF 107 "Eine Summe dichter Mengen ...", PDF 108 "jeder Summand entweder stetig ...", PDF
  109 "eine Summe zerstreuter Mengen ...") are `<em>`. No "Beweis" is printed anywhere, so
  arguments are plain paragraphs.
- **Spaced type** (gesperrt) is `<em>` throughout, including run-in heads "Beispiele.",
  "Produkte endlich vieler Faktoren.", "Abzählbare dichte Typen." (PDF 91, 92, 95, 107, 112).
- **Type-sign lists** (PDF 85-86 and 88): the signs (ω), (ω*), (ω+ω) ... stand at the left
  margin like equation labels; written as `\tag{$\omega$}` etc. on `mrow`s with ids, so that
  the page references "S. 71, 72" and "S. 74" (PDF 91) and "S. 72" (PDF 96) are `xref`s to
  them. A stray dot well right of "1 2 3 4 · · ·" in the (ω) row on PDF 85 is taken for a
  speck.
- **The Doppelfolge** (PDF 86) is an `array` in a display.
- **Conditions (α), (β)** (PDF 85), the cases (1), (2), (21), (22) (PDF 90), (α)-(δ) (PDF
  108) and (α)-(ζ) (PDF 111) are paragraphs beginning with the printed label, as printed.
- **The "kongruent" definition** (PDF 110), three indented text lines with a footnote on the
  last, is a `ul` with `marker=""` (a footnote cannot sit in a display).
- **Footnote with a display** (PDF 87, `1 + 1 + 1 + ... = ω, 1 + 1 + 1 + ... = ℵ_0`): set on
  its own line in the footnote; PreTeXt's `fn` holds no `md`, so it is inline `<m>`, with a
  comment.
- **Summation signs** with the argument set above and the index below (Σ with J over i) are
  `\sum_{i}^{J}`.
- `≠` printed as =|= is `\neq` (scans.md). Upright "lim sup", "lim inf" are `\limsup`,
  `\liminf`; "tg" is `\operatorname{tg}`.

## Signs read on zooms (each one checked)

- **≶ (`\lessgtr`)**: a two-part sign, < over >, with no bar, at PDF 89 (`a_i ≶ a_k in S, je
  nachdem i ≶ k in J`, 433-dpi zoom), PDF 99 footnote (`Elementbeziehungen a ≶ b`), PDF 100
  (`der Zeichen ≶`), PDF 113 (`das ≶ b_1 ist, je nachdem a_2 ≶ a_1`). In each place i ≠ k
  or a ≠ b, so no equality case arises; it is not the three-line ⋚ of the conventions.
- **Set signs vs order signs**: between sets the rounded set sign, written `\subset`,
  `\supset`, `\subseteq`, `\supseteq`: F(b) ⊂ F(a) (86); A ⊇ M ⊃ 0 (100 fn); A ⊇ B ⊇ C
  (Theorems II and IV, 100, 104); A_a^b ⊂ M (101); A^a ⊂ M (102); Summanden ⊃ 0 (103);
  M ⊆ A (103); K, L ⊃ 0 (108); A_i ⊃ 0, B_i ⊃ 0 (109); the initial segments of § 5,
  A^p ⊂ P, P ⊂ A^q, P_1 ⊂ P_2, P_1 ⊂ A^p ⊂ P_2, P_1 ⊆ P ⊆ P_2, 𝔄 ⊆ 𝔓 (105); and
  α ∼ β ⊆ γ ∼ δ ⊆ ε ⊆ ζ between the sets (α)-(ζ) (111; 600-dpi zoom shows the rounded vertex).
  Between elements, numbers, cardinals and types: `\lt`, `\gt`, `\leqq`, `\geqq` (e.g.
  ≦ 0, ≧ 1 for reals, PDF 100; m ≦ a, PDF 103; ≦ 2^{𝔞𝔞}, ≧ ℵ, PDF 111-112).
- **η / n** (PDF 107, 114): η in (1+λ)… and η-formulas read by the descender; `(1 + λ)n`,
  `(λ + 1)n`, `λn`, `ηn`, `(1+η)n`, `(1+η+1)n`, `n = 1` are italic n.
- **Fraktur** 𝔞 = 𝔟 (PDF 87), Σ𝔞_i, 𝔟𝔞 = 𝔞𝔟 (95), T(𝔞), 2^{𝔞𝔞} (111); 𝔓, 𝔄, 𝔅 (105-106);
  𝔇 (88, 89, 97, 101, 102, 109); 𝔖 (88, 89); 𝔓A_i for the product (94).
- **ϑ** (PDF 107-108, 115) is `\vartheta` (the open, curled form). **ε** in (ε) and in the
  chain on PDF 111 is the curly ε, written `\varepsilon`.
- **z vs x** (PDF 100-101): the elements > M are the old-style italic z (`z > M`,
  `z = lim sup M`, `A^z`), those < M are x.
- **≃** (ähnlich) is `\simeq`; **≡** (kongruent, PDF 110-111) is `\equiv`.

## Faint or worn marks (kept at their sensible reading, with comments)

- PDF 95 is washed out (survey). Read on 300-600 dpi zooms. Supplied, with comments: the inner
  parentheses of `(a, q) = (a, (b, c))`; the opening parenthesis and lower index i in
  `(Σ_i^J A_i)* = Σ_i^{J*} A_i*`; the subscripts i of `𝔞_i` and `α_i` in "wenn 𝔞_i die
  Mächtigkeit des Typus α_i ist". The rest of the page is legible on zooms.
- PDF 93: after `Σ_a^A β = βα` and after "vom Typus α" the page shows small points where the
  lower-case words that follow need commas; read as commas.
- PDF 97: `{0, ..., 3. 2, 1}`: the mark after 3 looks like a point; read as a comma.
- PDF 101: the bars of |M| in "die früher definierte Menge |M|" are too faint to see;
  supplied.
- PDF 104 (Theorem III, "C in ·B") and PDF 115 (Theorem III, "Zahlen. ähnlich"): specks, not
  transcribed.
- PDF 112: the second plus in `Σ(a_i + ω* + ω)` carries a blot; read as +.
- PDF 113: in `A = {a_1, a_2, a_3, ...}`, `B = {b_1, b_2, b_3, ...}` two commas are worn and
  look like a point and a colon; read as commas.

## Looks wrong in the original (kept as printed)

- PDF 85: the first line of the display `P : (a, b), (b, c), (a, c)` ends with no comma,
  while the second ends with one. Kept, with a comment.
- PDF 97: `(ω2)* = ω*2 = ω*2*` — printed in that order (by the rule (BA)* = B*A* one
  expects ω*2* first); not an error of sense since 2* = 2. Kept.
- PDF 104: in § 5 a Schnitt is described with `m = lim inf N` (the last element of M as the
  lower limit of N). Kept as printed; it is the author's usage.

## References

- To other entries: Kap. II, § 4 (PDF 86) → `ch2-sec-nichteindeutige-funktionen`; "S. 43
  Anm." (PDF 99 footnote) → `ch2-fn-kollisionen` (the footnote on p. 43 about elements that
  are also sets); Kap. V (PDF 97) → `ch5`. Not yet transcribed, written with XREF comments:
  "Kap. VI, § 3" (PDF 94 footnote) `<!-- XREF: ch6, § 3 -->`; "Kap. VI, § 8" (PDF 114)
  `<!-- XREF: ch6, § 8 -->`.
- Within the entry: § 1, § 3, § 4, § 6 → section xrefs; "S. 71, 72", "S. 74", "S. 72" →
  the type-sign display lines; "S. 94" (PDF 115) → `ch4-p-theta-stetig`, the paragraph on
  PDF 108 that shows ϑ = 1 + λ + 1 stetig; Sätze I, II of § 7 → their theorems.
- The appendix (`appendix.ptx`) has XREF comments into this chapter (S. 70, 79, 90, 97, 99,
  Satz II of § 7); the § 7 theorem II is `ch4-thm-abzaehlbar-dicht-aehnlich`.

## Renumbered divisions

None. § 1-§ 7 are PreTeXt sections 4.1-4.7 in the same order.

## Conventions to add

- **≶**: the two-part sign < over > (no bar) is `\lessgtr` (PDF 89, 99, 100, 113). It is a
  different glyph from the three-line ⋚ of the conventions; in every place in this chapter
  the equality case is excluded.
- **≃ (ähnlich)**: `\simeq`.
- **≡ (kongruent, temporary relation in § 6)**: `\equiv`.
- **ϑ**: `\vartheta`; **ε**: `\varepsilon` (both match the printed open forms).
- **Upright lim sup / lim inf between ordered-set elements and sets**: `\limsup`, `\liminf`.
- **Σ with the argument set above and the index below**: `\sum_{i}^{J}`.
- **Type signs set as left-margin labels of example rows** (ω), (ω+1): `\tag{$...$}`.

## Not settled / for the reviewer

- Whether the left-margin type signs (PDF 85, 86, 88) should be `\tag` labels (chosen, so
  they can be cited) or text in a table.
- `\varepsilon` vs `\epsilon` for the ε of PDF 111 (shape is the curly ε).
