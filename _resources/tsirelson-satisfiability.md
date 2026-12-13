---
title: "Tsirelson’s problem as a question of satisfiability"
category: Preprints
author_sort: "Iovino Tall  Tsirelson's problem as a question of satisfiability"
contributor: "José Iovino and Franklin D. Tall"
rights: "© 2026 José Iovino and Franklin D. Tall. All rights reserved. Work in progress: please link to this page rather than posting copies."
summary: "Tsirelson’s problem asks whether two descriptions of separated quantum laboratories, by commuting operators on one Hilbert space and by tensor products of finite-dimensional spaces, predict the same correlations. The answer is negative in two ways: by the theorem of Ji, Natarajan, Vidick, Wright and Yuen, some commuting correlation lies at a positive distance from the finite-dimensional ones, and by Slofstra’s theorem, some limit of finite-dimensional correlations is not itself one. We show that the two failures are of different logical kinds. Every commuting correlation outside the closure of the finite-dimensional ones violates a single first-order condition, a linear Bell inequality valid on all finite-dimensional correlations. Every point of the closure has a realization that satisfies the entire first-order theory common to the finite-dimensional structures. For fixed numbers of settings and outcomes, this theory describes exactly the closure; together with a single axiom of the infinitary logic L_ω₁ω of real-valued structures, stating that the dimension is finite, it recovers the finite-dimensional correlations. For five settings per party with two outcomes each, the set of finite-dimensional correlations is 𝚺⁰₂-complete, even relative to its closure: on an explicit curve, the points realizable by tensor products of Hilbert spaces, of finite or of arbitrary dimension, are exactly those with rational parameter. Under computable maps, the set is also complete for the second level of the arithmetical hierarchy. Consequently, no sequence of statistical tests on memoryless devices, even adaptive ones, decides on the closure, with error probabilities tending to zero, whether a correlation is realizable in finite dimension."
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
      <p>Tsirelson’s problem asks whether two descriptions of separated quantum laboratories, by commuting operators on one Hilbert space and by tensor products of finite-dimensional spaces, predict the same correlations. The answer is negative in two ways: by the theorem of Ji, Natarajan, Vidick, Wright and Yuen, some commuting correlation lies at a positive distance from the finite-dimensional ones, and by Slofstra’s theorem, some limit of finite-dimensional correlations is not itself one. We show that the two failures are of different logical kinds. Every commuting correlation outside the closure of the finite-dimensional ones violates a single first-order condition, a linear Bell inequality valid on all finite-dimensional correlations. Every point of the closure has a realization that satisfies the entire first-order theory common to the finite-dimensional structures. For fixed numbers of settings and outcomes, this theory describes exactly the closure; together with a single axiom of the infinitary logic L<sub>ω₁ω</sub> of real-valued structures, stating that the dimension is finite, it recovers the finite-dimensional correlations. For five settings per party with two outcomes each, the set of finite-dimensional correlations is 𝚺⁰₂-complete, even relative to its closure: on an explicit curve, the points realizable by tensor products of Hilbert spaces, of finite or of arbitrary dimension, are exactly those with rational parameter. Under computable maps, the set is also complete for the second level of the arithmetical hierarchy. Consequently, no sequence of statistical tests on memoryless devices, even adaptive ones, decides on the closure, with error probabilities tending to zero, whether a correlation is realizable in finite dimension.</p>
    </div>
  </details>
  <a class="tsirelson-paper-link" href="{{ page.files.first.url | relative_url }}">Download the paper (PDF)</a>
</nav>

## Dictionary

The same distinctions in model theory, descriptive set theory, topology, computation, and experiment.

