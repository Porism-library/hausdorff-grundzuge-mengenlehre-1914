# Notes: ch3, Drittes Kapitel. Kardinalzahlen oder Mächtigkeiten (PDF 59-83, pp. 45-69)

## What was done

- Read the job, the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, block-classes.md),
  transcription/conventions.md, survey.yml, and ch1/ch2/ch10 for the book's habits (section ids,
  footnote markup, Roman-numeral theorems, Greek hand tags).
- Pass 1: manifest.md. Pass 2: source/entries/ch3.ptx, prose from `./scan pagetext` checked
  against every page image, every display read from 300-dpi zooms (600 dpi where a glyph was in
  doubt). Positions for zooms were taken from `./scan lines` (points × 150/72).
- Fig. 3 (PDF 63) cropped: `./scan crop 63 60 245 190 49 3` → assets/ch3-figure-3.{pdf,svg};
  the crop was looked at and shows the whole drawing without the label "Fig. 3.".
- Pass 3: `./scan validate`: clean, every reference has its target.
- Displays counted page by page against the scan (PDF 60: 1, 62: 4, 63: 7, 64: 7, 65: 3, 66: 6,
  67: 8, 68: 6, 69: 7, 70: 6, 71: 8, 72: 7, 73: 9, 74: 5, 75: 3, 76: 2, 77: 8, 78: 8, 79: 2,
  80: 9, 81: 9, 82: 3, 83: 1); the file has the same number on each page.

## Structure and numbering

- Five sections, ids `ch3-sec-aequivalenz-kardinalzahl`, `ch3-sec-vergleichung`,
  `ch3-sec-summe-produkt-potenz`, `ch3-sec-ungleichungen`, `ch3-sec-maechtigkeiten`. They print
  as § 1-§ 5 in the original and as 3.1-3.5 in PreTeXt (book numbering, as in ch1 and ch2).
- Theorems: Satz I (Äquivalenzsatz, § 2) and I-IV of § 4 are `theorem`s with number="yes"
  (PreTeXt numbers them 3.x); the printed label is in the `Original` comment; titles
  "Äquivalenzsatz" and "Satz von J. König". Only IV has a printed "Beweis." and so a `proof`;
  the arguments after the others are plain paragraphs.
- References to them keep the printed words as custom xref text ("Satz IV", "§ 4, II", "I").
- Equations with numeric labels ((1)-(4) in § 2, (1) and (2) in § 5) are number="yes" and so
  print in PreTeXt's chapter numbering; references to them are plain xrefs (as in ch1).
  Greek labels ((α) PDF 75; (α)-(δ) PDF 83) are `\tag{$\alpha$}` etc., referred to by custom
  xrefs "(α)".

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Kap. III, § 1 | 3.1 | ch3-sec-aequivalenz-kardinalzahl |
| Kap. III, § 2 | 3.2 | ch3-sec-vergleichung |
| Kap. III, § 3 | 3.3 | ch3-sec-summe-produkt-potenz |
| Kap. III, § 4 | 3.4 | ch3-sec-ungleichungen |
| Kap. III, § 5 | 3.5 | ch3-sec-maechtigkeiten |

(Same scheme as ch1/ch2: section numbers keep their digits under the chapter prefix.)

## Cross-references out of the entry

- `xref`s to ch1 (`ch1-sec-folgen` "Kap. I, § 8", `ch1-sec-mengenbegriff` "Kap. I, § 1"),
  ch2 (§§ 1-4 by their ids), ch5 ("Kap. V").
- Page references without a target id, left as printed with an XREF comment:
  - PDF 60, footnote: "(S. 32)" → ch2, § 1, page 32 (PDF 46), the remark on ordered pairs being
    psychologically earlier.
  - PDF 81: "(S. 18)" → ch1, § 8, page 18 (PDF 32), the diagonal arrangement of a double sequence.
- "Anmerkung S. 47" (PDF 64) → xref to this entry's footnote `ch3-fn-endliche-mengen`.

## Looks wrong in the original (kept as printed)

- PDF 72: "wo 𝔟_i die Menge B_i zu durchlaufen hat": at 600 dpi the letter is plainly Fraktur 𝔟,
  though the element b_i of the display just above is meant. Kept as `\mathfrak{b}_i`.
- PDF 72-73: "eine Menge D_i / ≦ B_i), deren ...": PDF 72's last line is full width and ends with
  D_i (nothing lost in the gutter: "Ele-" on the line above ends at the same place), and PDF 73
  begins "≦ B_i),". The closing parenthesis has no opening one. Kept as printed.
- PDF 78: two different displays are both labelled (2) (the dyadic-power form and the bracket
  notation x = [a_1, a_2, a_3, ...]). The first is numbered (`ch3-eq-5-2`); the second is left
  unnumbered (`ch3-eq-5-2-klammer`) with a comment, so that PreTeXt does not add a number the page
  lacks. All later "(2)" references (PDF 79, 80, 81) point to `ch3-eq-5-2`. **Reviewer: check
  whether the second should rather carry a visible hand label.**

