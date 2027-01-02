# Author’s retrospective notes

[Annotated collection](Functional_Reachability_25_Papers.pdf) · Index on page 8

## 02 · Four answers to one multiplication

[Algebraic Generalization through Coherent Bridges: Grokking as a Delayed Regime](papers/02_Grokking_and_Coherent_Bridges.pdf) · Note on page 43

At the first perfect fit, three networks answered 1 × 5 with 34, 60 and 8. The bridge calculation already gave 5 in all three cases. By update 30,000 the networks gave 5 themselves.

| Width 64 | Training | Unseen | 1 × 5 | 2 × 63 |
|---|---|---|---|---|
| Seed 101 | 4,704 / 4,704 | 1,826 / 4,705 | 34 | 29 |
| Seed 202 | 4,704 / 4,704 | 2,265 / 4,705 | 60 | 84 |
| Seed 303 | 4,704 / 4,704 | 1,899 / 4,705 | 8 | 88 |
| Final, each seed | 4,704 / 4,704 | 4,705 / 4,705 | 5 | 29 |

I returned to the multiplication records with the test in Paper 25. For each unseen input, did two states that answered every training question correctly ever disagree? Among 183 recorded evaluations, 159 met the training condition. At least 3,561 of 4,705 unseen inputs (75.69%) admitted different answers.

The distinction lies in the calculation. Within a rank-one table, three observed products fix the fourth by Eq. (5). At the first perfect fit, combining network predictions over 64 paths recovered all 4,705 products. A direct query used a different computation.

The training examples stayed fixed. The network moved between solutions that agreed on those examples and differed elsewhere. All three runs eventually realized the complete multiplication table modulo 97.

[Bridge readout, Table 6](papers/02_Grokking_and_Coherent_Bridges.pdf) (Paper 2, p. 10) · [Rank-one completion](papers/11_Flatness_and_Generalization.pdf) (Paper 11, p. 2) · [Determined answers](papers/25_What_Is_Machine_Learning.pdf) (Paper 25, p. 2)

## 03 · What survived the second phase?

[Compatible Constraint Pools Direct Unseen Capability Formation](papers/03_Compatible_Constraint_Pools.pdf) · Note on page 55

I wrote that “Compatibility determines the solution.” Compatibility gives us at least one solution. To settle a particular question, every compatible solution must give it the same answer.

| Schedule | Pool A | Pool B | Unseen |
|---|---|---|---|
| Joint | 100% | 100% | 100% |
| A then B | 30.27–31.25% | 100% | 0% |
| B then A | 100% | 10.19–31.25% | 0% |

The most revealing columns of Table 3 are the two training columns. At update 60,000, every sequential run had learned the second pool and lost much of the first. The joint runs answered both pools and all 2,304 unseen questions correctly.

Both schedules supplied the same number of examples from each pool. Only joint training kept both pools available for correction throughout the run. Comparing the endpoints therefore tells us how the schedule affected retention.

To ask whether both pools together force the unseen answers, we would have to compare functions that still satisfy both. The sequential endpoints fail that test before we ask a single unseen question.

[Schedule audit, Table 3](papers/03_Compatible_Constraint_Pools.pdf) (Paper 3, p. 9) · [Order of updates](papers/19_The_Ordered_Functional_Operator.pdf) (Paper 19, p. 5) · [Compatible functions](papers/25_What_Is_Machine_Learning.pdf) (Paper 25, p. 2)

## 05 · A successful run establishes existence

[Continual Learning by Append-Only Capability Paths](papers/05_Append_Only_Capability_Paths.pdf) · Note on page 78

A single trained path that satisfies every target margin exhibits a solution. A failed search records where training stopped. These two results answer different questions about the architecture.

| Adaptation on T3 and T4 | Updates | Runs meeting all margins |
|---|---|---|
| Input or output alone | 5,000 | 0 / 12 |
| Input and output together | 5,000 | 5 / 6 |

In the five successful runs we can point to parameters that realize the required functions. For the twelve one-sided runs we know that at least one margin remained negative. To establish impossibility we would need a restriction shared by every allowed choice of parameters.

One such argument is available when a frozen computation maps two inputs to the same state. Any output map that sees only this state must give them the same answer. A target that separates them is unreachable by that route.

Preservation has a separate explanation. Once a completed path and its routing are fixed, adding a sibling leaves every computation on the old path intact.

