---
title: "Tsirelson’s problem as a question of satisfiability"
category: Preprints
author_sort: "Iovino Tall  Tsirelson's problem as a question of satisfiability"
contributor: "José Iovino and Franklin D. Tall"
rights: "© 2026 José Iovino and Franklin D. Tall. All rights reserved. Work in progress: please link to this page rather than posting copies."
summary: "Tsirelson’s problem asks whether two descriptions of separated quantum laboratories, by commuting operators on one Hilbert space and by tensor products of finite-dimensional spaces, predict the same correlations. The answer is negative in two ways: by the theorem of Ji, Natarajan, Vidick, Wright and Yuen, some commuting correlation lies at a positive distance from the finite-dimensional ones, and by Slofstra’s theorem, some limit of finite-dimensional correlations is not itself one. We show that the two failures are of different logical kinds. Every commuting correlation outside the closure of the finite-dimensional ones violates a single first-order condition, a linear Bell inequality valid on all finite-dimensional correlations. Every point of the closure has a realization that satisfies the entire first-order theory common to the finite-dimensional structures. For fixed numbers of settings and outcomes, this theory describes the closure exactly; together with a single axiom of the infinitary logic L_ω₁ω of real-valued structures, stating that the dimension is finite, it describes the finite-dimensional correlations exactly. For five settings per party with two outcomes each, the set of finite-dimensional correlations is 𝚺⁰₂-complete, even relative to its closure: on an explicit curve, the points realizable by tensor products of Hilbert spaces, of finite or of arbitrary dimension, are exactly those with rational parameter. Consequently, no sequence of statistical tests on memoryless devices, even adaptive ones, decides on the closure, with error probabilities tending to zero, whether a correlation is realizable in finite dimension. The effective form also holds: under computable maps, the set is complete for the lightface class Σ⁰₂, and along a computable sequence of correlations on the curve, the indices of the finite-dimensional ones form a set complete for the second level of the arithmetical hierarchy."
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
  <a class="tsirelson-commentary-link" href="#notation">Notation</a>
  <details class="tsirelson-abstract">
    <summary>Abstract</summary>
    <div class="tsirelson-abstract-panel">
      <h2>Abstract</h2>
      <p>Tsirelson’s problem asks whether two descriptions of separated quantum laboratories, by commuting operators on one Hilbert space and by tensor products of finite-dimensional spaces, predict the same correlations. The answer is negative in two ways: by the theorem of Ji, Natarajan, Vidick, Wright and Yuen, some commuting correlation lies at a positive distance from the finite-dimensional ones, and by Slofstra’s theorem, some limit of finite-dimensional correlations is not itself one. We show that the two failures are of different logical kinds. Every commuting correlation outside the closure of the finite-dimensional ones violates a single first-order condition, a linear Bell inequality valid on all finite-dimensional correlations. Every point of the closure has a realization that satisfies the entire first-order theory common to the finite-dimensional structures. For fixed numbers of settings and outcomes, this theory describes the closure exactly; together with a single axiom of the infinitary logic L<sub>ω₁ω</sub> of real-valued structures, stating that the dimension is finite, it describes the finite-dimensional correlations exactly. For five settings per party with two outcomes each, the set of finite-dimensional correlations is 𝚺⁰₂-complete, even relative to its closure: on an explicit curve, the points realizable by tensor products of Hilbert spaces, of finite or of arbitrary dimension, are exactly those with rational parameter. Consequently, no sequence of statistical tests on memoryless devices, even adaptive ones, decides on the closure, with error probabilities tending to zero, whether a correlation is realizable in finite dimension. The effective form also holds: under computable maps, the set is complete for the lightface class Σ⁰₂, and along a computable sequence of correlations on the curve, the indices of the finite-dimensional ones form a set complete for the second level of the arithmetical hierarchy.</p>
    </div>
  </details>
  <a class="tsirelson-paper-link" href="{{ page.files.first.url | relative_url }}">Download the paper (PDF)</a>
</nav>

## Dictionary

