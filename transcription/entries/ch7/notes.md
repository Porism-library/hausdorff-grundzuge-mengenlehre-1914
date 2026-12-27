# Notes: ch7, Punktmengen in allgemeinen Räumen (printed 209–260, PDF 223–274)

## What was done

- Read the job, conventions, survey and skill (SKILL.md, scans.md, pitfalls.md, identifiers.md,
  block-classes.md). Followed ch6's markup (theorem titles with the Roman numeral, `<em>` for
  spaced type and spaced names, `number="yes"` for (1), (2), …).
- Every page from 223 to 274 was read from 270-dpi zooms of its two halves, with the OCR text beside
  it; doubtful marks were zoomed at 500–600 dpi. Prose was checked against the image sentence by
  sentence; all mathematics was read from the image.
- Wrote `source/entries/ch7.ptx` (§§ 1–9, from the chapter heading on PDF 223 to the end of § 9 on
  PDF 274, before "Achtes Kapitel."), page comments at every printed page, cropped Figs. 4–8 into
  `assets/ch7-figure-4` … `8`, added one macro (`\subeqsup`) to `source/main.ptx`.
- `./scan validate`: clean; every reference has a target.
- Counts in the file: 9 sections, 32 theorems (15 with printed numerals or names, 17 unnumbered
  spaced statements), 5 definitions, 2 proofs, 2 axiom lists (3 + 4 items), 51 numbered or
  hand-labelled displays (44 `number="yes"`, 7 `\tag`), 25 footnotes, 5 figures.

## Conventions to add (choices this entry had to make)

1. **Small type.** Hausdorff sets the Euclidean examples in smaller type (he says so on PDF 228).
   No convention exists; I kept them as ordinary paragraphs, each passage bracketed by the comments
   `<!-- small type begins -->` and `<!-- small type ends -->`, so a later decision (e.g. `example`
   blocks) can be applied mechanically. The book needs one rule for this.
2. **≷** (> over <, "≷ 0" meaning ≠ 0), PDF 234: `\gtrless`.
3. **Set version of ⋚** (⊂ over = over ⊃, with the rounded set-sign vertices), PDF 235
   ("eine der drei Relationen A ⋚ A_β"): new macro `\subeqsup` =
   `\mathrel{\overset{\subset}{\underset{\supset}{=}}}`. Not seen in render yet; a reviewer should
   check it in the PDF build.
4. **=|=** (equals crossed by a vertical stroke): `\neq` (PDF 228, 235, 246, 256, 268), per the
   skill's rule for old signs.
5. **ρ** (printed in the curly form ϱ): `\rho`, as ch6 and ch10 write it.
6. **Italic Greek capitals Δ, Σ** (PDF 252, 267): `\Delta`, `\Sigma`.
7. **Overlined / underlined Lim** (abgeschlossener Limes, Limesgebiet, § 5):
   `\mathop{\overline{\mathrm{Lim}}}\inf A_n`, `\mathop{\underline{\mathrm{Lim}}}\sup A_n`; plain
   Lim with the existing `\Lim`.
8. **Number limits** lim inf / lim sup (§ 9): `\liminf`, `\limsup`; min, max: `\min`, `\max`.
9. **Set "≻ 0"** (A_n ⊃ 0, "non-empty", PDF 245, 259, 261, 265) written `\supset 0`, since it stands
   between sets (the null set 0).

## Flagged per conventions (⋚ not settled)

- PDF 223, "eine der drei Beziehungen a ⋚ b": at 600 dpi clearly < over = over > (three strokes):
  `\lesseqgtr`.

## Renumbered divisions

None. §§ 1–9 are PreTeXt sections 7.1–7.9.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 230, formula (5): "𝔖(A_r, B_r, …,)" has a comma before the closing bracket.
- PDF 243: no comma between A_γ and A_h in the list "A_i, A_r, …, A_γ A_h, A_j, …".
- PDF 245: the display "𝔖(S_1, S_2, …) = 𝔖(G_1, G_2, …) = S." ends with a full stop and the next
  line begins in lower case ("daraus").
- PDF 265: "wenn entweder M = 0 oder für M ⊃ 0) wenn …": closing bracket with no opening bracket.
- PDF 270: "größer ist als alle Zahlen von a (v > a)": lower-case italic a where the parallel clause
  has A.

## Judgments a reviewer should check

- **Theorem vs. emphasis for spaced type** (throughout). Spaced statements that stand as their own
  paragraph are `theorem`s/`definition`s (following ch6 and the standing rule); spaced phrases inside
  a running sentence (e.g. "oder in Worten: das Innere einer beliebigen Menge ist ein Gebiet …",
  PDF 229–230; PDF 242 "das Innere einer Menge und die Menge der Berührungspunkte …") are `<em>`.
- **Definitions with displays inside** (PDF 235, 236, 254): the centred lists "abgeschlossen, wenn
  A ⊇ A_β, …" are `md` with `\text{}`; the spaced defined words lose their spacing there (comment
  in the file). The definitions "in M abgeschlossen" (PDF 254) and "Relativgebiet" (PDF 254) are
  paragraphs with `<em>`, not `definition` blocks, because a numbered display sits inside them.
- **Footnote in a display** (PDF 235): the mark of footnote 2 stands after "insichdicht" inside the
  centred display; the `fn` is attached to "Häufungspunkte" just after the display (comment).
- **Footnote on a heading** (PDF 270, § 9 "Mengen reeller Zahlen.¹"): hung on the first word
  "Teils" (comment).
- **Footnote continuing on the next page** (PDF 233–234, footnote on the α-, β-, γ-points): one
  `fn`, with a comment where its text crosses to page 220.
- **Where small type begins and ends** was judged from the type size and line spacing: in § 5 the
  examples run from "Beispiele." (PDF 252) to the end of (η) (PDF 253); in § 7 from "In der
  euklidischen Ebene …" (PDF 261) to the end of the metric-space paragraph (PDF 262); in § 8 from
  "Beispiele." (PDF 267) to "… Flächenmaß konstruieren." (PDF 268). The paragraph about the set J
  and Fig. 8 (PDF 269) looked normal size and is not marked.
- **Fig. 4** (PDF 253): the left end label looks like "c" though the text calls the point a
  (perhaps a broken a); the description says so.
- **Display layout**: (2), (8), (12) of §§ 2–3 and (7) of § 3 are one numbered row with a left
  brace (`\left\{ \begin{array} … \right.`), since the original gives each a single number.
- **Subscripts r_β, r_γ** (PDF 267) are Greek on the 600-dpi zoom, kept as printed.
- **Worn marks read at their sensible value** (comments in the file, not questions): commas worn
  to dots on PDF 223, 233, 239, 241, 242, 243, 252, 257, 259, 261, 263, 267, 269, 271, 273; the
  heading comma "Divergente, kompakte" (PDF 243); worn subscripts A_j, A_hh in the footnote on
  PDF 241.

## Cross-references left for the linking script

`<!-- XREF: ... -->` to ch8 (§ 2, § 2 Satz I, § 3 Satz I, § 4, § 9, § 10, page 270) and ch9 (§ 1),
which are not transcribed yet. Links into ch1, ch4 and within ch7 are `xref`s.