[Function classes](papers/05_Append_Only_Capability_Paths.pdf) (Paper 5, p. 2) · [Joint adaptation](papers/05_Append_Only_Capability_Paths.pdf) (Paper 5, p. 4) · [Enumerated alternatives](papers/25_What_Is_Machine_Learning.pdf) (Paper 25, p. 6)

## 06 · When does a unique answer count as correct?

[Functional Reachability Systems: Architecture Supplies the Family, Data Determine the Function](papers/06_Functional_Reachability_Systems.pdf) · Note on page 103

Equation (6) names the desired answer in advance. Paper 25 first asks whether all compatible functions agree, then checks their answer against the target. The difference is visible in a single four-bit query.

| Family in Paper 25 | Compatible fits | Answers at 1010 |
|---|---|---|
| Binary sign network | 9 functions | All 0 |
| Binary PFH cell | 2 functions | All 1 |
| Continuous Reach2 | 1,024 functions | 512 of each |

The six observations are identical. Suppose the required answer at 1010 is 0. The first two families each settle the question. Only the first settles it correctly. In the third, sixteen training runs all answered 1 even though both answers were available.

I use “data determine the function” here in the context of a specified task and a chosen family. Data exclude incompatible functions. They determine the entire decision function when the survivors agree on every input in the stated domain.

Table 8 separates these questions in the design experiment. The model met all 7,316 requirements seen in training. On new entity bindings it produced 42 of 256 complete answers correctly.

[Target condition, Eq. (6)](papers/06_Functional_Reachability_Systems.pdf) (Paper 6, p. 2) · [Specification, Table 8](papers/06_Functional_Reachability_Systems.pdf) (Paper 6, p. 13) · [The four-bit query](papers/25_What_Is_Machine_Learning.pdf) (Paper 25, p. 6)

## 15 · The order in which an image appears

[Spatial Constraint Organization Determines Deep-Image-Prior Acquisition Order](papers/15_Deep_Image_Prior.pdf) · Note on page 157

The target image was present in full from the first update. The clean image and the noise entered the same loss together. What changed was which component the network reproduced first.

| Corruption | First component acquired | Runs |
|---|---|---|
| Smooth field | Noise | 20 / 20 |
| Same values, shuffled | Clean image | 20 / 20 |
| White noise | Clean image | 20 / 20 |

The strongest comparison uses the first two rows. The clean array, noise values and pixel weights were the same. Changing where the noise values fell reversed the order of acquisition across both architectures. Both components eventually appeared in every run.

The paired experiment identifies what the rearrangement changed under these training conditions. Paper 16 approached the same question from the other side. With the sampled target and optimizer fixed, changing the basis scale reversed which frequency arrived first in five paired runs.

The target specifies what a perfect reconstruction must contain. The path to that reconstruction tells us which part appears first.

[Acquisition order](papers/15_Deep_Image_Prior.pdf) (Paper 15, p. 3) · [Basis scale](papers/16_Spectral_Dynamics.pdf) (Paper 16, p. 2) · [Optimizer history](papers/17_Image_Prior_Dynamics.pdf) (Paper 17, p. 4)

## 17 · A first crossing and a lasting fit

[Architecture, Data, and Optimization Factorize Deep-Image-Prior Acquisition Dynamics](papers/17_Image_Prior_Dynamics.pdf) · Note on page 171

In Paper 15 I asked which component appeared first. Here the more revealing comparison begins after both components have appeared. How long does the model keep them?

| Adam after the first step | Acquired both | Retained both |
|---|---|---|
| With first-moment history | 40 / 40 | 40 / 40 |
| Without that history | 35 / 40 | 10 / 40 |

Within each pair the first gradient and parameter displacement were identical. Of the 35 runs without first-moment history that acquired both components, 25 failed to retain both throughout the final evaluation window.

The phrase “exposed first” on page 5 refers to the first measured threshold crossing. Both components contributed to the loss at every update. The 35 pairs in which both arms reached the target permit a comparison of arrival times. All 40 pairs contribute to the retention comparison.

Paper 19 carries optimizer memory alongside the current residual. This lets us ask how a change in memory alters the next update while the current parameters remain fixed.

[Paired outcomes](papers/17_Image_Prior_Dynamics.pdf) (Paper 17, p. 4) · [Final window](papers/17_Image_Prior_Dynamics.pdf) (Paper 17, p. 5) · [Memory at fixed parameters](papers/19_The_Ordered_Functional_Operator.pdf) (Paper 19, p. 3)

## 18 · One residual, two corrections

