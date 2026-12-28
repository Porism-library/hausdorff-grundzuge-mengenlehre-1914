# Notes: ch8, Punktmengen in speziellen Räumen (printed 260–358, PDF 274–372)

## What was done

- Read job.yml, conventions.md, survey.yml, SKILL.md, scans.md, pitfalls.md; followed ch7's markup
  (theorem titles with the numeral, `<em>` for spaced type and spaced names, `number="yes"` for
  (1), (2), …, small-type passages bracketed by comments, figures as crops with empty caption).
- Every page read from ~286-dpi zooms of its halves with the OCR beside it; doubtful marks zoomed
  at 600–900 dpi. Prose checked against the image; all mathematics from the image.
- Wrote `source/entries/ch8.ptx` from "Achtes Kapitel." (PDF 274) to the end of § 11 (PDF 372,
  before "Neuntes Kapitel."), page comments at every printed page 260–358.
- Cropped Figs. 9–40 to `assets/ch8-figure-9` … `40`. No macros added.
- `./scan validate`: clean; every reference has its target.
- Counts in the file: 11 sections, 5 subsections, 63 theorems, 2 axiom lists, 32 figures,
  45 footnotes, 26 `number="yes"` display rows, 9 `\tag` labels, 16 `XREF` comments.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| § 5, I. Teilweise metrische Räume | 8.5.1 | ch8-subsec-5-I |
| § 5, II. Adjunktion uneigentlicher Punkte | 8.5.2 | ch8-subsec-5-II |
| § 5, III. Nichtarchimedische Entfernungen | 8.5.3 | ch8-subsec-5-III |
| § 5, IV. Der Raum mit unendlich vielen Dimensionen | 8.5.4 | ch8-subsec-5-IV |
| § 5, V. Stetige Funktionen | 8.5.5 | ch8-subsec-5-V |

References to them ("im Sinne von I", "§ 5, IV", "§ 5, V", "§ 5, II") are `xref`s with the printed
text. §§ 1–11 keep their numbers (8.1–8.11).

## Conventions to add

1. **One-sided set distance** printed as AB with an arrow over it (§ 6, PDF 307 ff.):
   `\overrightarrow{AB}`; two-sided distance `\overline{AB}`.
2. **Distanz of components** printed with a bar under the letters (PDF 317–318):
   `\underline{PQ}`.
3. **Arcs** (§ 11, PDF 369 ff.): closed arc with a frown over it `\overset{\frown}{ab}`, open arc
   with a smile under it `\underset{\smile}{ab}`; the integral distance of § 5 (PDF 304), printed with
   a frown over xy, likewise `\overset{\frown}{xy}`.
4. **The completed space** of § 8 (PDF 329–331), printed as an upright sans-serif E: `\mathsf{E}`.
5. **Fraktur capitals** met here: 𝔄 𝔅 (convergence axioms), 𝔓 𝔔, 𝔐, 𝔛 𝔜, 𝔈 (space of closed
   sets) and 𝔆 (its compact part; no cross-stroke at 800 dpi, PDF 308–309), 𝔉 𝔊 (rings of § 7),
   𝔊 𝔥 → written `\mathfrak{G}`, `\mathfrak{H}` (PDF 361). Written `\mathfrak{…}`.
6. **Lettered labels** (A), (B), (α)–(ζ) on displays: `\tag{A}`, `\tag{$\alpha$}`.
7. **≶-type signs**: none met. `\leqslant` used once for the printed slanted ≤ in footnote 2 of
   PDF 352 ("x ⩽ y für l_x ⩽ l_y"), which is a different glyph from the book's ≦.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 367: "sind G_1, G_2, … diejenigen G_n, deren Grenzen in A liegen, und G_2, G_4, …
  diejenigen, deren Grenzen in B liegen" — the first list should be G_1, G_3, … (the sequel uses
  A + G_1 + G_3 + …). 900-dpi zoom shows G_2. Comment in the file.
