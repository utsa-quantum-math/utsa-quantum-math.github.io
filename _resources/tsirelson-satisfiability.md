---
title: "Tsirelson’s problem as a question of satisfiability"
category: Preprints
author_sort: "Aubone Iovino Tall  Tsirelson's problem as a question of satisfiability"
contributor: "Olivia Aubone, José Iovino and Franklin D. Tall"
rights: "© 2026 Olivia Aubone, José Iovino and Franklin D. Tall. All rights reserved. Work in progress: please link to this page rather than posting copies."
summary: "Tsirelson’s problem asks whether two descriptions of separated quantum laboratories, by commuting operators on one Hilbert space and by tensor products of finite-dimensional spaces, predict the same correlations. The answer is negative in two ways: by the theorem of Ji, Natarajan, Vidick, Wright and Yuen, some commuting correlation lies at a positive distance from the set of finite-dimensional ones, and by Slofstra’s theorem, some limit of finite-dimensional correlations is not itself one. We show that these two failures are of different logical kinds. The first is detected by a single first-order condition, a quantum Bell inequality, i.e., a linear inequality in the entries of the correlation that every finite tensor structure satisfies and that this correlation violates. The second is compatible with every first-order condition common to the finite-dimensional structures: for fixed numbers of settings and outcomes, these conditions describe exactly the closure of their correlations, and a single axiom of the infinitary logic L_ω₁ω of real-valued structures, stating that the dimension is finite, recovers the finite-dimensional correlations exactly. Descriptive set theory makes the distinction sharp. For five settings with two outcomes each, on each side, the set of finite-dimensional correlations is 𝚺⁰₂-complete, even relative to its closure, and on an explicit curve of limits of finite-dimensional correlations, the points with a realization by tensor products of Hilbert spaces, of finite or of arbitrary dimension, are exactly those with rational parameter. Hence no sequence of statistical tests on memoryless devices, even tests that choose their settings and when to stop adaptively, decides in the limit, with error probabilities tending to zero, whether a point in the closure of the finite-dimensional correlations is realizable in finite dimension, or by tensor products of Hilbert spaces of any dimension."
files:
  - text: "Tsirelson’s problem as a question of satisfiability"
    url: /assets/notes/tsirelson_satisfiability.pdf
    label: PDF
tags: [quantum foundations, logic, topology]
stylesheet: /assets/css/tsirelson-satisfiability.css
---

<div class="tsirelson-resource" markdown="1">

<nav class="tsirelson-menu" aria-label="On this page" markdown="0">
  <a class="tsirelson-dictionary-link" href="#dictionary">Dictionary</a>
  <a class="tsirelson-commentary-link" href="#commentary-on-the-table">Table commentary</a>
  <details class="tsirelson-abstract">
    <summary>Abstract</summary>
    <div class="tsirelson-abstract-panel">
      <h2>Abstract</h2>
      <p>Tsirelson’s problem asks whether two descriptions of separated quantum laboratories, by commuting operators on one Hilbert space and by tensor products of finite-dimensional spaces, predict the same correlations. The answer is negative in two ways: by the theorem of Ji, Natarajan, Vidick, Wright and Yuen, some commuting correlation lies at a positive distance from the set of finite-dimensional ones, and by Slofstra’s theorem, some limit of finite-dimensional correlations is not itself one. We show that these two failures are of different logical kinds. The first is detected by a single first-order condition, a quantum Bell inequality, i.e., a linear inequality in the entries of the correlation that every finite tensor structure satisfies and that this correlation violates. The second is compatible with every first-order condition common to the finite-dimensional structures: for fixed numbers of settings and outcomes, these conditions describe exactly the closure of their correlations, and a single axiom of the infinitary logic L<sub>ω₁ω</sub> of real-valued structures, stating that the dimension is finite, recovers the finite-dimensional correlations exactly. Descriptive set theory makes the distinction sharp. For five settings with two outcomes each, on each side, the set of finite-dimensional correlations is 𝚺⁰₂-complete, even relative to its closure, and on an explicit curve of limits of finite-dimensional correlations, the points with a realization by tensor products of Hilbert spaces, of finite or of arbitrary dimension, are exactly those with rational parameter. Hence no sequence of statistical tests on memoryless devices, even tests that choose their settings and when to stop adaptively, decides in the limit, with error probabilities tending to zero, whether a point in the closure of the finite-dimensional correlations is realizable in finite dimension, or by tensor products of Hilbert spaces of any dimension.</p>
    </div>
  </details>
  <a class="tsirelson-paper-link" href="{{ page.files.first.url | relative_url }}">Read the paper (PDF)</a>
