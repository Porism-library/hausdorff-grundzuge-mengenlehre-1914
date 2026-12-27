# Notes: appendix (Anhang. Nachträge und Anmerkungen, printed pp. 449–473, PDF 463–487)

## What was done

- Read the job, SKILL.md, references/scans.md, pitfalls.md, identifiers.md, block-classes.md,
  article-elements.md, `survey.yml`, `transcription/conventions.md`, the ch1 notes and review, and the
  parts of `source/entries/ch1.ptx` that this entry links to.
- Pass 1: manifest in `manifest.md`.
- Pass 2: the whole entry in `source/entries/appendix.ptx`, from the heading on PDF 463 to the end of
  Kap. X § 5 on PDF 487 (the Register starts on PDF 488). Prose from the OCR checked against the page
  images; every formula read from 278–600 dpi zooms. Page comments at each page start.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count checked page by page (see the manifest's table): every display the page sets on its
  own line is an `md`.
- Also looked at PDF 295 (ch8, p. 281), outside the entry, only to settle the subscript of the last
  residue A_l (see below).

## Structure

- Opening list of surveys: `introduction`.
- Chapter groups "Erstes Kapitel." … "Zehntes Kapitel.": `section`s titled "Erstes Kapitel" etc.
  PreTeXt numbers them A.1–A.10, which coincides with the chapter numbers.
- The "§ n." headings: `paragraphs` titled "§ n". They are unnumbered, so the printed (non-consecutive)
  § numbers are kept exactly; no division was renumbered.
- Each note "S. N." is a `p` (id appendix-note-sN); the printed "S. N" is a page reference into
  another entry, written as printed with `<!-- XREF: chK, § n, page N (PDF N+14), … -->`. Where the
  target is in ch1 (already transcribed) it is an `xref` with `text="custom"` to the ch1 section or
  equation (S. 1, 2, 14, 16, 18, 21, 9; "(5), S. 12" → ch1-eq-6-5; "S. 14 gesehen" → ch1-eq-6-10).
  The § in the XREF comment is the § heading the note stands under; for ch9 pp. 373–381 (under § 2
  but possibly in § 3) and for references to pages outside the note's own § (S. 122, 241, 300, 317,
  395, 403), only chapter and page are given.
- References inside the entry are `xref`s: "Zitat zu S. 61 / S. 298 / S. 328", "die zu S. 400
  zitierten Werke", equation (1) on PDF 474, (G), (φψ).

## Renumbered divisions

None.

## References to other entries (comments for the link script)

Chapters: "Kap. X" (PDF 465) and "Kap. VI" (PDF 468) are `xref`s to ch10 and ch6. Inside other
entries (XREF comments): ch3 § 2 (1), (4) (PDF 468, "probably" the cases on p. 48); ch5 § 7 (PDF 468);
ch4 § 7 Satz II (PDF 469); ch7 § 4 Satz I (PDF 471); ch8 § 6 (PDF 471); ch10 § 2 (1), (2), (3)
(PDF 466); ch8 § 3 Sätze II, III, IV, V, VI, IX and § 3, I (PDF 473, 479); ch8 § 9, IV (PDF 473,
"probably" ch8, since no chapter is named); ch8 § 7 series (α) (PDF 477–478); ch8 § 11 Satz VI and
ch7 Fig. 6 (PDF 481); ch9 § 4 Satz IV (PDF 482); ch10 § 1 (α), (β), (γ) on p. 401 (PDF 483, 486);
ch8 p. 300 footnote (PDF 472).

## Looks wrong in the original (kept as printed)

- PDF 483: "den Forderungen (α), (γ) von S. 401" — only (α) and (γ), where PDF 486 has "(α), (β),
  (γ)". Kept.
- PDF 485: "c − a = (3/2)^n" but then "z = (3/2)^{n−1} cos ϑ^n + …"; and "cos ϑ^{n−1}" for the power
  of the cosine throughout. Kept as printed (not a misprint I can prove).
- PDF 480 (last sentence): "das gleiche für alle Borelschen Mengen zu beweisen, d. h. die aus den
  Gebieten … hervorgehen" — the relative clause has no noun of its own. Kept.

## Faint or broken marks, read at the sensible reading (commented in the source)

- PDF 470: the n of "geordneten" (S. 146 note) is broken and looks like a u.
- PDF 476: "verläuft.." shows two dots; one full stop.
- PDF 479: "des Youngschen Satzes. die sich" — the mark looks like a full stop; read as a comma.
- PDF 479: "𝔖(A_0; A_1, …)" — the mark after A_0 looks like a semicolon; read as a comma.
- PDF 486: "der Klasse B, A; A" — mark after the first A looks like a semicolon; read as a comma.
- PDF 483: "(Paris 1905). S. 16." — the mark may be a full stop; read as a comma like the other
  citations.
