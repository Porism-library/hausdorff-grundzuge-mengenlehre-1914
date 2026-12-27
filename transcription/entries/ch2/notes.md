# Notes: ch2 (Zweites Kapitel, printed pp. 32–45, PDF 46–59)

## What was done

- Read the job, the skill (SKILL.md, scans.md, pitfalls.md, identifiers, block classes),
  `survey.yml`, `transcription/conventions.md`, and ch1's file, notes and review, so as to follow the
  same practice (sections, chapter-prefixed equation numbers with `Original` comments, `em` for
  spaced type, `\FS`/`\FD`).
- Pass 1: `manifest.md`.
- Pass 2: the whole chapter, § 1–§ 4, in `source/entries/ch2.ptx`, from the heading "Zweites
  Kapitel." on PDF 46 to the rule above "Drittes Kapitel." on PDF 59. Prose from the OCR, checked line
  by line against the page images and 278–300 dpi zooms; all mathematics read from zooms (600 dpi for
  the broken subscript on PDF 51). Page comments at every page start.
- Macro added to `source/main.ptx`: `\FP` = `\mathop{\mathfrak{P}}\limits` (Fraktur 𝔓, the product
  sign, with the argument above and the index below, like `\FS`, `\FD`).
- No figures in this chapter.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Displays counted page by page against the scan: 3, 3, 4, 5, 8, 3, 2, 6, 7, 8, 7, 3, 7, 2 on PDF
  46–59 (68), all `md`, the same in the file.

## Renumbered divisions

None. §§ 1–4 are PreTeXt sections 2.1–2.4; the labels agree. Ids for other entries citing
"Kap. II, § n" (ch3 on PDF 59 cites "Kap. II, § 1"):
- § 1 Eindeutige Funktionen: `ch2-sec-eindeutige-funktionen`
- § 2 Summe, Durchschnitt, Produkt, Potenz: `ch2-sec-summe-produkt-potenz`
- § 3 Die Verknüpfungsgesetze: `ch2-sec-verknuepfungsgesetze`
- § 4 Nichteindeutige Funktionen: `ch2-sec-nichteindeutige-funktionen`

Equations: the printed numbers restart in each § ((1)–(3) in § 2, (1)–(16) in § 3). As in ch1 they
are PreTeXt's chapter-prefixed numbers, with the printed number in an `<!-- Original: (n) -->`
comment; ids `ch2-eq-2-n` (§ 2) and `ch2-eq-3-n` (§ 3). Every in-chapter reference "(n)" is an
`xref` to the equation of the same § that the text means ("nach (2)" on PDF 53 and "nach (1)" on PDF
54 are § 3's (2) and (1); "(2)", "(3)" on PDF 49–50 are § 2's). "(13)—(16)" is an `xref` range.

## References to other entries

- "Kap. I" (PDF 49, 50): `xref` to `ch1`. "Kap. III" (PDF 47, 48): `xref` to `ch3`. "Kap. IV"
  (PDF 49 fn 2): `xref` to `ch4`.
- "(vgl. S. 4)" (PDF 51 fn 1): printed text + `<!-- XREF: ch1, § 2, page 4 (PDF 18), ... -->`; the
  target (the count 2^n of subsets, ch1 § 2) has no `xml:id` of its own in ch1.

## Looks wrong in the original (kept as printed)

Nothing that changes the mathematics. Punctuation as the page has it:
- PDF 59: "ist für 𝔇 Y_i = 0 also auch 𝔇 Φ(Y_i) = 0;" no comma before "also"; and "so sind es auch
  die Φ(Y_i) und die Summenformel" no comma after Φ(Y_i). Kept.
- PDF 52 fn 1 prints both "Indices" and "Indizes" in one sentence; both kept (the chapter uses both).
- PDF 58 "Y = 𝔖(Y_1, Y_2, …), Y′ = 𝔇(Y_1, Y_2, …)" ends with no comma before the next line; kept.

## Faint, broken or cut marks (sensible reading, commented in the source)

- PDF 46: comma in "daß geordnete, unsymmetrische" is faint, could pass for a full stop.
- PDF 48: right margin cut: the "c" of "b und c" half lost; after "von Paaren p" the margin is cut,
  comma supplied from the sense.
- PDF 51: the index under 𝔓 in the first product display (𝔓_i^J A_i = A_i A_k A_l …) is a broken
  block; read as i (600 dpi zoom), as in all the other such displays.
- PDF 54: comma after "alle A_i = A" faint at the line end.
- PDF 55: a speck after the first "und" in "𝔖𝔇 und 𝔇𝔖" — not a mark of the text.
- PDF 56: the index under 𝔓 in "Q = 𝔓 N_m" is faint and broken; read as m.

## Judgments for the reviewer

- **Set signs** (conventions): ≦/≧ between sets as `\subseteq`/`\supseteq`: (15) and the third
  example line (PDF 56), M^J ≧ 𝔓A_i + 𝔓B_i (PDF 57), 0 ≦ Φ(Y) ≦ A, X ≦ A and the inclusions of § 4
  (PDF 58). Numeric ≦/≧ as `\leqq`/`\geqq`: "(0 ≦ i ≦ 1)", "≧ i" (PDF 50).
- **≠** printed as =|= ("i =|= k", PDF 50): `\neq`, as scans.md says.
- **Multiplication points** on PDF 56 ("𝔖(A, B).𝔖(C, D)") are printed as low dots; written `\cdot`
  (the text on PDF 51 calls them "Multiplikationspunkte"). Ch1 kept the low dots of 1. 2. 3. … m
  literally; a reviewer may want one rule.
- **Fraktur small letters** 𝔵 (points of a line) and 𝔭 (points of a plane), and capital 𝔓 for the
  point set, PDF 48: `\mathfrak{x}`, `\mathfrak{p}`, `\mathfrak{P}`.
- **φ** is the curly form (PDF 47, 51, 57): `\varphi`. **Φ** (PDF 57–59) is a Greek capital:
  `\Phi`.
- **"1000ten Potenzen"** (PDF 48): the "ten" is a superscript in the text; written
  `<m>1000^{\text{ten}}</m>`.
- **Spaced type** is `em`; spaced statements inside sentences (PDF 48 "eine unendliche Menge A …
  äquivalent sein kann"; PDF 52 "zwei Mengenkomplexe … äquivalente Produkte", split around the
  footnote mark) stay `em`, not blocks. "Die assoziativen Gesetze." and "Die distributiven Gesetze."
  (PDF 53, 55) are spaced run-in phrases, kept as `em` words of the paragraph (scans.md).
- **"ist" / "und" in the margin** of a display (PDF 49, 53, 57) are written `\text{…}` in the first
  column of an aligned display.
- **(9)** (PDF 54): the number belongs only to the second line; the first line is an unnumbered
  `mrow` of the same `md`.
- "komplexe Zahl nennt." in fn 1 of PDF 49 looks slightly heavier than its line; taken as print
  density, not emphasis.

## Conventions to add

- `\FP` for 𝔓 with argument and index (product of a set complex); `\mathfrak{P}` when no limits.
- Σ with argument above and index below: `\sum_i^J`.
- Low multiplication point between set products: `\cdot`.
- =|= → `\neq`.