## Judgments for the reviewer

- PDF 69: in 𝔞^𝔦 ≦ 𝔞^{𝔦+𝔨} the last exponent letter is small and worn; read as Fraktur 𝔨 (the
  natural companion of 𝔦 and the shape at 600 dpi: tall ascender with a hook). Could be 𝔱.
- PDF 73: "deren Mächtigkeit also 𝔡_i ≦ 𝔞_i": the first letter is half cut at the scan's left
  edge; the visible part (looped ascender bent to the left) is Fraktur 𝔡, which also fits the set
  D_i. Read as `\mathfrak{d}_i`.
- PDF 63: in the restatement "Wenn A ⊇ A' ⊇ A'' und A ~ A'', ..." only "Wenn" is letter-spaced;
  marked `<em>Wenn</em>`, the rest plain.
- Spaced (gesperrt) words are `<em>`, including names (Cantor, Bernstein, Dedekind, König in the
  theorem title, Giordano Bruno) and the run-in heads "Beispiele.", "Die Mächtigkeit des
  Kontinuums.", "Die Mächtigkeit 2^ℵ." (kept as words of the paragraph, per scans.md). Unnumbered
  statements in spaced type that run on into the paragraph ("Jede unendliche Menge ist einer
  echten Teilmenge äquivalent." PDF 70; "das Kontinuum ... ist nicht abzählbar." PDF 78; "die Ebene
  hat also nur dieselbe Mächtigkeit wie die Gerade" PDF 79) are `<em>`, not theorem blocks: they
  have no number or heading and the sentence continues in the same paragraph.
- Theorem statements I-IV and Satz I are in spaced type on the page; left plain inside
  `statement` (PreTeXt sets them italic).
- Inclusion signs between sets follow the conventions: ⊂/⊃ and ⊆/⊇ (P, Q, R ⊃ 0; A_i ⊂ B_i;
  C_i ⊃ 0; E_i ⊃ 0; A_i ⊃ 0; endlichen Mengen ⊃ 0; 𝔄' ⊆ 𝔄; Q ⊆ P; D_i ⊆ B_i; f(X) ⊆ P;
  X ⊇ f(X) + Q; 0 ⊆ A' ⊆ A; A ⊇ A' ⊇ A''). Between cardinals and numbers: < > ≦ ≧
  (\leqq, \geqq).
- PDF 62, cases (1)-(4): set as one `md` of four numbered rows (they are displayed and labelled
  at the left margin like equations, and cited as "Fall (1)").
- PDF 65 "Ist ... / so ist ...": one two-row display with the words in the left column.
- PDF 66 "z. B." in the left margin of the second row of the display: written as `\text{z. B.}`
  inside that row.

## Faint or broken marks (read at the sensible reading, with a comment in the file)

- PDF 67: power laws, first and third lines: four dots "...." after the second factor, read as an
  ellipsis.
- PDF 70: a dot after "Teilmenge von A" before "und besteht": a speck; no punctuation.
- PDF 73: the chain's first line ends ". ." (two faint dots), read as an ellipsis.
- PDF 74: a speck between "−1," and "0" in the list of integers; ignored.
- PDF 80: a stray mark in the ellipsis of t = [a_1, b_1, ...]; read as an ellipsis.
- PDF 81: "(x, y, z)," the comma is broken; read as a comma.
- PDF 82: "mit Ausnahme der Kombinationen": the OCR's colon is a speck; no colon.
- PDF 79: a speck before ℵ in "daß ℵ die auf ℵ_0"; ignored.

## Conventions to add

- Product dot (printed as a low or centred dot: "𝔞 . 1", "𝔓 a_i . 𝔓 a_i", "2.2.2. ...",
  "1·2·3·4", "2^ℵ0 . 2^ℵ0", "n·ℵ0"): written `\cdot`.
- The old not-equal sign (= with a vertical stroke, "a_1 ╪ c_1", PDF 72, 73, 78): `\neq`.
- Incomparability "𝔞 ∥ 𝔟" (PDF 65): `\parallel`.
- Fraktur 𝔓 for products: the existing macro `\FP` (limits below/above), also inline.
- Cardinal of an index set: Fraktur 𝔦 (`\mathfrak{i}`), PDF 67, 69.
- "tg x": `\operatorname{tg} x`.
- Decimal fractions "0, a_1 a_2 a_3 ...": `0{,}\, a_1\, a_2\, a_3 \ldots` (decimal comma per the survey).
- Greek ρ for "one of the four relations" (PDF 65): plain `\rho`.

## Not done here (by instruction)

No HTML or PDF build; the worker and reviewer do those. No macros added to main.ptx.
