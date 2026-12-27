# Notes: ch10 (Zehntes Kapitel, Inhalte von Punktmengen; printed pp. 399–448, PDF 413–462)

## What was done

- Read job.yml, the skill (SKILL.md, scans.md, pitfalls.md), survey.yml, conventions.md, the
  reviews of ch1 and the appendix, and the head of ch1.ptx for the house style.
- OCR text of PDF 413–462 read in full to plan the divisions. Every page was then read from
  278-dpi zooms in three bands. Doubtful marks were checked at 430–600 dpi. Prose was checked
  against the image sentence by sentence, and the mathematics was read from the image only.
- Wrote the whole chapter, from the "Zehntes Kapitel" heading on PDF 413 to the closing rule on
  PDF 462, in `source/entries/ch10.ptx`, with page comments `<!-- page N (PDF M) -->`.
- Fig. 53 (PDF 449) cropped with `./scan crop 449 212 98 122 68 53` into `assets/ch10-figure-53.*`.
  I checked the edges by zooming the same box: all three labels are inside, and the caption is
  left out. The figure has an empty caption, since the page prints only "Fig. 53.", and a
  `description`.
- Macros added to `source/main.ptx`: `\UpInt` (`\overline{\int}`) and `\LoInt`
  (`\underline{\int}`) for the upper and lower integrals of § 5–6. Nothing else in that file
  was touched.
- `./scan validate`: clean, and every reference has its target.
- Procedure: the manifest (`manifest.md`) was written at the end, from the finished file. I did
  not write it before pass 2 as the skill asks. Its contents were planned from the OCR read-through
  before writing.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 1 … § 6 | 10.1 … 10.6 | ch10-sec-problem, ch10-sec-peano-jordan, ch10-sec-lebesgue-mass, ch10-sec-beispiele, ch10-sec-integral, ch10-sec-differentiation |
| § 4, I | 10.4.1 | ch10-subsec-lineare-gebiete |
| § 4, II | 10.4.2 | ch10-subsec-dyadische-brueche |
| § 4, III | 10.4.3 | ch10-subsec-kettenbrueche |
| § 4, IV | 10.4.4 | ch10-subsec-messbare-funktionen |

The Roman parts I–IV of § 4 are run-in spaced heads in print. They became subsections because
§ 5 and § 6 cite "§ 4, IV". Every reference to them is an `xref` with the printed text. Other
entries (the appendix) citing "Kap. X, § 4, IV" etc. can link to these ids.

## References

- Inside the entry, all `xref`. Page references to this chapter ("S. 401", "S. 402", "S. 412",
  "S. 413", "S. 414", "S. 415", "S. 416", "S. 418", "S. 419", "S. 427", "S. 432", "S. 435",
  "S. 438") are `xref text="custom"` to the paragraph or theorem meant. Paragraph ids made for
  this: ch10-postulate, ch10-p-spaltung, ch10-p-innere-masse-folge, ch10-p-gleichzeitig-absteigend,
  ch10-p-approximation-g-delta, ch10-p-abgeschlossen-aeusserer, ch10-p-umgekehrte-nicht,
  ch10-p-unmessbare, ch10-p-beispiel-p-n, ch10-p-konvergente-folge, ch10-p-integral-beliebig.
  "S. 401" for the P_x (PDF 443) and "S. 402" both point to ch10-p-spaltung, the paragraph that
  begins on p. 401 and continues on p. 402.
- To other entries: "Kap. I, § 6" and "Kap. I, § 11" are `xref`s to ch1-sec-symmetrische-mengen and
  ch1-sec-folgen-reeller-zahlen. "Kap. VIII", "Kap. IX" and "Anhang" are `xref`s to the entries.
  Comments are left for "Kap. VIII, § 11" (PDF 417 fn), "IX, § 5" (PDF 440), and the page
  references S. 21 (ch1), S. 136 (ch5), S. 254 (ch7), S. 279, 321, 329, 330 (ch8), and S. 393,
  396 (ch9).

## Looks wrong in the original (kept as printed, each checked at 600 dpi)

- PDF 438: "Die Ableitung der fraglichen Funktion φ(α, β, ϑ) nach ϑ": Greek α, β, where the
  function was defined as φ(a, b, ϑ) (PDF 437).