- PDF 463: "zweiter Teil (Leipzig 1908); Jahresbericht" — read as a semicolon (could be a colon).
- PDF 479: the "V" of the balls V_1, V_2, V_{p1} … is worn and looks like F at 150 dpi; at 600 dpi
  it is italic V, as the later V_{pq}, V_{pqr} confirm.

## Judgments for the reviewer

- **Distance with an arc (PDF 477).** In "x̂y² ≧ ∫_0^1 x(t)² dt > 0" the sign over xy is printed as an
  arc, not as the straight bar of the distance \overline{xy} used two lines above (S. 288). Written
  `\overline{xy}^2` with a comment; the meaning (distance in the function space) is the same.
- **Subscript l of the last residue (PDF 474–476).** A_l, P_l: an italic l (tall, with a tail), not ι.
  Confirmed on PDF 295 (ch8, p. 281), where the book defines it: "mit A_l bezeichnen …
  (also A_l ≦ A_k)". Also P_{00l} and C_l (PDF 479) are the index l.
- **ϑ and φ.** The angle is printed as script ϑ, the rotations as curly φ; written `\vartheta` and
  `\varphi`, matching the glyphs. (ch1 wrote curly ϱ as `\rho`; ρ here, PDF 484–486, also `\rho`.) A
  reviewer may prefer a single rule for ϑ/θ and φ/ϕ.
- **ε (PDF 467, 482):** Zermelo's "a ε b" and the ε of uniform convergence are written `\varepsilon`.
- **Σ c_{pq}^{1/2} (PDF 478):** the exponent is a tiny fraction read as ½ at 600 dpi.
- **2^{ω*} (PDF 470):** the star stands level with ω inside the exponent: `2^{\omega^*}`.
- **Blocks without headings.** Set as theorems: the spaced statement "sind X_1, …, X_m Mengen des
  Ringes … so ist …" (PDF 465; the text then calls it "Der Satz"; "sind" left in lower case as
  printed, since it continues "Dann gilt allgemein:"); "Die reduziblen Mengen bilden einen Körper."
  (PDF 475); "In einem vollständigen Raume … von der Mächtigkeit des Kontinuums." (PDF 479). The
  arguments after them are plain paragraphs (no "Beweis" printed). Spaced statements inside a sentence
  stay `em`: "daß es, und zwar nur auf eine einzige Weise, möglich ist, …" (PDF 465), "Die reduziblen
  Mengen sind also identisch mit …" (PDF 474, the sentence continues after a semicolon), "Kugelhälfte
  und ein Kugeldrittel kongruent" (PDF 483).
- **Run-in heads** in spaced type ("Zum Inhaltsproblem.", "Reduzible Mengen.", "Die Unlösbarkeit des
  Inhaltproblems.") are `em` inside the note's paragraph.
- **Spaced type** is `em`. For names with an adjective ending (Cantorschen, Jordanschen, Borelschen,
  Lebesguesche …) the whole word is in `em`; on several of them the page spaces the ending too, on a
  few (e.g. Jordanschen, PDF 481) perhaps only the name. ch1 left the ending outside.
- **Titles.** Book and journal titles (including journal abbreviations such as Math. Ann.) are
  `pubtitle`; titles of articles are `articletitle` (PreTeXt will set quotation marks round them that
  the page does not print). Short citation forms of Cantor's article series, "Punktmengen" and
  "Beiträge", are left plain (em where spaced, PDF 463); short book forms "Bericht", "Mengenlehre",
  "Theory of sets" are `pubtitle` except where introduced in spaced type in the footnotes (em).
- **Bold volume numbers** of journals (Math. Ann. **65**) are plain digits (typography).
- **Lists.** Cantor's series I–VI and the Beiträge I–II (PDF 463–464) are `ol marker="I."`.
- **Six-line choice of p, q, r, δ (PDF 478)** and the class table (PDF 486) are displays; the table is
  an `array` with the vertical rules as printed.
- **The display "P'_α ⊇ … / also P'_α ⊇ P' + Q', …" (PDF 476)** has the word "also" at the left of the
  second line; written as `intertext`.
- **Paragraph splits:** the theorems on PDF 465 and 475 stood inside paragraphs, which are split
  around them. The case labels (α), (β) (PDF 475–476) are paragraphs of their own, as printed.

## Conventions to add

- Index l of the last residue (A_l, P_l): italic Latin l, `A_l`.
- ϑ → `\vartheta`, curly φ → `\varphi` (or decide otherwise for the book).
- Zermelo's membership sign and ε → `\varepsilon`.
- Notes keyed "S. N." in the appendix: page references with XREF comments; chapter groups as sections,
  "§ n" groups as titled `paragraphs`.
- Spaced name + adjective ending: whole word in `em` here; ch1 kept the ending outside. One rule for
  the book is needed.
- Article titles `articletitle`, book and journal titles `pubtitle`.
