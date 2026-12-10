---
title: "Tsirelson’s problem as a question of satisfiability"
category: Preprints
author_sort: "Aubone Iovino Tall  Tsirelson's problem as a question of satisfiability"
contributor: "Olivia Aubone, José Iovino and Franklin D. Tall"
rights: "© 2026 Olivia Aubone, José Iovino and Franklin D. Tall. All rights reserved. Work in progress: please link to this page rather than posting copies."
summary: "Tsirelson’s problem asks whether two descriptions of separated quantum laboratories, by commuting operators on one Hilbert space and by tensor products of finite-dimensional spaces, predict the same correlations. The answer is negative in two ways: by the theorem of Ji, Natarajan, Vidick, Wright and Yuen, some commuting correlation lies at a positive distance from the set of finite-dimensional ones, and by Slofstra’s theorem, some limit of finite-dimensional correlations is not itself one. We show that these two failures are of different logical kinds. The first is detected by a single first-order condition, a quantum Bell inequality, i.e., a linear inequality in the entries of the correlation that every finite tensor structure satisfies and that this correlation violates. The second is not detected by first-order conditions: for fixed numbers of settings and outcomes, the first-order conditions common to the finite-dimensional structures with these numbers describe exactly the closure of their correlations, and a single axiom of the infinitary logic L_ω₁ω of real-valued structures, stating that the dimension is finite, recovers the finite-dimensional correlations exactly. Descriptive set theory makes the distinction sharp. For five settings with two outcomes each, on each side, the set of finite-dimensional correlations is 𝚺⁰₂-complete, even relative to its closure, and on an explicit curve of limits of finite-dimensional correlations, the points with a realization by tensor products of Hilbert spaces, of finite or of arbitrary dimension, are exactly those with rational parameter. Hence no sequence of statistical tests on memoryless devices, even tests that choose their settings and when to stop adaptively, decides in the limit, with error probabilities tending to zero, whether a point in the closure of the finite-dimensional correlations is realizable in finite dimension, or by tensor products of Hilbert spaces of any dimension."
files:
  - text: "Tsirelson’s problem as a question of satisfiability"
    url: /assets/notes/tsirelson_satisfiability.pdf
    label: PDF
tags: [quantum foundations, logic, topology]
files_first: true
---

Tsirelson’s problem asks whether two descriptions of separated quantum laboratories, by commuting operators on one Hilbert space and by tensor products of finite-dimensional spaces, predict the same correlations. The answer is negative in two ways: by the theorem of Ji, Natarajan, Vidick, Wright and Yuen, some commuting correlation lies at a positive distance from the set of finite-dimensional ones, and by Slofstra’s theorem, some limit of finite-dimensional correlations is not itself one. We show that these two failures are of different logical kinds. The first is detected by a single first-order condition, a quantum Bell inequality, i.e., a linear inequality in the entries of the correlation that every finite tensor structure satisfies and that this correlation violates. The second is not detected by first-order conditions: for fixed numbers of settings and outcomes, the first-order conditions common to the finite-dimensional structures with these numbers describe exactly the closure of their correlations, and a single axiom of the infinitary logic L<sub>ω₁ω</sub> of real-valued structures, stating that the dimension is finite, recovers the finite-dimensional correlations exactly. Descriptive set theory makes the distinction sharp. For five settings with two outcomes each, on each side, the set of finite-dimensional correlations is 𝚺⁰₂-complete, even relative to its closure, and on an explicit curve of limits of finite-dimensional correlations, the points with a realization by tensor products of Hilbert spaces, of finite or of arbitrary dimension, are exactly those with rational parameter. Hence no sequence of statistical tests on memoryless devices, even tests that choose their settings and when to stop adaptively, decides in the limit, with error probabilities tending to zero, whether a point in the closure of the finite-dimensional correlations is realizable in finite dimension, or by tensor products of Hilbert spaces of any dimension.

## Dictionary

Tsirelson’s problem is studied in quantum information, in operator algebras, in computer science, in model theory and in set-theoretic topology, and each community has its own language for the same phenomena. The table below is a dictionary between these languages, limited to the correspondences used in the paper. The dictionary and the arguments behind it are explained in Section 5.1 of the paper.