<div class="dictionary" role="region" aria-label="Dictionary table" tabindex="0" markdown="0">
<table aria-label="Dictionary across five disciplines">
<thead>
<tr><th scope="col">Model theory</th><th scope="col">Descriptive set theory</th><th scope="col">Topology</th><th scope="col">Computation</th><th scope="col">Experiment</th></tr>
</thead>
<tbody>
<tr><td>the negation φ &gt; r of a condition, where φ is built from the correlation sentences by first-order connectives; every open set is a countable union of such sets</td><td><span class="cls">\(\boldsymbol{\Sigma}^0_1\)</span></td><td>open set</td><td>\(\Sigma^0_1\): recursively enumerable; for encoded games, quantum value 1 against at most ½ (<a href="https://arxiv.org/abs/2001.04383">Ji, Natarajan, Vidick, Wright and Yuen</a>)</td><td>confirmed by an estimate with a certified error bound, such as one whose error ball lies wholly on the violating side of a Bell inequality</td></tr>
<tr><td>the correlations of the models of a first-order theory that bounds the outcomes by K and L, such as \(\overline{C_{\mathrm q}}\)</td><td><span class="cls">\(\boldsymbol{\Pi}^0_1\)</span></td><td>closed set</td><td>\(\Pi^0_1\): co-recursively enumerable; for encoded games, commuting value 1 against at most ½ (<a href="https://arxiv.org/abs/2510.07162">Lin</a>)</td><td>refuted by an estimate with a certified error bound, such as one whose error ball misses the correlations of dimension at most a fixed bound</td></tr>
<tr><td>ultraproducts and Łoś’s theorem</td><td>limits along a nonprincipal ultrafilter on ℕ</td><td>a limit of correlations of models is the correlation of a model</td><td>–</td><td>a limit of ever larger finite laboratories, such as the correlations given by <a href="https://arxiv.org/abs/1703.08618">Slofstra’s theorem</a></td></tr>
</tbody>
<tbody>
<tr><td>a countable infimum with a gap, equivalent to a countable disjunction of first-order conditions, such as Dim</td><td><span class="cls">\(\boldsymbol{\Sigma}^0_2\)</span></td><td>\(F_\sigma\); here σ-compact, one compact set for each bound on the dimension</td><td>\(\Sigma^0_2\): verifiable in the limit</td><td>some finite dimension suffices, each false bound being refutable at finite precision</td></tr>
<tr><td>a countable intersection of countable unions of negated conditions on the correlation sentences</td><td><span class="cls">\(\boldsymbol{\Pi}^0_2\)</span></td><td>\(G_\delta\)</td><td>\(\Pi^0_2\): refutable in the limit; for encoded games, quantum value exactly 1 (<a href="https://arxiv.org/abs/2110.04651">Mousavi, Nezhadi and Yuen</a>)</td><td>countably many properties, each confirmable at finite precision</td></tr>
<tr><td>both a countable union of sets as in the row of <span class="cls">\(\boldsymbol{\Pi}^0_1\)</span> and a set as in the preceding row</td><td><span class="cls">\(\boldsymbol{\Delta}^0_2\)</span></td><td>both \(F_\sigma\) and \(G_\delta\); its indicator function is a pointwise limit of continuous functions</td><td>\(\Delta^0_2\): limit computable</td><td>decided in the limit by tests, each with a predetermined finite number of rounds (<a href="https://doi.org/10.1214/aos/1176325360">Dembo and Peres</a>)</td></tr>
</tbody>
<tbody>
<tr><td>Henkin types of a countable fragment of \(L_{\omega_1\omega}\) in a countable vocabulary; omitting types (<a href="https://arxiv.org/abs/2611.02247">Aubone, Dueñez and Iovino</a>)</td><td>Polish space; Baire category, in two spaces: types, and correlations</td><td>a \(G_\delta\) subset of a compact metrizable space; inside the correlations, a Cantor set as in Hurewicz’s theorem</td><td>–</td><td>the points of a comeager subset of such a Cantor set have no finite-dimensional commuting realization</td></tr>
</tbody>
<tbody>
<tr><td>for every ε &gt; 0, some finite tensor structure has correlation within ε of p</td><td>\(p\in\overline{C_{\mathrm q}}\), a \(\boldsymbol{\Pi}^0_1\) condition</td><td>p lies in the compact set \(\overline{C_{\mathrm q}}\)</td><td>undecidable for algebraically encoded p, for some fixed numbers of settings and outcomes (<a href="https://arxiv.org/abs/2101.11087">Fu, Miller and Slofstra</a>)</td><td>the approximate form: realizable by finite laboratories to any accuracy</td></tr>
<tr><td>some finite tensor structure has correlation exactly p; the theory \(\Sigma_{p,0}\), which prescribes p and contains Dim, is satisfiable</td><td>\(p\in C_{\mathrm q}\), a \(\boldsymbol{\Sigma}^0_2\) condition, not \(\boldsymbol{\Pi}^0_2\) in general (Theorem D)</td><td>p lies in the σ-compact set \(C_{\mathrm q}\), which need not be \(G_\delta\)</td><td>\(\Sigma^0_1\) for algebraically encoded p, and not known to be decidable (<a href="https://arxiv.org/abs/2101.11087">Fu, Miller and Slofstra</a>); \(\Sigma^0_2\)-complete under computable maps for five settings with two outcomes each (Theorem E)</td><td>the exact form: realizable by finite laboratories</td></tr>
</tbody>
</table>
</div>

