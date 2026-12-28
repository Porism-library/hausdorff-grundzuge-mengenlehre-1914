# Notes: preface (Vorwort), printed pp. V–VI, PDF 11–12

## What was done
- Read the skill (SKILL.md, scans.md, pitfalls.md) and `transcription/conventions.md`.
- Pass 1: manifest in `manifest.md`. The entry is prose only: no mathematics, displays,
  footnotes, figures or numbered items.
- Pass 2: prose from the OCR (`./scan pagetext 11 12`), checked line by line against the page
  images, with zooms of PDF 11 (middle and end) and PDF 12 (closing lines, the Blaschke line).
  OCR damage repaired from the image: line-start letters lost at the left margin on PDF 11
  ("nd" → "und", "räzision" → "Präzision", "Berdem" → "außerdem", "it" → "mit", "inen" →
  "seinen", "ch" → "auch"); the garbled line "En Kredit hin" → "persönlichen Kredit hin";
  "den mir ten Forderungen" → "den mir vorschwebenden Forderungen"; "80 ist" → "so ist";
  "nicht -" → "nicht nur" (PDF 12); stray quotes, bars and apostrophes dropped.
- Line-end hyphenations joined (dar-/zustellen, ge-/ordneten, Plau-/sible, mög-/lichst,
  un-/nötig, inner-/halb, außer-/dem, historisch-philo-/logischen → historisch-philologischen,
  Punktmengen-/theorie, ver-/allgemeinert, ver-/knüpft). "historisch-philologischen" keeps
  its first hyphen, which is printed mid-line.
- Page comments: page V (PDF 11), page VI (PDF 12, falls mid-paragraph).
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Judgments for the reviewer
- **Letterspaced words** (PDF 11: "Voltaireschen"; PDF 12: "J. O. Müller", "W. Blaschke",
  "Greifswald") are marked `<em>`, following ch1's handling of letterspaced names.
  The dateline's "Greifswald" may be only typographic spacing; a reviewer may prefer it plain.
- **Signature** "Felix Hausdorff." (bold, flush right, PDF 12) is an `attribution`, since the
  schema refuses `signature` in a `preface`. The closing full stop is kept as printed. The
  dateline is a plain paragraph.
- **"Anhang"** (PDF 12) is an `xref` to the appendix entry (`appendix`) with custom text.
- **"insbesondere oder außerdem"** (PDF 11): the page prints exactly this; transcribed as printed.
- **A speck** between "hoffen" and "dürfte" (PDF 11) is not a mark of the text; left out, with a comment.
- "W. Blaschke": the page sets only a thin space after "W."; written as an ordinary space.

## Looks wrong in the original
Nothing.

## Unreadable
Nothing.

## Renumbered divisions
None.

## Conventions to add
- Letterspaced (gesperrt) words in the prose, including proper names, are `<em>` (as ch1 already does).
