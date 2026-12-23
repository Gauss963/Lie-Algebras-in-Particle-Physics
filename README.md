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
| `chapter16.tex` | Chapter 16: Color (book pp. 214-220, scanned PDF pp. 233-239) |
| `chapter17.tex` | Chapter 17: Constituent Quarks (book pp. 221-224, scanned PDF pp. 240-243) |
| `chapter18.tex` | Chapter 18: Unified Theories and SU(5) (book pp. 225-236, scanned PDF pp. 244-255) |
| `chapter19.tex` | Chapter 19: The Classical Groups (book pp. 237-243, scanned PDF pp. 256-262) |
| `chapter20.tex` | Chapter 20: The Classification Theorem (book pp. 244-254, scanned PDF pp. 263-273) |
| `chapter21.tex` | Chapter 21: SO(2n+1) and Spinors (book pp. 255-264, scanned PDF pp. 274-283) |
| `chapter22.tex` | Chapter 22: SO(2n+2) Spinors (book pp. 265-269, scanned PDF pp. 284-288) |
| `chapter23.tex` | Chapter 23: SU(n) in SO(2n) (book pp. 270-281, scanned PDF pp. 289-300) |
| `chapter24.tex` | Chapter 24: SO(10) (book pp. 282-290, scanned PDF pp. 301-309) |
| `chapter25.tex` | Chapter 25: Automorphisms (book pp. 291-296, scanned PDF pp. 310-315) |
| `chapter26.tex` | Chapter 26: Sp(2n) (book pp. 297-301, scanned PDF pp. 316-320) |
| `chapter27.tex` | Chapter 27: Odds and Ends (book pp. 302-310, scanned PDF pp. 321-329) |
| `epilogue.tex` | Epilogue (book p. 311, scanned PDF p. 330) |
| `index.tex` | Index (book pp. 312-320, scanned PDF pp. 331-339); page numbers are those of the printed book and link to the matching place in the text |
| `figures/` | Diagrams redrawn in TikZ. The book numbers its diagrams as equations, so `fig1-106.tex` is the diagram of Eq. (1.106); `fig1-F.tex` belongs to Problem 1.F. Unnumbered diagrams: `fig8-G2.tex` (after Eq. 8.38), `fig8-C.tex` (Problem 8.C), `fig9-p126.tex` (p. 126). The lettered displays (a)-(d) of chapter 20 are `fig20-a.tex` to `fig20-d.tex`, and `fig20-na.tex` to `fig20-nd2.tex` with the coefficients in the circles. |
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
| Eq. 18.20 | exponent of nu-bar | Has a stray comma |
| Eq. 18.23 | xi^{a5} = +psi-bar_1 | The relative sign of the a4 and a5 lines should be negative in the convention of Eqs. 18.3-18.4 |
| after Eq. 19.28 | Sp(N) | Sp(2N) in the notation of the chapter |
| p. 253 | "B_k and D_{n-k}" | The subgroup then named, SO(2k) x SO(2n-2k+1), is D_k x B_{n-k} |
| ch. 21, footnote 1 | alpha^1 | The root e^1 is meant |
| Eq. 23.17, line 1 | Gamma with upper indices x, z | z should be a lower index |
| Eq. 23.22 | Gamma'_m | Should be Gamma_{m'} |
| after Eq. 23.31 | D^k | Means the antisymmetric tensor of rank k, not the spinor D^n when k = n |
| after Eq. 23.42 | SU(2n+1); (-1)^((n-k)(n-k-1)/2) | Should be SO(2n+1); Eq. 23.30 has n-k+1 |
| Eqs. 24.6, 24.7 | weights +-(e^4 -+ e^5) | A factor 1/2 is missing |
| Eq. 25.8 | comma after the arrow | Stray |
| after Eq. 26.5 | orthogonal to e^j | Should be orthogonal to nu^j |
| after Eq. 26.20 | highest weight 2 nu^1 | Should be 2 mu^1 |
| Eq. 26.27 | last coefficient 1/n | Should be 1/(2n) |
| before Eq. 26.29 | D^1 x D^1-bar | sigma_2 is the singlet in D^1 x D^1 |
| Eq. 27.18, third box | 10-11 | A comma is missing |

Every row has a dagger note in the text.

Slips of wording are kept as printed without a note, e.g. "as least as far as physics" (p. 1), "An Abelian group in one in which" (p. 3), "occurences" (p. 15), "It's characters are" (p. 22), "This constructions shows" (p. 24), "it would be make sense" (p. 49), "If often happens" (p. 75), "conbination" (ch. 5), "we could has just used" (ch. 8), "builiding" (ch. 9), "arbitary" (chs. 10, 13), "Shur's lemma" (ch. 10), "in the early 1960" (ch. 11), "Simlarly" (ch. 13), "anglar momentum" (ch. 14), "The are four infinite series" (ch. 19), "matricies" (ch. 19), "constuct" (ch. 21), "tranformation" (ch. 25), "doted triangle" (ch. 27), "Gellf-Mann" and "invarant" (index). Two are slips of terminology: before Eq. 9.40 "not a root" should be "not a weight", and below Eq. 13.15 the simple root is a difference of weights of the defining representation, not of "fundamental weights".

## Verification

- **Chapter 1:** equations 1.1-1.164, Theorems 1.1-1.8, Problems 1.A-1.F, 24 sections. **Chapter 2:** equations 2.1-2.66, Problems 2.A-2.C, 7 sections. **Chapters 3-27:** equations 3.1-27.28, Theorems 8.9 and 10.10, and all problems. Numbers run without gaps, page anchors run from 1 to 320, and no internal link is broken.
- The prose was compared word by word (words of four letters or more) with the OCR layer of the scan; every difference was OCR noise.
- The matrices were checked numerically: both representations of S3 satisfy the multiplication table (1.20), and the projectors (1.115)-(1.125) were recomputed from (1.96) and (1.109).
- Weight diagrams, q-p box diagrams and weight layers were generated from computed weights, and every diagram was compared with the scan.
- Also checked numerically: the spin matrices and Clebsch-Gordan coefficients of chapter 3, the operator algebra (4.40)-(4.46), the Gell-Mann matrices and roots, the G2 and C3 roots, the tableau decompositions and dimensions of chapters 12 and 13, the mass formulas of chapter 11, the energy levels (14.25), the baryon wave functions and magnetic moments of chapter 15, and the general Clebsch-Gordan formula (second form of 10.118) for all spins up to 3.
- For chapters 16-27: the Casimir values and the SU(5) decompositions, the root systems behind every Dynkin and extended Dynkin diagram of chapter 20, the spinor generators, the matrix R and the Clifford algebra relations of chapters 21-23 (n = 1 to 5), the SO(10) branchings, the SO(8) automorphism, the Sp(2n) tensors, and the 27 weights of E6 (all 81 boxes of Eqs. 27.11, 27.16 and 27.17).
- The index has 344 entries; the page numbers were checked against the text of the pages they point to.
- The other formulas were read from the scan; only samples of them have been proofread a second time.
