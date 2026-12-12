# NEC-027 — Inevitability Semantics
## Working Translation, Part 07

**Source version:** 0.3.80  
**Source blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117  
**Translation status:** Partial working translation; not approved for release  
**Translated material:** Sections 3.5.18–3.5.21  
**Mathematical review:** Theorems 3.5.18–3.5.19 have scoped checks against primary literature. Sections 3.5.20–3.5.21 remain under review pending the concrete reduction in Theorem 3.5.23.

### 3.5.18. Signed increments and preservation of non-negativity: connection with vector addition systems

Consider a class separate from those in Theorems 3.5.14–3.5.17. Let \(Q\) be finite, \(x\in\mathbb N^d\), and let every rule \(e=(q,v,q')\) have a fixed vector \(v\in\mathbb Z^d\). A rule is enabled at configuration \((q,x)\) if and only if \(x+v\in\mathbb N^d\); the resulting configuration is \((q',x+v)\). No additional coordinate tests are present in this model.

This model is a vector addition system with states (VASS); a VAS without control states is a special case. The Parikh-theorem argument from Theorem 3.5.14 does not directly apply: the language of admissible rule sequences is not, in general, merely the path language of a finite automaton, because whether the next rule is enabled depends on the accumulated counter vector.

**Exact dimensional boundary.** Two models must be distinguished; they must not be grouped under the undifferentiated phrase “VAS/VASS”:

- For VASS with finite control, reachability sets are effectively semilinear in dimensions at most two; a VASS with a non-semilinear reachability set already exists in dimension three.
- For VAS without finite control, the classical Hopcroft–Pansiot result establishes effective semilinearity through dimension five and gives a non-semilinear example in dimension six.

Thus, the “five/six” boundary applies to VAS, not to general VASS. For the finite-control model considered here, the correct boundary for the general positive statement is “two/three”.

**Exact VASS equivalence.** For a rule with fixed thresholds \(x_i\ge c_i\) and increment \(v_i\in\mathbb Z\), its enabling condition consists of two requirements: \(x_i\ge c_i\) and \(x_i+v_i\ge0\). For each coordinate, set

\[
a_i=\max(c_i,-v_i,0),\qquad b_i=a_i+v_i.
\]

Then \(a_i,b_i\in\mathbb N\), and the rule is enabled exactly when \(x\ge a\), mapping \(x\) to \(x-a+b=x+v\). This is a standard VASS transition with input vector \(a\) and output vector \(b\). Conversely, every VASS transition with input vector \(a\) and output vector \(b\) is expressed by the fixed test \(x\ge a\) and increment \(v=b-a\). Therefore, finite-control systems with fixed thresholds and signed increments have exactly the expressive power of VASS.

Even if a strictly positive threshold is required in every coordinate, VASS can be reproduced by the shift \(y=x+\mathbf1\) and tests \(y_i\ge1\): the condition \(y+v\ge\mathbf1\) is equivalent to \(x+v\ge\mathbf0\). Thus, forbidding zero thresholds does not change this equivalence and does not restore general semilinearity.

Known VASS results give the exact dimensional boundary for the general class: reachability sets are effectively semilinear in dimensions at most two; a non-semilinear example exists in dimension three.

**Exact qualification.** Decidability of the general VASS reachability problem is not the same as semilinearity of its reachability set. Non-semilinearity does not imply that the set is non-computable or that point membership is undecidable. To transfer a result to \(E_r\), the reduction conditions in Theorem 3.5.11 and Corollaries 3.5.12–3.5.13 and the outcome function \(Out_K^s\) must be checked separately.

Theorem 3.5.18 establishes a negative boundary for universal effective-semilinearity claims: for finite-control signed-increment systems, it already occurs in dimension three. This does not mean that every three-dimensional system is non-semilinear, nor does it exclude positive subclasses or individual instances with semilinear reachability sets.

### 3.5.19. Threshold tests and zero tests: separating the operations

Suppose a finite set of rules uses fixed tests \(x_i\ge c\), where \(c\in\mathbb N\) is a specification constant. Each such local condition is Presburger-definable. However, Presburger-definability of an individual transition relation does not imply Presburger-definability of its transitive closure or reachability set. Therefore, no general positive result follows from the syntactic form of the local conditions alone.

The following must be distinguished:

1. **Positive threshold** \(x_i\ge c\) with fixed \(c>0\). It checks for a minimum available reserve and is not, by itself, a zero test.
2. **Zero test** \(x_i=0\), equivalent to \(\neg(x_i\ge1)\). It checks the absence of a resource and is a substantially stronger control primitive.
3. **Range test** \(a\le x_i\le b\) and negation of a positive threshold. These may include an exact zero test and must be classified by the actual available predicates, not by the label “threshold”.

Two independent unbounded counters with increment, decrement when positive, and exact zero-test operations can simulate a two-counter Minsky machine. Therefore, in the full class of such programs, reachability of a halting configuration is undecidable. Consequently, there can be no effective universal procedure that, for every instance, constructs an equivalent Presburger formula for its reachability set and thereby decides membership.

This negative statement applies to a class with the ability to perform two independent zero tests and sufficient finite control. It does not automatically transfer to one zero test, one counter, bounded counters, or narrower syntactic fragments.