<div class="dictionary" markdown="0">
<table>
<thead>
<tr><th scope="col">Model theory</th><th scope="col">Descriptive set theory</th><th scope="col">Topology</th><th scope="col">Computation</th><th scope="col">Experiment</th></tr>
</thead>
<tbody>
<tr><td>the negation φ &gt; r of a condition on the correlation sentences; every open set is a countable union of such sets</td><td><span class="cls">𝚺⁰₁</span></td><td>open set</td><td>Σ⁰₁: recursively enumerable; for encoded games, value 1 against at most ½ (Ji, Natarajan, Vidick, Wright and Yuen)</td><td>confirmed by an estimate with a certified error bound, such as a violated Bell inequality</td></tr>
<tr><td>for fixed numbers of outcomes, the correlations of the models of a first-order theory, such as C̄<sub>q</sub></td><td><span class="cls">𝚷⁰₁</span></td><td>closed set</td><td>Π⁰₁: co-recursively enumerable; for encoded games, commuting value 1 against at most ½ (Lin)</td><td>refuted by an estimate with a certified error bound, such as one whose error ball misses the correlations of dimension at most a fixed bound</td></tr>
<tr><td>ultraproducts and Łoś’s theorem</td><td>limits along a nonprincipal ultrafilter on ℕ</td><td>a limit of correlations of models is the correlation of a model</td><td>–</td><td>a limit of ever larger finite laboratories, such as the correlations given by Slofstra’s theorem</td></tr>
</tbody>
<tbody>
<tr><td>a countable disjunction of first-order conditions with a gap, such as Dim</td><td><span class="cls">𝚺⁰₂</span></td><td>F<sub>σ</sub>; here σ-compact, one compact set for each bound on the dimension</td><td>Σ⁰₂: verifiable in the limit</td><td>some finite dimension suffices, each fixed bound being refutable at finite precision</td></tr>
<tr><td>a countable intersection of countable unions of negated conditions on the correlation sentences</td><td><span class="cls">𝚷⁰₂</span></td><td>G<sub>δ</sub></td><td>Π⁰₂: refutable in the limit; for encoded games, quantum value exactly 1 (Mousavi, Nezhadi and Yuen)</td><td>countably many properties, each confirmable at finite precision</td></tr>
<tr><td>describable in both of the two preceding forms</td><td><span class="cls">𝚫⁰₂</span></td><td>both F<sub>σ</sub> and G<sub>δ</sub>; its indicator function is a pointwise limit of continuous functions</td><td>Δ⁰₂: limit computable</td><td>decided in the limit by tests, each with a predetermined finite number of rounds (Dembo and Peres)</td></tr>
</tbody>
<tbody>
<tr><td>Henkin types of a countable fragment of L<sub>ω₁ω</sub> in a countable vocabulary; omitting types (Aubone, Dueñez and Iovino)</td><td>Polish space; Baire category, used here in two spaces: types, and correlations</td><td>a G<sub>δ</sub> subset of a compact metrizable space; inside the correlations, a Cantor set as in Hurewicz’s theorem</td><td>–</td><td>typical points of such a Cantor set have no finite-dimensional commuting realization</td></tr>
</tbody>
<tbody>
<tr><td>for every ε &gt; 0, some finite tensor structure has correlation within ε of p</td><td>p ∈ C̄<sub>q</sub>, a 𝚷⁰₁ condition</td><td>p lies in the compact set C̄<sub>q</sub></td><td>undecidable for algebraically encoded p (Fu, Miller and Slofstra)</td><td>the approximate form: realizable by finite laboratories to any accuracy</td></tr>
<tr><td>some finite tensor structure has correlation exactly p; a theory with Dim is satisfiable</td><td>p ∈ C<sub>q</sub>, a 𝚺⁰₂ condition, not 𝚷⁰₂ in general (Theorem D)</td><td>p lies in the σ-compact set C<sub>q</sub>, which need not be G<sub>δ</sub></td><td>Σ⁰₁ for algebraically encoded p, and not known to be decidable (Fu, Miller and Slofstra)</td><td>the exact form: realizable by finite laboratories</td></tr>
</tbody>
</table>
</div>

## Glossary

The paper draws on quantum information, model theory and descriptive set theory. This glossary gives the working meaning of the terms a reader from one of these fields may not know. The precise definitions are in the paper.

<div class="glossary" markdown="1">

### Experiments and quantum theory

**Setting and outcome.** In each round of a Bell experiment, Alice chooses one of finitely many measurements (her *setting* x) and records its *outcome* k; Bob does the same with setting y and outcome l.

**Correlation.** The array p(x, y, k, l) of probabilities of the outcomes k and l given the settings x and y. For fixed numbers of settings and outcomes it is a point of a Euclidean space, and all topological statements in the paper refer to that space.

**State, projection, measurement.** A state is a unit vector ψ of a Hilbert space. A measurement with outcomes 1, 2, … is a family of orthogonal projections P₁, P₂, … whose sum is the identity; outcome k has probability ⟨Pₖψ, ψ⟩.

**Commuting structure.** A Hilbert space with a state and with measurements for Alice and for Bob such that each of Alice's projections commutes with each of Bob's. This is the commuting-operator description of separated laboratories; the space may be infinite-dimensional. Its correlations form the set C<sub>qc</sub>.

**Finite tensor structure.** A commuting structure in which the space is a tensor product H<sub>A</sub> ⊗ H<sub>B</sub> of finite-dimensional spaces, Alice's operators act on H<sub>A</sub> and Bob's on H<sub>B</sub>. Its correlations form the set C<sub>q</sub>; the closure of C<sub>q</sub> is written C̄<sub>q</sub>.

**C<sub>qs</sub>.** The correlations of tensor products H<sub>A</sub> ⊗ H<sub>B</sub> of Hilbert spaces of arbitrary dimension. It lies between C<sub>q</sub> and C̄<sub>q</sub>.