## Commentary on the table

The dictionary above is Table 1 of the paper, discussed in Section 5.1. We recall the notions it uses, with the places where the paper defines them, and then take its rows in turn, with the results that establish each entry; all numbers refer to the current version of the paper.

### Glossary

<div class="tsirelson-glossary" markdown="1">

*Correlations.* Alice chooses a setting \\(x\\) in a finite set \\(X\\) and obtains an outcome \\(k\\); Bob chooses \\(y\\in Y\\) and obtains \\(l\\). The *correlation* of the experiment is the array of the numbers \\(p(x,y,k,l)\\), defined as the probability of the outcomes \\(k\\) and \\(l\\) under the settings \\(x\\) and \\(y\\). With outcomes in \\([K]=\\{1,\\dots,K\\}\\) and \\([L]\\), correlations are points of the Euclidean space \\(\\mathbb R^{X\\times Y\\times[K]\\times[L]}\\) (Introduction).

*Two descriptions of separate laboratories.* In a *commuting structure*, Alice's and Bob's measurements are projections on one Hilbert space, of any dimension, and each of Alice's commutes with each of Bob's. A *finite tensor structure* is one in which the space is a tensor product \\(H_A\\otimes H_B\\) of finite-dimensional spaces and each party acts on its own factor. We write \\(C_{\\mathrm q}\\) for the correlations of finite tensor structures, \\(\\overline{C_{\\mathrm q}}\\) for its closure, \\(C_{\\mathrm{qc}}\\) for the correlations of commuting structures, and \\(C_{\\mathrm q}^{\\le d}\\) for the correlations of commuting structures on spaces of total dimension at most \\(d\\) (Introduction; Notation 4.3).

*Sentences and conditions.* Formulas take real values. They are built from inner products and norms of vectors and operators by rational multiples, sums, maxima and minima, and the quantifiers \\(\\sup_u\\) and \\(\\inf_u\\) over the unit ball; the infinitary logic \\(L_{\\omega_1\\omega}\\) admits, in addition, countable suprema and infima. A formula is *first-order* if it uses no countable suprema or infima. A *sentence* has no free variables, and a *condition* is an expression \\(\\varphi\\le r\\) or \\(\\varphi\\ge r\\), where \\(\\varphi\\) is a sentence and \\(r\\) is rational (Section 1.2).

*Correlation sentences.* For each entry there is an atomic sentence \\(c_{x,y,k,l}\\), the *correlation sentence*, whose value in a structure is the entry \\(p(x,y,k,l)\\) of its correlation (Section 1.2). A sentence built from the correlation sentences by first-order connectives is thus a continuous function of the correlation.

*Theories.* \\(T\\) is the set of first-order conditions saying that the operators are projections forming measurements and that Alice's commute with Bob's (Section 1.2). \\(U_{K,L}\\) is the first-order theory common to the finite tensor structures with outcomes in \\([K]\\) and \\([L]\\) (Introduction; Section 4.3).

*Finiteness.* The condition \\(\\mathrm{Fin}\\) says that every measurement has finitely many outcomes, and \\(\\mathrm{Dim}\\) that the space is finite-dimensional (Definitions 2.1 and 2.3; Propositions 2.2 and 2.4). Here \\(\\mathrm{Dim}\\) is \\(\\bigwedge_{m\\ge2}\\pi_m\\le0\\), a countable infimum, where the first-order sentence \\(\\pi_m\\) is positive exactly when the unit ball contains \\(m\\) vectors pairwise more than \\(\\tfrac12\\) apart. For each \\(d\\), the first-order condition \\(\\mathrm{Dim}_{\\le d}\\) says that the dimension is at most \\(d\\).

