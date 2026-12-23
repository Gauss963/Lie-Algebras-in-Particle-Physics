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
| `preface.tex` | Preface to the Revised Edition (book p. xi, scanned PDF p. 12) |
| `introduction.tex` | Why Group Theory? (book p. 1, scanned PDF p. 20) |
| `chapter1.tex` | Chapter 1: Finite Groups (book pp. 2-42, scanned PDF pp. 21-61) |
| `chapter2.tex` | Chapter 2: Lie Groups (book pp. 43-55, scanned PDF pp. 62-74) |
| `chapter3.tex` | Chapter 3: SU(2) (book pp. 56-67, scanned PDF pp. 75-86) |
| `chapter4.tex` | Chapter 4: Tensor Operators (book pp. 68-78, scanned PDF pp. 87-97) |
| `chapter5.tex` | Chapter 5: Isospin (book pp. 79-89, scanned PDF pp. 98-108) |
| `chapter6.tex` | Chapter 6: Roots and Weights (book pp. 90-97, scanned PDF pp. 109-116) |
| `chapter7.tex` | Chapter 7: SU(3) (book pp. 98-102, scanned PDF pp. 117-121) |
| `chapter8.tex` | Chapter 8: Simple Roots (book pp. 103-124, scanned PDF pp. 122-143) |
| `chapter9.tex` | Chapter 9: More SU(3) (book pp. 125-137, scanned PDF pp. 144-156) |
| `chapter10.tex` | Chapter 10: Tensor Methods (book pp. 138-165, scanned PDF pp. 157-184) |
| `chapter11.tex` | Chapter 11: Hypercharge and Strangeness (book pp. 166-177, scanned PDF pp. 185-196) |
| `chapter12.tex` | Chapter 12: Young Tableaux (book pp. 178-186, scanned PDF pp. 197-205) |
| `chapter13.tex` | Chapter 13: SU(N) (book pp. 187-197, scanned PDF pp. 206-216) |
| `chapter14.tex` | Chapter 14: 3-D Harmonic Oscillator (book pp. 198-204, scanned PDF pp. 217-223) |
| `chapter15.tex` | Chapter 15: SU(6) and the Quark Model (book pp. 205-213, scanned PDF pp. 224-232) |
| `chapter16.tex` to `chapter27.tex`, `epilogue.tex`, `index.tex` | Not transcribed yet; the matching lines in `main.tex` are commented out |
| `figures/` | Diagrams redrawn in TikZ. The book numbers its diagrams as equations, so `fig1-106.tex` is the diagram of Eq. (1.106); `fig1-F.tex` belongs to Problem 1.F. Unnumbered diagrams: `fig8-G2.tex` (after Eq. 8.38), `fig8-C.tex` (Problem 8.C), `fig9-p126.tex` (p. 126). |
| `cover/` | The A4 cover, included as a full page |

## Conventions

- **Page anchors:** `\origpage{n}` marks where page *n* of the printed book begins; the comment `% Source PDF NNN` beside it gives the page of the scan.
- **Equations:** `\eqn{1.5}` gives the number exactly as printed and labels it; `\er{1.5}` is a clickable reference. A reference to a number that does not exist gives a LaTeX warning.
- **Theorems:** `\begin{thm}{1.4}`, referred to with `\tr{1.4}`. **Problems:** `\problems`, then `\problem{1.A}`.
- **Dirac notation:** `\ket{a}`, `\bra{a}`, `\braket{a}{b}`, `\me{a}{O}{b}`.
- **Young tableaux:** `\youngd{3,2,2,1}` (empty boxes, one number per row) and `\young{{1,2},{3}}` (filled).
- **Weight diagrams, q-p boxes, Dynkin diagrams:** `\waxes`, `\rb`/`\rbnum` and `\dlink`, defined in `main.tex`.
- **Transcription notes:** footnotes marked with a dagger (`\ednote`).

## Transcription notes