Tsirelson asked whether two classes of correlations are equal, and three distinct classes have emerged. The table describes them in four languages.

<div class="dictionary ts-classes" role="region" aria-label="Table 1" tabindex="0" markdown="0">
<table aria-label="The three classes of Tsirelson's problem in four languages">
<thead>
<tr><th scope="col"></th><th scope="col">Logic</th><th scope="col">Topology</th><th scope="col">Computation</th><th scope="col">Experiment</th></tr>
</thead>
<tbody>
<tr><th scope="row"><span class="ts-class ts-cqc">\(C_{\mathrm{qc}}\)</span>: the commuting correlations.<span class="ts-rowgloss">The ambient set of both failures; first-order once the outcomes are bounded.</span></th>
<td>The correlations of the models of \(T\) in which the outcomes lie in \([K]\) and \([L]\), a set of first-order conditions; with outcomes unbounded, Fin is needed.</td>
<td>Closed: <span class="cx">\(\boldsymbol{\Pi}^0_1\)</span>, compact and convex.</td>
<td>For encoded games, deciding commuting value 1 against at most ½ is <span class="cx">\(\Pi^0_1\)</span>-complete (<a href="https://arxiv.org/abs/2510.07162">Lin</a>).</td>
<td>The set on which the tests are run.</td></tr>
<tr><th scope="row"><span class="ts-class ts-cqa">\(\overline{C_{\mathrm q}}\)</span>: first-order definability.<span class="ts-rowgloss">A countable conjunction of first-order conditions; the approximate form. First failure: \(\overline{C_{\mathrm q}}\subsetneq C_{\mathrm{qc}}\) (<a href="https://arxiv.org/abs/2001.04383">Ji, Natarajan, Vidick, Wright and Yuen</a>).</span></th>
<td>The correlations of the models of the first-order theory \(U_{K,L}\); each point of \(C_{\mathrm{qc}}\setminus\overline{C_{\mathrm q}}\) is refuted by a single quantum Bell inequality.</td>
<td>Closed: <span class="cx">\(\boldsymbol{\Pi}^0_1\)</span>, and compact; its indicator function is upper semicontinuous, a decreasing limit of continuous functions.</td>
<td>Membership is undecidable for algebraically encoded correlations, for some fixed numbers of settings and outcomes (<a href="https://arxiv.org/abs/2101.11087">Fu, Miller and Slofstra</a>).</td>
<td>Decided in the limit on \(C_{\mathrm{qc}}\): experiment detects the first failure.</td></tr>
<tr><th scope="row"><span class="ts-class ts-cq">\(C_{\mathrm q}\)</span>: independence and Bourgain–Fremlin–Talagrand.<span class="ts-rowgloss">A countable disjunction of such conjunctions; the exact form. Second failure: \(C_{\mathrm q}\subsetneq\overline{C_{\mathrm q}}\) (<a href="https://arxiv.org/abs/1703.08618">Slofstra</a>).</span></th>
<td>The correlations of the models of \(U_{K,L}\) and Dim; no first-order consequence of Dim excludes a point of \(\overline{C_{\mathrm q}}\setminus C_{\mathrm q}\).</td>
<td><span class="cx">\(F_\sigma\)</span>: <span class="cx">\(\boldsymbol{\Sigma}^0_2\)</span>, and σ-compact. For five settings with two outcomes each, <span class="cx">\(\boldsymbol{\Sigma}^0_2\)</span>-complete and not <span class="cx">\(G_\delta\)</span> in \(\overline{C_{\mathrm q}}\), so its indicator function is not of Baire class 1; a Cantor set on the relative boundary of \(\overline{C_{\mathrm q}}\) carries the failure.</td>
<td><span class="cx">\(\Sigma^0_2\)</span>; for five settings with two outcomes each, <span class="cx">\(\Sigma^0_2\)</span>-complete under computable maps, so, by Shoenfield's limit lemma, not limit computable.</td>
<td>For five settings with two outcomes each, not decided in the limit on \(\overline{C_{\mathrm q}}\); tests reliable on \(C_{\mathrm q}\) accept wrongly infinitely often on a comeager subset of a Cantor set.</td></tr>
</tbody>
</table>
</div>

