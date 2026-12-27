# Notes: ch1 (Erstes Kapitel, printed pp. 1–31, PDF 15–45)

## What was done

- Read the job, the skill (SKILL.md, scans.md, pitfalls.md, identifiers, numbering, block classes,
  macros, figures), `survey.yml` and `transcription/conventions.md`.
- Pass 1: manifest in `manifest.md`.
- Pass 2: the whole chapter, § 1–§ 11, in `source/entries/ch1.ptx`. Prose from the OCR checked line by
  line against the page images; every formula read from 270–600 dpi zooms (the OCR of the mathematics
  is useless). Page comments `<!-- page N (PDF M) -->` at each page start, mid-paragraph where the page
  turns there.
- Figures: Fig. 1 (PDF 19) and Fig. 2 (PDF 41) cropped with `./scan crop` into
  `assets/ch1-figure-1.*`, `assets/ch1-figure-2.*`. The crop boxes were checked by zooming the same box.
  Each figure has an empty caption (the original prints only "Fig. n.") and a `description`.
- Macros added to `source/main.ptx`: `\FS`, `\FD` (Fraktur 𝔖/𝔇 as operators with the index
  underneath) and `\Lim` (set limit with the index under "Lim").
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count checked page by page against the scan (PDF 16–45): every display the page sets on its
  own line is an `md`.
- A slip in procedure: I ran one `grep` on my own file to find the section boundaries, which is not one
  of the job's commands. It only read the file.

## Renumbered divisions

None renumbered in a way that loses a label. The §§ 1–11 are PreTeXt sections 1.1–1.11, and every
"§ n" reference inside the chapter is an `xref` whose text is the printed "§ n". Ids:
ch1-sec-mengenbegriff, ch1-sec-teilmengen, ch1-sec-summe-durchschnitt, ch1-sec-dualitaet,
ch1-sec-differenzenketten, ch1-sec-symmetrische-mengen, ch1-sec-ringe-koerper, ch1-sec-folgen,
ch1-sec-folgen-von-mengen, ch1-sec-sigma-delta-systeme, ch1-sec-folgen-reeller-zahlen.
Other entries citing "Kap. I, § n" can link to these.

## References to other entries

- "Kap. II" (PDF 31, 41): `xref` to `ch2`. "Kap. IX" (PDF 44 fn): `xref` to `ch9`. "Kap. X"
  (PDF 45 fn): `xref` to `ch10`.
- "Kap. III, § 5" (PDF 34, 44): printed text + `<!-- XREF: ch3, § 5 -->`.
- "Kap. VII, § 9" (PDF 40 fn): printed text + `<!-- XREF: ch7, § 9 -->`.

## Looks wrong in the original (kept as printed)

- PDF 16: "der berühmte letzte Fermatsche Satz. mag er richtig sein oder nicht" — a full stop where a
  comma is expected (checked at 295 dpi; clearly a full stop).
- PDF 30: "indem wir andernfalls K_3 durch K_3 = 𝔇(K_3, A_1) = … ersetzen" — the replaced set has the
  same name as the one it replaces (no prime; checked at 500 dpi).
- PDF 38: "Wenn aber ein δ-Körper über jeder aufsteigenden Folge von Mengen eine sie alle umfassende
  Menge, z. B. wenn er eine größte Menge enthält, so ist er auch ein σ-Körper." — the first clause has
  no verb of its own.

## Faint or missing marks supplied at their sensible reading (commented in the source)

- PDF 23: comma in 𝔇(A_3, C) not visible; mark after the first B_1 in the "ungerades i" line faint
  (read as a comma).
- PDF 29: "ein Ring, aber nicht umgekehrt" and the footnote's "über 𝔐, vermeiden" — the commas look
  like full stops.
- PDF 32: no comma visible after a_2 in the first row of the tableau.
- PDF 33: mark after the first "X_1, X_2, …" read as a semicolon (could be a colon).
- PDF 34: no comma visible after B̄_2 in "B̄_1, B̄_2 …, B̄_∞".
- PDF 35: mark after "Lim sup X_i" read as a comma (looks like a full stop).
- PDF 42: "ist ein X:" read as a semicolon (as on PDF 40).
- PDF 43: first separator of "𝔛_{δσ}. 𝔛_{δσδ}, …" read as a comma.
- PDF 45: "es kann. wie man" read as a comma.

## Scan damage

- PDF 26, 28, 30 (right margin) and PDF 27 (left margin) are cut off in the scan. Missing letters of
  words at the line ends/starts are supplied from the sense, and listed in comments in the source.
  Nothing mathematical was lost except labels on PDF 27: (α), (β), (γ) are partly visible and are
  confirmed by the text's own citations; the label of the braced display 𝔖(Z_1 − Y_1, …) is mostly
  cut and is read as **(8)** from the sequence ((7) above it, (9) on PDF 28) and from the citation
  "die Formel (8), § 6" on PDF 30. PDF 27 also loses the opening parenthesis of "(wobei wir uns der
  Verabredung …", supplied because the closing one is printed. The footnote on PDF 27 loses the "S" of
  "Summe", supplied.