- PDF 441: "deren Limes f(x) = f_n(x) also wieder meßbar ist": no "lim" before f_n(x).
- PDF 456: "Summen Σ μ̄_i δ_i ≧ μ_i δ_i": no Σ on the right-hand side.
- PDF 441: "von der Klasse (M, M)": both letters are italic M as printed. I could not tell whether
  a different second letter (𝔐, N) was intended; kept.

## Faint or broken marks read at their sensible reading (commented in the source)

- PDF 413 (faded page): the "(" before "oder, wenn man will, „unendlich große“)" is not visible.
  It is supplied because the closing ")" is printed. The marks after "Volumen" and "sein" look
  like colons on the faded page; read as semicolons, like "Länge;" in the same sentence.
- PDF 428: two specks after the comma of (6), not transcribed.
- PDF 447: in "(x_{i−1}, x_i)" the first x is broken and looks like r; read as x.
- PDF 415, 416: separators inside {x, y, z, …} and {…, x − 2α, …} look slightly heavy; read as
  commas.

## Judgments for the reviewer

- **Theorem blocks.** Spaced statements that stand as sentences of their own became `theorem`s
  (list in manifest.md § 3). Two of them begin in lower case as printed, because they continue a
  sentence after "umkehrbar:" or "Also:" (PDF 429 "wenn …, so sind die Mengen A_n in A meßbar";
  PDF 443 "bis auf eine Menge vom Maße Null …"; PDF 452 "eine in (a, b) integrable Funktion …").
  On PDF 421 only the first clause "Der innere Inhalt bleibt bei Weglassung der Randpunkte
  ungeändert;" is spaced. The theorem holds that clause, and the rest of the sentence follows in a
  paragraph (commented). Spaced statements inside a sentence stay `em` (PDF 420 "eine Differenz
  meßbarer Mengen …", 432, 441, 442, 449, 453, 461).
- **Definitions.** Only the two set-apart spaced definitions (äußerer Inhalt, PDF 417; äußeres
  Maß, PDF 422) are `definition` blocks. Defined words in running text (innerer Inhalt, meßbar,
  oberes/unteres Integral, …) are `em`.
- **Proof.** The page prints "Beweis." once (PDF 448), and it is a `proof`. Elsewhere the
  arguments are plain paragraphs.
- **Set signs.** ⊆/⊇ between sets and ≦/≧ between numbers follow conventions.md. ⊃ in "G ⊃ 0"
  (PDF 431) is the proper superset sign between sets.
- **Glyphs.** Curly φ is written `\varphi` (outer content/measure), ε `\varepsilon`, ϑ
  `\vartheta`, and curly ϱ `\rho` (as in ch1). The ν in "x_ω = lim x_ν" (PDF 460) is read as Greek
  ν by shape; it could be italic v. The ξ_n of the continued fractions (PDF 436 ff.) and the
  ordinals ξ, η (PDF 458–460) are Greek. η is told from n by its descender.
- **Superscripts in text.** "27^tel" (PDF 432) and "n^te" (PDF 436, 438) are set in math with
  `\text`, because PreTeXt has no superscript in text.
- **Young's table** (PDF 427) is a bare `tabular` of three columns (name, "=", description).
- **Displays.** Two consecutive centred lines, such as ϑ = … and p/m = … on PDF 437, are one `md`
  with several `mrow`s. Every display was made an `md` as I read each page's zooms. I did not do a
  separate recount of displays per page afterwards, so a reviewer's count is still worth doing.
- **Equation numbers.** These are chapter-prefixed PreTeXt numbers (10.1 …), with the printed
  per-section numbers in comments. References such as "(1)" are plain `xref`s.

## Conventions to add

- `\UpInt`, `\LoInt` for the upper and lower integral (∫ with a bar above or below).
- ε → `\varepsilon`, ϑ → `\vartheta`, the loopy φ → `\varphi` (used in Kap. X for the outer
  content and measure).
- Integrals with limits printed above and below: `\int\limits_a^b`.
- Spaced run-in heads that are not cited (§ 5) stay `em` words of the paragraph. Cited numbered
  run-in heads (§ 4, I–IV) become subsections.
