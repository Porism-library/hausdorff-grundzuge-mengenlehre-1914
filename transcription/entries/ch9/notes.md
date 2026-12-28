# Notes: Chapter IX, Abbildungen oder Funktionen (ch9)

## What was done

- **Pass 1:** I read every page of PDF 372–413 against the OCR and wrote `manifest.md`.
- **Pass 2:** I wrote `source/entries/ch9.ptx` one section at a time.
  - Prose comes from the OCR, checked line by line against the page images.
  - All mathematics comes from 278–300 dpi zooms. Doubtful glyphs were read at 600 dpi.
  - Figs. 41–52 were cropped with `./scan crop`, and each crop box was checked against a zoom of the same region.
- **Pass 3:** `./scan validate` is clean, and every reference has its target.
- **Displays:** I counted the displays on each page against the scan, and every page matches. The one exception is the footnote on PDF 395: its equations stand on their own line, but the schema allows no `md` inside `fn`, so they are inline there, with a comment.

The chapter starts at the heading "Neuntes Kapitel." on PDF 372 and stops before "Zehntes Kapitel." on PDF 413. The end of Chapter VIII above the heading on PDF 372 is left out.

Every page break carries a `<!-- page N (PDF M) -->` comment.

## Conventions followed, and conventions to add

The book's conventions were followed: `\subseteq`/`\supseteq` between sets, `\leqq`/`\geqq` between numbers and cardinals, and Fraktur 𝔖/𝔇, 𝔞, 𝔭, 𝔠, and ℵ as specified. Following Chapters VII and VIII, I also used:

- `<em>Jordan</em>sche` and similar for spaced proper names.
- `<!-- small type begins/ends -->` comments to mark small type.
- `number="yes"` on numbered displays, with ids `ch9-eq-S-N`.

**Conventions to add:**

- **Ditto marks in a table** (PDF 376): kept as `\text{,,}` inside an `array`, not written out.
- **v / ν** (PDF 398–402): the index letter in the convergence conditions (3)–(6) and in the proofs of § 4 is read as ν (`\nu`). In this face it is the rounded v-shape that Hausdorff also prints in "λ, μ, ν = 0, 1, 2" (PDF 376). By contrast, the plain italic v of "u < v" on PDF 405 and 408 has straight arms. **A reviewer should confirm this.**
- **Display in a footnote:** written inline, with a comment (PDF 395).

## Renumbered divisions

None. §§ 1–6 keep their numbers.

## Kept as printed, possibly misprints (each confirmed on a zoom)

- **PDF 376:** `M_{λuν} = 𝔇(L_λ, M_μ, N_ν) (λ, μ, ν = 0, 1, 2)`. At 600 dpi the middle subscript on the left is an italic **u**, not μ. Kept as u, with a comment.
- **PDF 379, top:** "also fast alle b_n in b)". The page prints an italic b on the line (600 dpi zoom), where V_b is meant. Kept, with a comment.
- **PDF 380:** "denn nach § 6, (4) ist". The formula meant is Kap. VIII, § 6, (4) (δ(A, b) + \overline{bc} ≧ δ(A, c)); the chapter is not named. Linked to `ch8-eq-6-4`, with a comment.
- **PDF 389:** "Aus diesen fünf Ungleichungen". This and the similar counts on PDF 400 and 402 are kept as printed.
- **PDF 389:** "zwei ganze Ebenen E_x, E_y eindeutige stetige Bilder von einander" ("eindeutige", not "eineindeutige"). Kept.
- **PDF 409:** the displays `φ(a) = max f(a), lim sup f(x)` and `ψ(a) = min f(a), lim inf f(x)`, and the following line, print lim sup, lim inf and lim with no subscript x=a. Kept.
- **PDF 406:** the display `φ(x) = \overline{by}, φ_n(x) = \overline{b_n y_n}, φ(x) = lim φ_n(x)` repeats φ(x). Kept.

## Faint or worn marks (read at their sensible reading, with a comment)

- PDF 387: the comma after a_2 in S = (a_0, a_1, a_2, ...) looks like a semicolon.
- PDF 389: the commas after B_i and after δ/2² look like a dot and a semicolon.
- PDF 413 (washed-out page): the comma after "A_m(ε) als G_δ".

## Judgments a reviewer should check

1. **Small type** (PDF 380–381): from "Beispiele." to "mit \overline{xx'} konvergiert also auch \overline{yy'} nach Null." The two lines at the top of PDF 380 that finish the sentence begun on PDF 379 are normal type, set tight, and are left outside the small-type marking.
2. **Inline statements in spaced type** are `<em>` inside their paragraph, not theorem blocks. They begin within running text, or the text runs straight on into their proof:
   - PDF 386–387: the Jordan-curve conclusion.
   - PDF 394: "eine Jordansche Kurve und ihr Inneres geht ...".
   - PDF 395: "wenn c_1, c_2 ...".
   - PDF 400: the Borel conclusion.
   - PDF 407: "Die in A unterhalb stetigen Funktionen ...".
   - PDF 411: "Für eine Folge reeller, in A stetiger Funktionen ...".

   The § 3 statement on PDF 397 is set as a paragraph of its own after "den Satz:", so it is an untitled `theorem`.
3. **Definition** (PDF 373): "Definition." is a spaced run-in word, so the passage is a `definition` block, which PreTeXt prints with its own heading and number.
4. **Proof** (PDF 400): the original prints "Beweis.", so it is a `proof` inside theorem `ch9-thm-4-II`, running to "die uniforme Konvergenz in a." Elsewhere the arguments are plain paragraphs.
5. **Table on PDF 376:** the footnote mark after "Konstanzstellen¹" cannot stand inside mathematics, so the note hangs on the paragraph directly after the table.
6. **The three-line display on PDF 376** (`L_1 = …`; `M = L_1 + L_2 = …`; `= L_0 = M_0 = N_0`) is two `mrow`s; its last two lines are one aligned `array`.
7. **Figure placement:** several figures stand beside or inside a paragraph in the original:
   - Fig. 46 sits mid-paragraph on PDF 384.
   - Fig. 47 stands beside the text on PDF 387.
   - Figs. 50–51 sit mid-paragraph on PDF 388.
   - Fig. 52 stands beside the text on PDF 393.

   Each is placed after the paragraph it belongs to. The crops exclude the "Fig. n." labels; captions are empty, as in Chapter VIII. In Fig. 47 the top-left corner label reads a_2 (it could be taken for c_2).
8. **Spaced words of doubtful spacing:**
   - "Bild", "Bilder aller", "aller Urbilder aller" on PDF 372 are taken as spaced; the closing "das Urbild von Q" as not.
   - The line "Folgen stetiger Funktionen und ℵ Limesfunktionen konvergenter Folgen stetiger Funktionen" on PDF 403 is taken as justified, not spaced.
9. **Cross-references into other entries:**
   - Where the other file has an id, I linked it: `ch8-thm-11-XIV` (S. 354), `ch8-p-tilgung-innerer-punkt` (S. 333), `ch8-fig-12` (S. 326, Fig. 12), `ch8-thm-9-VI` (S. 326 on PDF 404), `ch8-thm-9-VII`, `ch8-thm-11-VII`, `ch8-p-borel-systeme` (S. 305), and the section ids of ch1, ch2, ch3, ch7, ch8 and ch10.
   - The other page references carry `<!-- XREF: ... -->` comments naming the entry, the section and the page: S. 259, 264, 289, 315, 230, 318, 346, 347, 332, 338, 267, 321, 254, 29 and 314.
   - Please check the S. 346 targets in particular. I took them to be the ch8 paragraph on page 346 about families of disjoint closed curves.
