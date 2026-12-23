# Lie Algebras in Particle Physics

A LaTeX transcription of Howard Georgi, *Lie Algebras in Particle Physics: From Isospin to Unified Theories*, 2nd edition (1999), re-set from the printed 147 x 229 mm page to A4. The structure follows [Theory-of-Elasticity](https://github.com/Gauss963/Theory-of-Elasticity).

Compile with:

```
tectonic main.tex
```

## Structure

| File | Contents |
|---|---|
| `main.tex` | Preamble and macros, cover, title page, dedication, table of contents; inputs each chapter |
| `introduction.tex` | Why Group Theory? (book p. 1, scanned PDF p. 20) |
| `chapter1.tex` | Chapter 1: Finite Groups (book pp. 2-42, scanned PDF pp. 21-61) |
| `chapter2.tex` | Chapter 2: Lie Groups (book pp. 43-55, scanned PDF pp. 62-74) |
| `chapter3.tex` to `chapter27.tex`, `preface.tex`, `epilogue.tex`, `index.tex` | Not transcribed yet; the matching lines in `main.tex` are commented out |
| `figures/` | Diagrams redrawn in TikZ. The book numbers its diagrams as equations, so `fig1-106.tex` is the diagram of Eq. (1.106); `fig1-F.tex` belongs to Problem 1.F. |
| `cover/` | The A4 cover, included as a full page |

## Conventions

- **Page anchors:** `\origpage{n}` marks where page *n* of the printed book begins; the comment `% Source PDF NNN` beside it gives the page of the scan.
- **Equations:** `\eqn{1.5}` gives the number exactly as printed and labels it; `\er{1.5}` is a clickable reference. A reference to a number that does not exist gives a LaTeX warning.
- **Theorems:** `\begin{thm}{1.4}`, referred to with `\tr{1.4}`. **Problems:** `\problems`, then `\problem{1.A}`.
- **Dirac notation:** `\ket{a}`, `\bra{a}`, `\braket{a}{b}`, `\me{a}{O}{b}`.
- **Young tableaux:** `\youngd{3,2,2,1}` (empty boxes, one number per row) and `\young{{1,2},{3}}` (filled).
- **Transcription notes:** footnotes marked with a dagger (`\ednote`).

## Transcription notes

| Location | As printed | Note |
|---|---|---|
| Eq. 1.115 | entries (2,6) and (4,6) are -sqrt(3)/6 | Should be -1/6 (dagger note in the text) |

Slips of wording are kept as printed without a note, e.g. "as least as far as physics" (p. 1), "An Abelian group in one in which" (p. 3), "occurences" (p. 15), "It's characters are" (p. 22), "This constructions shows" (p. 24), "it would be make sense" (p. 49).

## Verification

- **Chapter 1:** equations 1.1-1.164, Theorems 1.1-1.8, Problems 1.A-1.F, 24 sections. **Chapter 2:** equations 2.1-2.66, Problems 2.A-2.C, 7 sections. Numbers run without gaps, and page anchors run from 1 to 55.
- The prose was compared word by word (words of four letters or more) with the OCR layer of the scan; every difference was OCR noise.
- The matrices were checked numerically: both representations of S3 satisfy the multiplication table (1.20), and the projectors (1.115)-(1.125) were recomputed from (1.96) and (1.109).
- The other formulas were read from the scan but have not been proofread a second time.
