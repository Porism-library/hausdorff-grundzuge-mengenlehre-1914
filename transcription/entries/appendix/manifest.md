# Manifest: appendix (Anhang. Nachträge und Anmerkungen, printed pp. 449–473, PDF 463–487)

## 1. Front matter

None. The entry opens on a new page (PDF 463) with "Anhang." above the title "Nachträge und
Anmerkungen."; no byline (the book's author). The last page (PDF 487) ends after Kap. X, § 5; the
Register begins on the next page (PDF 488).

## 2. Divisions

| printed | element | xml:id |
|---|---|---|
| (opening list of surveys, PDF 463) | `introduction` | — |
| Erstes Kapitel. … Zehntes Kapitel. | `section` (titled "Erstes Kapitel" …; PreTeXt numbers them A.1–A.10, which agrees with the chapter numbers since all ten are present) | appendix-sec-kap1 … appendix-sec-kap10 |
| § n. (under each chapter heading; numbers not consecutive) | `paragraphs` titled "§ n" (unnumbered, so the printed § number is kept exactly) | appendix-kapK-parN |
| text before the first § in Kap. IV and Kap. V | `p` directly in the section | — |

Each note begins "S. N." (a page of the main text). Every note that is a target of a reference, and
most others, is a `p` with id appendix-note-sN.

§ headings present: Kap. I § 1, 6, 8, 9; II § 1; III § 1, 2, 4, 5; IV § 1, 5, 7; V § 3, 5, 7;
VI § 2, 3, 10, 11; VII § 1, 3, 4, 5, 6, 7, 8, 9; VIII § 3, 4, 5, 6, 7, 8, 9, 11; IX § 1, 2, 4;
X § 1, 4, 5.

## 3. Numbered and unnumbered items

| original | page (PDF) | class | xml:id |
|---|---|---|---|
| footnote 1 (Bericht) | 463 | fn | appendix-fn-bericht |
| footnote 2 (Mengenlehre) | 463 | fn | appendix-fn-mengenlehre |
| footnote 1 (Nullmenge) | 465 | fn | appendix-fn-nullmenge-inhalt |
| unnumbered spaced statement "sind X_1 … so ist …" | 465 | theorem | appendix-thm-symmetriegesetz |
| (1) A = Σ_ξ (M_{2ξ} − M_{2ξ+1}) | 474 | md, number="yes" | appendix-eq-1 |
| unnumbered spaced statement "Die reduziblen Mengen bilden einen Körper." | 475 | theorem | appendix-thm-reduzible-koerper |
| unnumbered spaced statement on G_{δσδ} | 479 | theorem | appendix-thm-g-delta-sigma-delta |
| (G) list of the group's elements | 484 | md, \tag{G} | appendix-eq-G |
| (ψ), (φ), (φψ) transformations | 484 | md, \tag | appendix-eq-psi, appendix-eq-phi, appendix-eq-phi-psi |

Displays per page (all as `md`): 465: 8; 466: 4; 469: 2; 474: 5; 475: 5; 476: 3; 477: 1;
478: 6; 479: 4; 480: 5; 483: 1; 484: 6; 485: 4; 486: 5. Other pages: none.

## 4. Numbering

Book numbering; the one numbered equation (1) gets PreTeXt's appendix number; hand tags for (G),
(ψ), (φ), (φψ). No figures, no tables.

## 5. Macros and notation

Existing `\FS`, `\FD`, `\Lim` reused. No new macros. Fraktur 𝔐, 𝔎, 𝔉, 𝔊, 𝔖, 𝔇 as `\mathfrak`.
Set inclusion `\subseteq`/`\supseteq`, numeric `\leqq`/`\geqq` (conventions). Distance `\overline{xy}`.
Σ as `\Sigma` (letter-size, with `\mathop{\Sigma}\limits_\xi` where an index sits underneath).

## 6. Bibliography

The notes are themselves the bibliography, as running prose; no `biblio` elements. Titles marked
`pubtitle` (books, journals) and `articletitle` (articles); spaced author names `em`.

## 7. Figures and tables

None. The class assignment "Aufstellung" (PDF 486) is a display with an `array`.

## 8. Render risks

`\tag{\varphi\psi}` and `\tag{G}` in displays without `number`; `array` with vertical rules;
`\mathop{\Sigma}\limits`.

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original

See notes.md.

## 11. Judgments

See notes.md.
