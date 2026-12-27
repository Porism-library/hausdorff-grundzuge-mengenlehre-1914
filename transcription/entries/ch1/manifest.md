# Manifest: ch1, Erstes Kapitel. Mengen und ihre Verknüpfungen: Summe, Durchschnitt, Differenz

Printed pages 1–31, PDF 15–45. Starts at the chapter heading at the top of PDF 15; ends at the foot of
PDF 45 (Chapter II begins on a new page, PDF 46).

## 1. Front matter

Heading "Erstes Kapitel." over the title "Mengen und ihre Verknüpfungen: Summe, Durchschnitt,
Differenz." (PDF 15). No author line (the whole book is Hausdorff's). Title stored without the final
full stop; the chapter number comes from PreTeXt.

## 2. Divisions

| printed | PreTeXt | xml:id | PDF |
|---|---|---|---|
| § 1. Der Mengenbegriff | Section 1.1 | ch1-sec-mengenbegriff | 15 |
| § 2. Teilmengen, Differenzen | 1.2 | ch1-sec-teilmengen | 17 |
| § 3. Summe und Durchschnitt | 1.3 | ch1-sec-summe-durchschnitt | 19 |
| § 4. Prinzip der Dualität | 1.4 | ch1-sec-dualitaet | 21 |
| § 5. Differenzenketten | 1.5 | ch1-sec-differenzenketten | 22 |
| § 6. Symmetrische Mengen | 1.6 | ch1-sec-symmetrische-mengen | 24 |
| § 7. Ringe und Körper | 1.7 | ch1-sec-ringe-koerper | 28 |
| § 8. Folgen | 1.8 | ch1-sec-folgen | 31 |
| § 9. Folgen von Mengen | 1.9 | ch1-sec-folgen-von-mengen | 33 |
| § 10. σ-Systeme und δ-Systeme | 1.10 | ch1-sec-sigma-delta-systeme | 37 |
| § 11. Folgen reeller Zahlen und Funktionen | 1.11 | ch1-sec-folgen-reeller-zahlen | 39 |

References to "§ n" inside the chapter are `xref`s with the printed words as custom text.

## 3. Numbered and unnumbered items

Displays numbered in the original (numbering restarts in each §; printed at the left):

| printed | § | PDF | xml:id |
|---|---|---|---|
| (1), (2) | 3 | 20 | ch1-eq-3-1, ch1-eq-3-2 |
| (1) | 5 | 22 | ch1-eq-5-1 (braced system) |
| (2) | 5 | 23 | ch1-eq-5-2 |
| (1)–(4) | 6 | 25 | ch1-eq-6-1 … ch1-eq-6-4 |
| (5), (6) | 6 | 26 | ch1-eq-6-5, ch1-eq-6-6 |
| (α), (β), (γ) | 6 | 27 | ch1-eq-6-alpha, -beta, -gamma (hand `\tag`) |
| (7), (8) | 6 | 27 | ch1-eq-6-7, ch1-eq-6-8 |
| (9), (10) | 6 | 28 | ch1-eq-6-9, ch1-eq-6-10 |
| (1) | 8 | 31 | ch1-eq-8-1 |
| (1) | 9 | 33 | ch1-eq-9-1 |

Blocks (unnumbered in the original, set in spaced type):

| block | PDF | xml:id |
|---|---|---|
| definition (Ring) | 28 | ch1-def-ring |
| definition (Körper) | 29 | ch1-def-koerper |
| definition (σ-System, δ-System) | 37 | ch1-def-sigma-delta-system |
| theorem (ℜ Ring ⇒ ℜ_σ Ring) | 37 | ch1-thm-ring-sigma |
| theorem (σ-Körper ist δ-Körper) | 38 | ch1-thm-sigma-koerper |

Figures: Fig. 1 (PDF 19, ch1-fig-1, assets/ch1-figure-1), Fig. 2 (PDF 41, ch1-fig-2,
assets/ch1-figure-2). Neither has a caption beyond "Fig. n."

Footnotes: 18, numbered per page in the original (ids ch1-fn-…).

## 4. Numbering

Book-level publication file (chapter-prefixed: blocks and equations level 1). Printed numbers kept in
`<!-- Original: ... -->` comments; numbered displays get `number="yes"`; the Greek labels are hand
`\tag{\alpha}` etc. Equation references are plain `xref`s (PreTeXt's number); references to the Greek
labels are custom-text `xref`s.

## 5. Macros and notation

Added to `docinfo/macros`:

- `\FS` = `\mathop{\mathfrak{S}}\limits` — Fraktur Summe with its index set underneath (𝔖 with i, ik, ikl…).
- `\FD` = `\mathop{\mathfrak{D}}\limits` — Fraktur Durchschnitt with its index underneath.
- `\Lim` = `\mathop{\mathrm{Lim}}\limits` — set limit with the index under "Lim" (`\Lim_i \sup X_i`).

Written out: 𝔖(A, B) as `\mathfrak{S}(A, B)` when no index sits under it; complement `\bar{A}`;
disjoint sum Σ as `\sum\limits_i`; set inclusion ⊆/⊂ as `\subseteq`/`\subset` (conventions);
numeric ≦ as `\leqq`; congruence of systems ≡ as `\equiv`; lim inf/lim sup of numbers as
`\liminf`/`\limsup`; arctg as `\operatorname{arctg}`; Fraktur letters 𝔐 𝔑 ℜ 𝔎 𝔓 𝔔 𝔛 𝔜 ℨ as
`\mathfrak{…}`; hull subscripts ρ, κ, σ, δ (𝔐_ρ, 𝔐_κ, 𝔐_σ, 𝔐_δ, M_{σδ} …); finite sum/intersection
subscripts Latin s, d (M_s, M_d, X_{dσ}, X_{sδ}, PDF 44).

## 6. Bibliography

None. Names in the text: Georg Cantor, E. Zermelo, Dedekind, M. Pasch, Lebesgue (spaced type, `em`).

## 7. Figures

Crops by hand with `./scan crop` (boxes in points): Fig. 1 PDF 19 (222, 214, 94, 92); Fig. 2 PDF 41
(192, 323, 141, 78). Labels "Fig. n." left out of the crops (the label is the figure's number).

## 8. Render risks

Fraktur capitals with `\limits` operators (`\FS_{ikl\ldots}`); `\left\{\begin{aligned}…\end{aligned}\right.`
for braced systems (6.2, 6.4, 6.5, 6.6, 6.8, 6.9, 5.1); `\tag{\alpha}` on unnumbered rows.

## 9. Unreadable

Nothing unreadable. Margins cut in the scan (PDF 26, 28, 30 right; PDF 27 left; PDF 42 one letter):
letters supplied from the sense, commented in the source.

## 10. Looks wrong in the original (kept as printed)

See notes.md.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None (a 1914 book).