*The theories \\(\\Sigma_{p,\\varepsilon}\\).* For a probability array \\(p\\) and \\(\\varepsilon\\ge0\\), \\(\\Sigma_{p,\\varepsilon}\\) consists of \\(T\\), \\(\\mathrm{Fin}\\), \\(\\mathrm{Dim}\\), and the conditions saying that each correlation sentence is within \\(\\varepsilon\\) of the corresponding entry of \\(p\\) (Definition 3.1). Its models are finite-dimensional commuting structures whose correlations are within \\(\\varepsilon\\) of \\(p\\), so \\(\\Sigma_{p,0}\\) prescribes \\(p\\) exactly.

*Tests.* A test runs the experiment in rounds, choosing settings, and stopping with a verdict, as functions of the record so far and of its own random choices. A sequence of tests *decides a set \\(A\\) in the limit* on a closed set \\(P\\) of correlations if, at every point of \\(P\\), the probability that the \\(n\\)th test answers correctly whether the point lies in \\(A\\) tends to \\(1\\) (Definitions 5.6 and 5.7).

*Finite descriptions.* A *nonlocal game* consists of a probability distribution on pairs of settings and a rule that accepts or rejects each pair of settings with each pair of outcomes. Its *quantum value* and *commuting value* are the suprema of the probability of acceptance over finite tensor structures and over commuting structures (Introduction, footnote). An *encoded* game, or an *algebraically encoded* array, is one given by a finite description, the input of an algorithm; the lightface classes of the column on computation concern such descriptions, except in Theorem E.

</div>

### Row by row

<div class="tsirelson-rows" markdown="1">

*Open sets (\\(\\boldsymbol\\Sigma^0_1\\)).* A set of the form \\(\\varphi>r\\), with \\(\\varphi\\) built from the correlation sentences by first-order connectives, is open, and the sets of this form, already for \\(\\varphi\\) a minimum of linear functions of the entries, generate every open set by countable unions. For an observer who receives estimates of the correlation with certified error bounds, that is, balls that contain the correlation and whose radii tend to zero, an open property is confirmed once a ball lies inside it. The violation of a Bell inequality is such a property; by Theorem A, every point of \\(C_{\\mathrm{qc}}\\setminus\\overline{C_{\\mathrm q}}\\) violates a single quantum Bell inequality (Section 4.1). For encoded games, distinguishing quantum value \\(1\\) from quantum value at most \\(\\tfrac12\\) is recursively enumerable, and complete for that class, by the theorem of Ji, Natarajan, Vidick, Wright and Yuen.

*Closed sets (\\(\\boldsymbol\\Pi^0_1\\)).* For every first-order theory that contains \\(T\\) and bounds the outcomes by \\(K\\) and \\(L\\), the correlations of its models form a closed set (Remark 4.2). By Theorem C, \\(U_{K,L}\\) describes exactly \\(\\overline{C_{\\mathrm q}}\\) (Section 4.3). Each \\(C_{\\mathrm q}^{\\le d}\\) is of this kind, and a correlation is refuted as a member of \\(C_{\\mathrm q}^{\\le d}\\) once an error ball misses it (Notation 4.3 and the discussion after it). For encoded games, commuting value \\(1\\) against at most \\(\\tfrac12\\) is co-recursively enumerable, by Lin's theorem.

*Ultraproducts.* By Łoś's theorem, every first-order sentence has, in an ultraproduct of models of \\(T\\), the limit along the ultrafilter of its values in the models (Lemma 4.1). Hence a limit of correlations of models of a first-order theory is the correlation of a model, the ultraproduct (Remark 4.2). Łoś's theorem fails for countable infima: an ultraproduct of finite-dimensional structures whose dimensions grow is infinite-dimensional, so it does not satisfy \\(\\mathrm{Dim}\\) (after Remark 4.2). The correlations given by Slofstra's theorem are limits of this kind that lie outside \\(C_{\\mathrm q}\\).