| Location | As printed | Note |
|---|---|---|
| Eq. 1.115 | entries (2,6) and (4,6) are -sqrt(3)/6 | Should be -1/6 |
| Eq. 3.32 | off-diagonal entries of J1 and J2 are sqrt(3/2) and 2 | Should be sqrt(3)/2 and 1; the printed matrices fail the commutation relations |
| Eq. 4.39 | no right-hand side | "= 0" is missing |
| after Eq. 8.25 | (E^-)^m | The exponent should be q |
| Eqs. 8.63-8.66 | sqrt(6), 3, 9/sqrt(6); 1/sqrt(6), 1/3, sqrt(6)/9 | Off by a factor sqrt(2): should be sqrt(3), 3/sqrt(2), 3 sqrt(3)/2; 1/sqrt(3), sqrt(2)/3, 2/(3 sqrt(3)) |
| Eq. 8.67, line 4 | alpha.H | Should be alpha^1.H |
| Eq. 9.18 | second factor under the square root | Has the wrong overall sign |
| p. 157 | v with label 2s1+2s2 | Should be s1+s2, m1+m2 |
| p. 160 | k between 0 and abs(s1-s2) | Should be 0 to 2 min(s1,s2) |
| p. 160 | "the k index" (twice) | Should be "the j index" |
| after Eq. 10.114 | 2 <= m <= k | Should be p+2 <= m <= k |
| Eqs. 10.116, 10.117 | lower entry of the binomial, and the binomial of the k = 1 case | Both should be the binomial that appears in Eq. 10.118 |
| Eq. 10.118, first form | | Lacks 1/((2s1-k)! (2s2-k)!)^(1/2); the second form is correct |
| Problem 10.E | "approximately SU(3) invariant" | Presumably SU(2) |
| Eq. 15.32 | mu_Lambda = -(1/3) m/m_s | A factor mu_P is missing |

Every row has a dagger note in the text.

Slips of wording are kept as printed without a note, e.g. "as least as far as physics" (p. 1), "An Abelian group in one in which" (p. 3), "occurences" (p. 15), "It's characters are" (p. 22), "This constructions shows" (p. 24), "it would be make sense" (p. 49), "If often happens" (p. 75), "conbination" (ch. 5), "we could has just used" (ch. 8), "builiding" (ch. 9), "arbitary" (chs. 10, 13), "Shur's lemma" (ch. 10), "in the early 1960" (ch. 11), "Simlarly" (ch. 13), "anglar momentum" (ch. 14). Two are slips of terminology: before Eq. 9.40 "not a root" should be "not a weight", and below Eq. 13.15 the simple root is a difference of weights of the defining representation, not of "fundamental weights".

## Verification

- **Chapter 1:** equations 1.1-1.164, Theorems 1.1-1.8, Problems 1.A-1.F, 24 sections. **Chapter 2:** equations 2.1-2.66, Problems 2.A-2.C, 7 sections. **Chapters 3-15:** equations 3.1-15.34, Theorems 8.9 and 10.10, and all problems. Numbers run without gaps, page anchors run from 1 to 213, and no internal link is broken.
- The prose was compared word by word (words of four letters or more) with the OCR layer of the scan; every difference was OCR noise.
- The matrices were checked numerically: both representations of S3 satisfy the multiplication table (1.20), and the projectors (1.115)-(1.125) were recomputed from (1.96) and (1.109).
- Weight diagrams, q-p box diagrams and weight layers were generated from computed weights, and every diagram was compared with the scan.
- Also checked numerically: the spin matrices and Clebsch-Gordan coefficients of chapter 3, the operator algebra (4.40)-(4.46), the Gell-Mann matrices and roots, the G2 and C3 roots, the tableau decompositions and dimensions of chapters 12 and 13, the mass formulas of chapter 11, the energy levels (14.25), the baryon wave functions and magnetic moments of chapter 15, and the general Clebsch-Gordan formula (second form of 10.118) for all spins up to 3.
- The other formulas were read from the scan; only samples of them have been proofread a second time.