</nav>

## Dictionary

The same distinctions in model theory, descriptive set theory, topology, computation, and experiment.

<div class="dictionary" role="region" aria-label="Dictionary table" tabindex="0" markdown="0">
<table aria-label="Dictionary across five disciplines">
<thead>
<tr><th scope="col">Model theory</th><th scope="col">Descriptive set theory</th><th scope="col">Topology</th><th scope="col">Computation</th><th scope="col">Experiment</th></tr>
</thead>
<tbody>
<tr><td>the negation φ &gt; r of a condition, where φ is built from the correlation sentences by first-order connectives; every open set is a countable union of such sets</td><td><span class="cls">𝚺⁰₁</span></td><td>open set</td><td>Σ⁰₁: recursively enumerable; for encoded games, value 1 against at most ½ (<a href="https://arxiv.org/abs/2001.04383">Ji, Natarajan, Vidick, Wright and Yuen</a>)</td><td>confirmed by an estimate with a certified error bound, such as a violated Bell inequality</td></tr>
<tr><td>the correlations of the models of a first-order theory that bounds the outcomes by K and L, such as C̄<sub>q</sub></td><td><span class="cls">𝚷⁰₁</span></td><td>closed set</td><td>Π⁰₁: co-recursively enumerable; for encoded games, commuting value 1 against at most ½ (<a href="https://arxiv.org/abs/2510.07162">Lin</a>)</td><td>refuted by an estimate with a certified error bound, such as one whose error ball misses the correlations of dimension at most a fixed bound</td></tr>
<tr><td>ultraproducts and Łoś’s theorem</td><td>limits along a nonprincipal ultrafilter on ℕ</td><td>a limit of correlations of models is the correlation of a model</td><td>–</td><td>a limit of ever larger finite laboratories, such as the correlations given by <a href="https://arxiv.org/abs/1703.08618">Slofstra’s theorem</a></td></tr>
</tbody>
<tbody>
<tr><td>a countable disjunction of first-order conditions with a gap, such as Dim</td><td><span class="cls">𝚺⁰₂</span></td><td>F<sub>σ</sub>; here σ-compact, one compact set for each bound on the dimension</td><td>Σ⁰₂: verifiable in the limit</td><td>some finite dimension suffices, each false bound being refutable at finite precision</td></tr>
<tr><td>a countable intersection of countable unions of negated conditions on the correlation sentences</td><td><span class="cls">𝚷⁰₂</span></td><td>G<sub>δ</sub></td><td>Π⁰₂: refutable in the limit; for encoded games, quantum value exactly 1 (<a href="https://arxiv.org/abs/2110.04651">Mousavi, Nezhadi and Yuen</a>)</td><td>countably many properties, each confirmable at finite precision</td></tr>
<tr><td>describable in both of the two preceding forms</td><td><span class="cls">𝚫⁰₂</span></td><td>both F<sub>σ</sub> and G<sub>δ</sub>; its indicator function is a pointwise limit of continuous functions</td><td>Δ⁰₂: limit computable</td><td>decided in the limit by tests, each with a predetermined finite number of rounds (<a href="https://doi.org/10.1214/aos/1176325360">Dembo and Peres</a>)</td></tr>
</tbody>
<tbody>
<tr><td>Henkin types of a countable fragment of L<sub>ω₁ω</sub> in a countable vocabulary; omitting types (<a href="https://arxiv.org/abs/2611.02247">Aubone, Dueñez and Iovino</a>)</td><td>Polish space; Baire category, used here in two spaces: types, and correlations</td><td>a G<sub>δ</sub> subset of a compact metrizable space; inside the correlations, a Cantor set as in Hurewicz’s theorem</td><td>–</td><td>the points of a comeager subset of such a Cantor set have no finite-dimensional commuting realization</td></tr>
</tbody>
<tbody>
<tr><td>for every ε &gt; 0, some finite tensor structure has correlation within ε of p</td><td>p ∈ C̄<sub>q</sub>, a 𝚷⁰₁ condition</td><td>p lies in the compact set C̄<sub>q</sub></td><td>undecidable for algebraically encoded p, for some fixed numbers of settings and outcomes (<a href="https://arxiv.org/abs/2101.11087">Fu, Miller and Slofstra</a>)</td><td>the approximate form: realizable by finite laboratories to any accuracy</td></tr>
<tr><td>some finite tensor structure has correlation exactly p; the theory Σ<sub>p,0</sub>, which prescribes p and contains Dim, is satisfiable</td><td>p ∈ C<sub>q</sub>, a 𝚺⁰₂ condition, not 𝚷⁰₂ in general (Theorem D)</td><td>p lies in the σ-compact set C<sub>q</sub>, which need not be G<sub>δ</sub></td><td>Σ⁰₁ for algebraically encoded p, and not known to be decidable (<a href="https://arxiv.org/abs/2101.11087">Fu, Miller and Slofstra</a>); Σ⁰₂-complete under computable maps for five settings with two outcomes each (Theorem E)</td><td>the exact form: realizable by finite laboratories</td></tr>
</tbody>
</table>
</div>