*\\(F_\\sigma\\) sets (\\(\\boldsymbol\\Sigma^0_2\\)).* In a model of \\(T\\) the values \\(\\pi_m\\) are either all at least \\(\\tfrac{\\sqrt2}2-\\tfrac14\\) or eventually \\(0\\), according as the space is infinite- or finite-dimensional (proof of Proposition 2.4). Because of this gap, \\(\\mathrm{Dim}\\) is equivalent to the countable disjunction of the first-order conditions \\(\\pi_m\\le0\\), and also of the conditions \\(\\mathrm{Dim}_{\\le d}\\) (Proposition 2.4; Section 5.1). Correspondingly, \\(C_{\\mathrm q}\\) is the union of the compact sets \\(C_{\\mathrm q}^{\\le d}\\), hence \\(F_\\sigma\\) (Notation 4.3), and \\(U_{K,L}\\) together with \\(\\mathrm{Dim}\\) describes exactly \\(C_{\\mathrm q}\\) (Corollary 4.5). For the observer with certified estimates, membership in such a union is verifiable in the limit: some finite dimension suffices, and each false bound on the dimension is eventually refuted.

*\\(G_\\delta\\) sets (\\(\\boldsymbol\\Pi^0_2\\)).* A \\(G_\\delta\\) set is a countable intersection of open sets, that is, of countable unions of sets as in the first row. For encoded games, quantum value exactly \\(1\\) is complete for \\(\\Pi^0_2\\), by the theorem of Mousavi, Nezhadi and Yuen. By Theorem D, for five settings with two outcomes each, on each side, \\(C_{\\mathrm q}\\) is not \\(G_\\delta\\), not even relative to \\(\\overline{C_{\\mathrm q}}\\) (Section 5.2).

*Sets both \\(F_\\sigma\\) and \\(G_\\delta\\) (\\(\\boldsymbol\\Delta^0_2\\)).* By Baire's characterization, these are the sets whose indicator functions are pointwise limits of continuous functions. A set of correlations is decided in the limit by tests exactly when it is \\(\\boldsymbol\\Delta^0_2\\) relative to the correlations under consideration (Proposition 5.10, Section 5.4); for tests with a bounded number of rounds this is a case of the criterion of Dembo and Peres. With Theorem D, no sequence of tests decides \\(C_{\\mathrm q}\\) in the limit on \\(\\overline{C_{\\mathrm q}}\\) (Corollary 5.11).

*Baire category.* The row records two uses of Baire category. In logic, Aubone, Dueñez and Iovino showed that the Henkin types of a countable fragment of \\(L_{\\omega_1\\omega}\\) form a \\(G_\\delta\\) subset of a compact metrizable space, and that the omitting types theorem is an instance of the Baire category theorem (Section 5.1). In correlation space, \\(C_{\\mathrm q}\\) fails to be \\(G_\\delta\\) exactly when \\(\\overline{C_{\\mathrm q}}\\) contains a Cantor set \\(C\\) in which \\(C\\cap C_{\\mathrm q}\\) is countable and dense (Proposition 5.5, Hurewicz's criterion, Section 5.3); the points of \\(C\\) outside the countable set \\(C\\cap C_{\\mathrm q}\\) form a comeager subset of \\(C\\). Tests that become reliable at the points of \\(C\\cap C_{\\mathrm q}\\) accept wrongly infinitely often at the points of a comeager subset of \\(C\\setminus C_{\\mathrm q}\\) (Corollary 5.12).

*The approximate and the exact form.* The last two rows restate the two forms of Tsirelson's problem for a fixed array \\(p\\). The theory \\(\\Sigma_{p,\\varepsilon}\\) has a model for every \\(\\varepsilon>0\\) exactly when \\(p\\in\\overline{C_{\\mathrm q}}\\), and \\(\\Sigma_{p,0}\\) has a model exactly when \\(p\\in C_{\\mathrm q}\\) (Proposition 3.3; Corollary 3.4). For five settings with two outcomes each, the witness that \\(C_{\\mathrm q}\\) is not \\(G_\\delta\\) is a curve in \\(\\overline{C_{\\mathrm q}}\\) whose points lie in \\(C_{\\mathrm q}\\) exactly when the parameter is rational (Lemma 5.1, Theorem D); the same holds for tensor products of Hilbert spaces of arbitrary dimension (Corollary 5.2). For algebraically encoded arrays, membership in \\(C_{\\mathrm q}\\) is recursively enumerable (Section 5.1); Fu, Miller and Slofstra showed that membership in \\(\\overline{C_{\\mathrm q}}\\) is undecidable, and whether membership in \\(C_{\\mathrm q}\\) is decidable is open. Under computable maps, \\(C_{\\mathrm q}\\) is complete for \\(\\Sigma^0_2\\) (Theorem E and Corollary 5.3, Section 5.2).

</div>

</div>