- PDF 323: in "αu + βv ≧ u^a v^β" and "Σ u_p^a v_p^β" the exponent of u is a Latin italic a, not
  the α of the left side (700–800 dpi). Kept as `a`.
- PDF 334: "auch V_1 enthält mindestens 2^ℵ Punkte" — the proof gives 2^{ℵ_0} = ℵ points; the
  page prints ℵ without subscript (800 dpi). Kept.
- PDF 331: "a_p = (a_{p1}, a_{p2} …, a_{pn}, …)" — no comma after a_{p2}. Kept.

## Judgments a reviewer should check

- **Small type** (judged by type size and leading): PDF 278 (counter-example to II, § 2);
  PDF 285–286 (insichdichte Mengen, ℵ^{ℵ_0}); PDF 320 (Kreisfläche example, § 7); PDF 314–315 (Beispiele of (ρ−0)-Zusammenhang); PDF 334–335 (Anwendungen of § 9, IV);
  PDF 366 (Fig. 34 example). The Fig. 30 example (PDF 361) looked normal size and is not marked.
- **Konvergenzaxiome (𝔄), (𝔅)** (PDF 279) are a narrow `dl` in a plain `p` (no heading is printed).
- **Theorem vs. emphasis**: spaced statements standing as their own paragraph are `theorem`s;
  spaced definitions and statements inside running sentences are `<em>` (e.g. "total beschränkt",
  "vollständig", "Fundamentalmenge", PDF 325–329; "Das Zwischengebiet G_0 ist zweifach
  zusammenhängend", PDF 367). The one unnumbered spaced statement set apart (PDF 320, "In einem
  metrischen Raume ist jede abgeschlossene Menge als Durchschnitt …") is a `theorem` without title.
- **§ 6, II** (PDF 308): a second dot after the theorem's final full stop is read as a speck.
- **§ 7, (α)–(ζ)** (PDF 322–324): the labels stand at the left of the displays; written as `\tag`.
- **§ 9, PDF 337**: (α) labels a display, (β) and (γ) label text paragraphs; kept so.
- **𝔆 vs 𝔈** (PDF 308–309): the compact subspace letter has no cross-stroke at 800 dpi, read as
  Fraktur C; the whole space is Fraktur E.
- **Worn marks read at their sensible value** (comments in the file): full stop for comma after
  L̄ (PDF 279), after "Polygon" (PDF 361); dot over "=" (PDF 345) read as speck; comma worn in
  (a_{m−1}, a_m) (PDF 349); raised subscript in G_{i_1} (PDF 286).
- **Page references**: every "S. nnn" into this chapter is an `xref` with `text="custom"` to the
  paragraph, theorem, figure or footnote on that page; into other entries an `XREF` comment naming
  the entry and page (ch2 p. 43, ch4 p. 85, ch5 pp. 109, 116, ch7 pp. 214, 217, 234, 237, 248, 253,
  255, 258). Where ch7 had an id on the target page (S. 211, 213, 214 Mittelstrecken, 217, 230,
  239, 249, 255 Fig. 8), an `xref` was used. Check especially: "S. 255" (PDF 297) taken as the
  isolated-points-dense theorem of ch7 § 8 (XREF comment, "probably"); "S. 239" → ch7 Fig. 4.
- **"(η) a. a. O."** (PDF 311) refers to ch7 § 5 example (η) (Fig. 4): XREF comment.

## Cross-references left for the linking script

`<!-- XREF: ... -->` to ch2, ch4, ch5, ch7 (pages listed above) and ch9 § 4. "Kap. IX" and
"Kap. X" as wholes are `xref`s to ch9, ch10; "Anhang" to appendix. ch7 already points into this
chapter with XREF comments (§ 2, § 3, § 4, § 9, § 10, page 270); page 270's target here is
`ch8-p-iterationsformeln`.