**Clarification following Theorem 3.5.22 and Theorem 3.5.18.** For fixed thresholds with signed increments and no zero tests, the class is exactly reducible to VASS: the threshold and non-negativity-preservation condition combine into a finite input reserve for each transition. Therefore, effective semilinearity is guaranteed in dimensions at most two, while a non-semilinear example already exists in dimension three. The open questions concern narrower structural subclasses within VASS, not these general dimensional boundaries.

### 3.5.20. Transferring negative results to E_r

A negative result about reachability is not, by itself, a negative result about \(E_r\). A correct reduction requires constructing an NEC system from an instance of the machine and effectively defining the outcome so that:

- the set of maximal histories is non-empty;
- reaching the target outcome occurs if and only if the original machine reaches its halting configuration, or an additional construction is used to turn reachability into inevitability;
- finite dead ends, infinite histories, and the semantics of \(\bot\) are handled exactly as in Definition 3.5.2;
- the construction of \(Out_K^s\) is total and effective;
- a hypothetical procedure for \(E_r\) would genuinely yield a decision procedure for the original problem.

Theorem 3.5.23 below gives an explicit reduction from a non-semilinear VASS reachability set to a non-semilinear, and therefore non-Presburger-definable, set \(E_r\). This reduction does not transfer undecidability of membership: VASS reachability is decidable, so membership in the constructed \(E_r\) remains decidable. Non-semilinearity must not be replaced by a claim of non-computability or undecidable membership.

### 3.5.21. Summary boundary of the investigated classes

| Transition structure | Status of reachability set | Status of E_r |
|---|---|---|
| Fixed nonnegative increments, unconditional rules | Effectively semilinear | By Theorem 3.5.11 and Corollaries 3.5.12–3.5.13 under their assumptions |
| Same increments with finite modular guards | Effectively semilinear | By Theorem 3.5.11 and Corollaries 3.5.12–3.5.13 under their assumptions |
| Same increments with fixed coordinate resets to constants | Effectively semilinear | By Theorem 3.5.11 and Corollaries 3.5.12–3.5.13 under their assumptions |
| VAS without finite control, signed increments | Effectively semilinear through dimension 5; a non-semilinear example exists in dimension 6 | Transfer requires a separate proof |
| VASS with finite control, signed increments | Effectively semilinear through dimension 2; a non-semilinear example exists in dimension 3 | Presburger-definable through dimension 2; the general claim is refuted in dimension 3 by Theorem 3.5.23 |
| Fixed positive thresholds \(x_i\ge c\) with fixed nonnegative increments | Effectively semilinear (Theorem 3.5.22) | By Theorem 3.5.11 and Corollaries 3.5.12–3.5.13 under their assumptions |
| Fixed thresholds with signed increments, without zero tests | Exactly equivalent to VASS: effectively semilinear through dimension 2; semilinearity is not guaranteed in dimension 3 | Presburger-definable through dimension 2; the general claim is refuted in dimension 3 by Theorem 3.5.23 |
| Flat finite-control systems with fixed thresholds and signed increments | Effectively Presburger-definable in every finite dimension | Effectively Presburger-definable under Theorem 3.5.11 and Corollaries 3.5.12–3.5.13 |
| Two independent zero tests with counter increments/decrements | Reachability is undecidable in the general class | Negative transfer to E_r requires an explicit reduction |
| Variable thresholds, coordinate comparisons, resets to other coordinates | Not classified by this section | Open |

**Review qualification.** This table is a summary of claims whose supporting results are not all reviewed yet. In particular, the VASS-to-\(E_r\) reduction in Theorem 3.5.23, the flat-system result in Theorem 3.5.24, and the fixed-threshold result in Theorem 3.5.22 remain separate review obligations. Corollary 3.5.13 now uses relative Presburger-definability in S. Whenever a specialized state space is Presburger-definable, the relative and ambient notions coincide by the equivalence proved in source version 0.3.80. The finite-control and counter-system applications summarized above therefore retain their ordinary ambient Presburger conclusions under their stated state-space definitions.

## External references checked

1. J. Leroux and G. Sutre. “Reachability in Two-Dimensional Vector Addition Systems with States: One Test Is for Free.” CONCUR 2020, LIPIcs 171, Article 37. DOI: 10.4230/LIPIcs.CONCUR.2020.37. The introduction explicitly distinguishes semilinearity for 2-VASS from non-semilinearity in general for 3-VASS, and records undecidability for VASS with zero tests on both counters.
2. J. E. Hopcroft and J.-J. Pansiot. “On the Reachability Problem for 5-Dimensional Vector Addition Systems.” Theoretical Computer Science 8(2), 1979, pp. 135–159. DOI: 10.1016/0304-3975(79)90041-0. The result establishes effective semilinearity through dimension five and a non-semilinear example in dimension six.
3. M. L. Minsky. *Computation: Finite and Infinite Machines*. Prentice-Hall, 1967. Two-counter machine undecidability reference.

## Translation record

- Sections 3.5.18–3.5.21 translated from source version 0.3.77.
- The VAS/VASS dimensional distinction and two-counter zero-test undecidability were checked against primary literature.
- Sections 3.5.20–3.5.21 remain provisional pending review of the explicit reduction in Theorem 3.5.23 and the related positive results.
- The corrected relative formulation of Corollary 3.5.13 and the corrected proof status of Theorem 3.5.17 are explicitly reflected above.
- Independent translation review: pending.
- This file is not approved for release.