[Architecture, Active Relations, and Optimization Factorize Temporal-Difference Stability](papers/18_Temporal_Difference_Stability.pdf) · Note on page 179

Both rules compute the same Bellman residual at a common state. The difference enters when the learner uses that residual to change the parameters. One rule holds the successor value fixed during differentiation. The other differentiates through it.

| Successor in the derivative | 64 states | 128 states |
|---|---|---|
| Held fixed | 2 / 10 resident | 24 / 100 excursions |
| Included | 10 / 10 resident | 0 / 100 excursions |

The columns report separate experiments. The 64-state comparison uses a constant step of 0.5. The 128-state comparison pools the registered rates, architectures and momentum settings. In that second experiment, including the successor also reduced first arrivals from 30 to 10 in 100 runs.

Paper 19 gives the two operations different symbols. B constructs the forward residual. C specifies which endpoints enter the correction. Holding B fixed while changing C preserves the measured error at the shared state and changes the next step.

This is where the earlier phrase “active data” needs precision. The recorded transitions supply the observations. The rule for differentiating a relation determines how those observations act on the parameters.

[Endpoint gradients](papers/14_The_Deadly_Triad.pdf) (Paper 14, p. 3) · [Local operators](papers/18_Temporal_Difference_Stability.pdf) (Paper 18, p. 2) · [Forward and active relations](papers/19_The_Ordered_Functional_Operator.pdf) (Paper 19, p. 2)

## 19 · From a local response to a finite change

[The Ordered Functional Operator: Architecture, Active Constraints, and Optimization Form One Learning System](papers/19_The_Ordered_Functional_Operator.pdf) · Note on page 190

The ordered product in Eq. (1) propagates the linearized system. A one-parameter example shows exactly what the local calculation leaves for the next order.

| Output for a step from 1 to 0.8 | Calculation | Value |
|---|---|---|
| Initial slope | 1 + 2 × (-0.2) | 0.60 |
| Mean slope on the segment | 1 + 1.8 × (-0.2) | 0.64 |
| Direct evaluation | 0.8 × 0.8 | 0.64 |

Take the output to be the square of the parameter, with target zero, unit weights and no momentum. At parameter 1 the residual is 1 and the derivative is 2. A step size of 0.1 gives a parameter change of -0.2. The missing 0.04 is the square of that change.

Paper 1 measures the difference between the two endpoint outputs. Here the initial Jacobian predicts the leading term before the move. Paper 20 integrates derivatives along a specified segment, which recovers the finite difference in this example.

For a sequence of steps, Eq. (25) composes the full updates in parameters and memory. Equation (10) follows the residual and memory locally. The distinction matters whenever the response changes along the step.

[Endpoint response](papers/01_Unified_Dynamics.pdf) (Paper 1, p. 6) · [Local update, Eq. (10)](papers/19_The_Ordered_Functional_Operator.pdf) (Paper 19, p. 2) · [Segment integral](papers/20_Neural_Representations_for_Scientific_Discovery.pdf) (Paper 20, p. 2)

## 25 · What the machine finally computes

[What Is Machine Learning?](papers/25_What_Is_Machine_Learning.pdf) · Note on page 271

I began with a change in a single answer. The last experiment lets us ask a stronger question. Can we write down the decision function of a trained machine on every possible input?

| Training examples | Updates | Reach2 | Transformer |
|---|---|---|---|
| 4,096 | 5,000 | 6 / 6 | 0 / 6 |
| 16,384 | 5,000 | 6 / 6 | 2 / 6 |
| 16,384 | 15,000 | 6 / 6 | 2 / 6 |

Each entry counts runs that generated all sixteen symbols correctly on every one of 65,536 inputs. We tested two rules and three starts per architecture. The last row continues the runs in the second row.

For language B, the 4,096 examples already fixed the rule among affine maps. Two Transformers that fitted those examples disagreed on 70 unseen prompts. The same distinction appeared in Paper 2 between the rank-one product table and the answers the network gave directly.

The two architectures learned the same sixteen equations. For the first answer in B, I held the prompt fixed and reversed the interaction of bits 1 and 11 at one hidden position. At an early site no answer changed. At a later site every answer changed in all four models.

[The multiplication table](papers/02_Grokking_and_Coherent_Bridges.pdf) (Paper 2, p. 10) · [Recovered equations](papers/25_What_Is_Machine_Learning.pdf) (Paper 25, p. 11) · [Internal test, Table 3](papers/25_What_Is_Machine_Learning.pdf) (Paper 25, p. 13)