**Tsirelson's problem.** Whether the commuting and the tensor-product descriptions give the same correlations. The *approximate form* asks whether C<sub>qc</sub> equals C̄<sub>q</sub>; the *exact form* asks whether every correlation in C̄<sub>q</sub> lies in C<sub>q</sub>.

**Quantum Bell inequality (Tsirelson inequality).** A linear inequality in the entries of the correlation that holds for every finite tensor structure and fails for some other correlation.

**Synchronous correlation.** A correlation for which Alice and Bob, given the same setting, never obtain different outcomes.

**Strong operator topology.** Operators Tₙ converge to T in this topology when Tₙu → Tu for every vector u (pointwise convergence); convergence in the operator norm asks that ‖Tₙ − T‖ → 0 (uniform convergence on the unit ball). The two agree in finite dimension.

**Faithful normalized trace.** On a von Neumann algebra (a *-algebra of operators on a Hilbert space that contains the identity and is closed in the strong operator topology), a linear functional τ with τ(I) = 1, τ(ab) = τ(ba) and τ(a*a) > 0 whenever a ≠ 0.

### Tests

**Test.** A procedure that runs the experiment in rounds, choosing settings (possibly depending on earlier outcomes and on coin flips of its own), and then accepts or rejects. Its *acceptance probability* is a function of the correlation. A test may use a fixed number of rounds or choose adaptively when to stop.

**Rounds.** The paper assumes that in each round, given what happened before, the outcomes have the probabilities given by one fixed correlation, the same in every round.

**Decided in the limit.** A sequence of tests decides a set A of correlations in the limit if, at every correlation p under consideration, the probability that the nth test answers correctly whether p is in A tends to 1.

**Hoeffding's inequality.** If an event has the same probability in each of N independent trials, the frequency of its occurrence differs from that probability by at least δ with probability at most 2exp(−2Nδ²).

### Model theory

**Real-valued logic.** Keisler's logic, in which formulas take real values instead of true or false. A *condition* has the form φ ≤ r, for a formula φ and a real number r. Formulas are built from the basic quantities (inner products, norms, values of operators) by rational multiples, sums, maxima, and the quantifiers sup and inf over the unit ball.

**Structure and standard structure.** A structure interprets the symbols of the vocabulary. In a standard structure the domain is the closed unit ball of a Hilbert space and the symbols are interpreted by a state and by operators.

**First-order condition, theory, model.** A first-order condition uses finitely many connectives and quantifiers. A theory is a set of conditions; a model of a theory is a structure satisfying all of them; a theory is satisfiable if it has a model.

**L<sub>ω₁ω</sub>.** The extension that also allows countable infima and suprema of formulas. A countable infimum can say "some member of this sequence of conditions holds".

**Dim<sub>&lt;∞</sub>.** The single L<sub>ω₁ω</sub> condition, a countable infimum of first-order packing sentences, saying that the Hilbert space is finite-dimensional, with no bound fixed in advance. Dim<sub>≤d</sub> says that the dimension is at most d.

**Fin and Norm.** Fin says that each measurement has only finitely many outcomes with nonzero projection; Norm says only that the projections of each measurement sum to the identity in the strong operator topology. They differ in the order of a supremum over vectors and a countable infimum.

**Common first-order theory.** The set of all first-order conditions true in every finite tensor structure with given outcome sets (written U<sub>K,L</sub> in the paper).

**Uniform consequence of Dim.** A first-order condition true in every model of the basic axioms satisfying Dim<sub>d</sub>, for every d.

**Ultrafilter limit and ultraproduct.** For a nonprincipal ultrafilter U on the natural numbers, every bounded sequence of reals has a unique U-limit. The ultraproduct of a sequence of structures is formed from bounded sequences of vectors, identified when their distance has U-limit 0. *Łoś's theorem*: the value of a first-order sentence in the ultraproduct is the U-limit of its values in the structures. It fails for countable infima, such as Dim.

### Descriptive set theory and topology

**F<sub>σ</sub> and G<sub>δ</sub>.** A countable union of closed sets, and a countable intersection of open sets. In the boldface notation of descriptive set theory these are 𝚺⁰₂ and 𝚷⁰₂.

**𝚺⁰₂-complete.** A set is 𝚺⁰₂-complete if it is F<sub>σ</sub> and every F<sub>σ</sub> subset of the Cantor space is its preimage under some continuous map (a *Wadge reduction*). Such a set is not G<sub>δ</sub>.

**Baire class 1.** A function is of Baire class 1 if it is a pointwise limit of continuous functions. The indicator of a set is of Baire class 1 exactly when the set is both F<sub>σ</sub> and G<sub>δ</sub> (in a compact metric space).

**Cantor set and comeager.** A Cantor set is a homeomorphic copy of the space of infinite binary sequences. A subset is comeager if it contains a countable intersection of dense open sets; by the Baire category theorem such a set is dense, and in a Cantor set it is uncountable.

</div>