<figure class="ts-venn" markdown="0">
<svg viewBox="0 0 624 336" role="img" aria-label="The three classes, with a witness of each failure">
<ellipse cx="312" cy="168" rx="300" ry="162" fill="rgba(113,60,80,.07)" stroke="rgba(113,60,80,.55)" stroke-width="1.5"/>
<ellipse cx="246" cy="168" rx="186" ry="120" fill="rgba(113,60,80,.18)" stroke="rgba(113,60,80,.8)" stroke-width="2.4"/>
<ellipse cx="198" cy="168" rx="96" ry="69" fill="rgba(113,60,80,.34)" stroke="rgb(113,60,80)" stroke-width="1.5" stroke-dasharray="6 4"/>
<line x1="453" y1="27" x2="459" y2="309" stroke="rgb(113,60,80)" stroke-width="1.2" stroke-dasharray="5 4"/>
<g fill="#000" font-family="Georgia, serif" font-style="italic" font-size="20">
<text x="510" y="82">C<tspan font-size="13" dy="5" font-style="normal">qc</tspan></text>
<text x="252" y="88">C<tspan font-size="13" dy="5" font-style="normal">q</tspan></text><line x1="252" y1="68" x2="275" y2="68" stroke="#000" stroke-width="1.3"/>
<text x="186" y="174">C<tspan font-size="13" dy="5" font-style="normal">q</tspan></text>
<circle cx="510" cy="183" r="4"/><text x="516" y="203" font-size="17">p</text>
<circle cx="407" cy="228" r="4"/><text x="413" y="248" font-size="17">q</text>
</g>
</svg>
<figcaption><span>\(q\in\overline{C_{\mathrm q}}\setminus C_{\mathrm q}\) (<a href="https://arxiv.org/abs/1703.08618">Slofstra</a>): a model of \(U_{K,L}\) realizes it; Dim excludes it.</span><span>\(p\in C_{\mathrm{qc}}\setminus\overline{C_{\mathrm q}}\) (<a href="https://arxiv.org/abs/2001.04383">Ji, Natarajan, Vidick, Wright and Yuen</a>): one Bell inequality refutes it.</span></figcaption>
</figure>

## Notation

<div class="tsirelson-glossary" markdown="1">

*Correlations.* Alice chooses a setting \\(x\\) and obtains an outcome \\(k\\); Bob chooses \\(y\\) and obtains \\(l\\). The *correlation* is the array of the probabilities \\(p(x,y,k,l)\\).

*Commuting and finite tensor structures.* In a commuting structure, Alice's and Bob's measurements are projections on one Hilbert space, and each of Alice's commutes with each of Bob's; in a finite tensor structure, they act on the two factors of a tensor product of finite-dimensional spaces.

*\\(T\\) and \\(U_{K,L}\\).* \\(T\\) is the first-order theory of the commuting structures; \\(U_{K,L}\\) is the common first-order theory of the finite tensor structures whose outcomes lie in \\([K]\\) and \\([L]\\).

*\\(\\mathrm{Fin}\\) and \\(\\mathrm{Dim}\\).* The conditions of \\(L_{\\omega_1\\omega}\\) saying that every measurement has finitely many outcomes and that the space is finite-dimensional.

*Quantum Bell inequality.* A linear bound on the entries of a correlation that every finite tensor structure obeys.

*Decided in the limit.* A sequence of tests decides a set \\(A\\) in the limit on a set \\(P\\) of correlations if, at every point of \\(P\\), the probability that the \\(n\\)th test answers correctly whether the point lies in \\(A\\) tends to \\(1\\).

*Baire class 1.* A function is of Baire class 1 if it is the pointwise limit of a sequence of continuous functions. By Shoenfield's limit lemma, a set is limit computable exactly when it is \\(\\Delta^0_2\\).

</div>

</div>
