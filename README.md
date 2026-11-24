# The Steiner Problem — May 2026

<img src="figures/soap-bubbles.png" alt="Soap bubbles meeting along curves" width="320">

📄 [Sophia-MAI-M1-Steiner-Problem.pdf](Sophia-MAI-M1-Steiner-Problem.pdf) · 19 pages · written in English
🎤 [Presentation-TER-Steiner.pptx](Presentation-TER-Steiner.pptx) · slides of the oral presentation

**Date:** May 2026
**Context:** written as part of my coursework, M1 research project (TER) in
mathematics at Université Paris-Est Créteil (UPEC), supervised by
**Vincent Millot**.
**Authors:** Sophia MAI and Clo REYNAUD.

## Main result

If $E$ is a metric space in which every closed ball is compact, then for any
finite set of points that can be joined by a connected closed set of finite
length, there exists a connected closed set containing these points whose
length (1-dimensional Hausdorff measure) is minimal. In other words, a
solution to the Steiner problem exists in $E$.

The proof uses the direct method of the calculus of variations: Blaschke's
theorem gives compactness for the Hausdorff distance, and Gołąb's theorem
gives lower semicontinuity of the Hausdorff measure along connected sets.

## Contents

The Steiner problem asks for the shortest connected set containing a finite
number of given points, the mathematics behind soap films. We study the
existence of solutions beyond Euclidean geometry, in general metric spaces,
with the direct method of the calculus of variations, following L. Ambrosio
and P. Tilli, *Topics on Analysis in Metric Spaces*.

1. **The parametric approach:** existence of a curve of minimal length
   between two points (total variation, metric derivative, Arzelà–Ascoli,
   arc-length reparametrisation).
2. **Non-parametric formulation:** compact connected sets minimising the
   1-dimensional Hausdorff measure, and the equivalence between the length of
   a curve and the Hausdorff measure of its image.
3. **The Steiner problem for n points:** Steiner trees, the 120° junction
   condition, and existence of a global minimum using the Hausdorff distance
   and the Hausdorff measure.

## Files

- `Sophia-MAI-M1-Steiner-Problem.pdf`: the report
- `Presentation-TER-Steiner.pptx`: the slides
- `template.tex`, `prefix.tex`, `template.bib`, `my_biblatex.sty`: LaTeX source
- `figures/`: images used in the report