## Commentary on the table

The commentary follows Section 5.1 of the paper.

A *correlation* here is the whole array of joint outcome probabilities. Its entry \\(p(x,y,k,l)\\) is the probability that Alice obtains \\(k\\) and Bob obtains \\(l\\) when their settings are \\(x\\) and \\(y\\). A class of structures gives a set of arrays by taking the correlation of each structure in the class. Passing to this image amounts to asking whether a given array has a realization. The logical form of the axioms alone gives no general rule for the Borel class of the image.

### Model theory and topology

Fix the settings and outcome labels of both parties. For a first-order theory containing the base axioms and the prescribed outcome cutoffs, Łoś’s theorem makes the set of correlations of its models closed. Given a convergent sequence of such arrays, take an ultraproduct of models realizing them. The ultraproduct still satisfies the theory, and its correlation is the limit of the arrays.

A fixed bound on the dimension of a commuting realization is first-order. Each bound therefore gives a closed subset of the finite probability cube, hence a compact set. The union over all bounds is the finite tensor set \\(C_{\mathrm q}\\), so this set is \\(F_\sigma\\). The infinitary axiom *Dim* gives the same conclusion directly. It says that a numerical infimum of nonnegative packing values is zero. In infinite dimension those values have a common positive lower bound, and in finite dimension they are eventually zero. Thus *Dim* holds precisely when some packing value vanishes. With the outcome cutoffs imposed, each such first-order vanishing condition has a closed correlation image.

A curve gives the obstruction in the other direction. With five settings per party, each with two possible outcome labels, the paper constructs a continuous curve in the closure of \\(C_{\mathrm q}\\) whose points belong to \\(C_{\mathrm q}\\) exactly at rational parameters. The rationals are not a \\(G_\delta\\) subset of the parameter interval, so \\(C_{\mathrm q}\\) cannot be \\(G_\delta\\) even relative to its closure.

The Henkin row records a parallel use of Baire category. For a countable fragment in a countable vocabulary, the Henkin types form a Polish space, and a category argument there yields an omitting types theorem. In the correlation space, category instead describes which points of a Cantor witness can be realized in finite dimension.

### Experiment

In the verification and refutation rows, an idealized observer receives estimates with certified errors tending to zero. An open property can be verified once a whole error ball lies inside it. To refute a fixed total dimension bound \\(d\\), it suffices for the error ball to miss \\(C_{\mathrm q}^{\le d}\\), the correlations admitting a single commuting realization on a Hilbert space of dimension at most \\(d\\).

A dimension witness typically uses a bound on each party’s *local* space. A linear inequality valid under that bound is also valid on the convex hull of the corresponding correlations. It therefore cannot detect points in that hull that require mixing different bounded strategies. In the total-dimension set above, the bound applies to one realization of the entire array, including any mixture produced by a shared random choice of strategy independent of the settings.

Actual experiments give sampled frequencies. For a fixed correlation and memoryless devices, the paper shows that a set can be decided with pointwise vanishing error precisely when it is both \\(F_\sigma\\) and \\(G_\delta\\) relative to the closed set of correlations under consideration. Each test must stop almost surely on that set and may choose settings and when to stop adaptively. The criterion applies even on the promise that the unknown correlation lies in the closure of \\(C_{\mathrm q}\\).

### Computation

The boldface classes describe subsets of correlation space. The lightface entries concern finite encodings of games or arrays. A nonlocal game specifies a distribution on pairs of settings and a rule for accepting the two outcomes given those settings. Its quantum and commuting values are the suprema of the acceptance probability over finite tensor and commuting correlations, respectively.

For algebraically encoded arrays of fixed size, one can search through the finite dimension bounds. At each bound, quantifier elimination over the real field decides whether the array has a realization within that bound. This gives a procedure that halts on the arrays in \\(C_{\mathrm q}\\), and the paper leaves decidability open. The statistical result concerns decision rules even without a computability requirement.

The last two rows distinguish approximation to arbitrary accuracy by finite tensor correlations from exact finite tensor realization. Every point of the five-setting curve has the first property, and exactly the points with rational parameter have the second.

</div>