- PDF 42: the "u" of "x_i(t) > u" at the right edge, supplied.

## Judgments for the reviewer

- **Set-inclusion sign (convention not settled).** Every ⊆/⊇ between sets or systems is written
  `\subseteq`/`\supseteq` per `conventions.md`; between numbers `\leqq`/`\geqq` (u ≦ x_i, PDF 40;
  p + q ≧ i, q ≦ i, PDF 26; x(t) ≧ u, PDF 41–42, 45). Occurrences of the set sign: PDF 17, 18, 19, 21,
  22, 23, 24, 25, 27, 29, 30, 35, 36, 37, 38, 40, 41, 42. At 300–500 dpi the set sign on PDF 17 shows
  a rounded angle over two bars, much like the numeric ≦; I could not tell them apart by shape.
- **Spaced type** is `em` throughout (defined terms and emphasis); in the three definitions the defined
  word is a `term`. Names in spaced type (Georg Cantors, E. Zermelo, Fermatsche, Dedekind, M. Pasch,
  Lebesgue) are `em`, with the suffix -schen left outside where only the name is spaced.
- **Blocks without headings.** Set in spaced type as statements: Ring (PDF 28), Körper (PDF 29),
  σ-/δ-System (PDF 37) as `definition`; "Ist ℜ ein Ring, so ist ℜ_σ ebenfalls ein Ring" (PDF 37) and
  "Ein σ-Körper ist zugleich ein δ-Körper, aber nicht umgekehrt" (PDF 38) as `theorem`. The arguments
  after them are plain paragraphs (no "Beweis" printed). The Ring definition is printed inside a
  paragraph, so I split that paragraph. Spaced statements that sit inside a sentence ("Das heißt aber:
  die Menge der Elemente t, wo …", PDF 44–45; the two hypotheses on PDF 44) were left as `em`, not
  blocks.
- **Equation numbers**: PreTeXt's chapter-prefixed numbers (1.1, 1.2, …) replace the printed
  per-section numbers; the printed ones are in `<!-- Original: (n) -->` comments, and references to
  them are plain `xref`s. The Greek labels (α), (β), (γ) are hand `\tag`s with custom-text references.
- **ρ glyph**: the subscripts of 𝔐_ρ, 𝔐_{ρκ}, "(ρ-Systeme)" and the rationals ρ_1, ρ_2 (PDF 29, 30,
  39, 43, 44) are printed in the curly form ϱ; written `\rho` as the plain form.
- **κ**: subscript of 𝔐_κ, ℜ_κ (PDF 29, 30, 39), small and close to an x in shape; read as κ from
  "Körper (κ-Systeme)" (PDF 39) and from the parallel with ρ for rings.
- **Fraktur look-alikes**: 𝔑 (system of all subsets of N) vs ℜ (the ring) on PDF 29 told apart by
  shape and by the argument (ℜ ⊆ 𝔇(ℜ′, 𝔑) ⊆ ℜ′); 𝔎 (Körper, PDF 29–30, 38) vs ℜ; 𝔓 and 𝔔 on PDF 39
  (the sequence 𝔐, 𝔑, 𝔓, 𝔔); 𝔜 and ℨ (Fraktur Y, Z) on PDF 40–43. A reviewer may want to confirm 𝔔.
- **Latin subscripts s, d** on PDF 44 (M_s, M_d, X_{dσ}, 𝔛_{sδ}) are Latin, set by the text itself
  ("mit M_s, M_d bezeichnen"), distinct from σ, δ.
- **v on PDF 45** ("wo ξ(t) > v", "ξ(t) ≧ v"): the letter is v, not u, at 400 dpi; kept.
- **Σ_i, Δ_i** (PDF 36) are Greek capitals (italic in print), written `\Sigma_i`, `\Delta_i`.
- **Denominator of the binomial coefficient** (PDF 18): printed "1. 2. 3. … m" with full stops as
  multiplication points; written `1.\;\; 2.\;\; 3.\;\; \ldots\;\; m`.
- Fig. 2 is not cited in the text (it stands beside the paragraph that describes the curve); no
  reference was added.

## Conventions to add

- `\FS`, `\FD` for 𝔖, 𝔇 with an index set underneath; plain `\mathfrak{S}(…)` / `\mathfrak{D}(…)`
  when no index sits under the sign.
- `\Lim` for the set limit with the index under "Lim": `\Lim_i \sup X_i`, `\Lim\inf X_i`, `\Lim X_i`;
  number limits `\liminf`, `\limsup`, `\lim`.
- Spaced (gesperrt) type → `em`; the defined word in a definition block → `term`.
- Curly ϱ → `\rho`; κ subscript for Körper hulls (𝔐_κ).
- Congruence of systems (§ 6) ≡ → `\equiv`.
- arctg → `\operatorname{arctg}`.

## Not settled

- Whether the double-barred set sign is a separate glyph from ≦ (see above; convention open).
