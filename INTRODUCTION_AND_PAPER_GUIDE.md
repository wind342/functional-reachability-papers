# What Is Machine Learning?

*From Functional Reachability to Scientific Discovery*

**Reading edition 12** · [Edition 8 on Zenodo (v3.0)](https://zenodo.org/records/25833388) · [DOI 10.5281/zenodo.25833388](https://doi.org/10.5281/zenodo.25833388)

[Paper 25 evidence v1.2.0](https://github.com/wind342/What-Is-Machine-Learning/releases/download/v1.2.0/What_Is_Machine_Learning_Evidence.zip) · [Paper 27 evidence v1.0.0](https://github.com/wind342/What-Is-Machine-Learning/releases/download/inference-v1.0.0/What_Is_Inference_Evidence.zip) · [Nine retrospective notes](NOTES.md) · [Edition history](CORRECTIONS.md) · Note index on page 8

## When does a capability appear?

A model can move closer to the right answer for thousands of updates. It gives that answer when the readout of its complete computation crosses the relevant decision boundary.

## What do the observations determine?

The architecture and the observations settle a question when at least one reachable function fits the observations and every such fit gives the same answer.

## How should we design a learning system?

Start with the required function. Give the architecture a way to realize it, construct observations that distinguish it from alternatives, and choose an optimization process that can reach and retain it.

## What explains familiar learning phenomena?

A network fits smooth noise before it fits the image. Shuffle the same noise values across pixels and the image comes first. Other interventions change representation, transfer, generalization and stability.

## How do the three factors act together?

The ordered functional operator combines the response of the architecture, the active data relations and the history of optimization to predict the next change in the learned function.

## What can a learned function reveal about its source?

A frozen network suggests interventions in fluid flow and equations for a steering mirror and a tokamak circuit. Comparisons across architectures and successive reductions separate shared relations from corrections in steel and animal calls.

## What is machine learning?

Experience rules out functions that conflict with the observations. Optimization changes the function the machine computes. A model trained to predict one symbol at a time can learn an exact rule over its entire input domain.

### [01. Unified Dynamics of Training, Learning, and Inference in Neural Networks](papers/01_Unified_Dynamics.pdf)

Training changes a persistent state. Learning reorganizes the computation that supports an answer, even while the answer holds. Inference draws on that state without rewriting it. A capability appears or disappears when the readout crosses a boundary.

PDF pages 10–30.

### [02. Algebraic Generalization through Coherent Bridges: Grokking as a Delayed Regime](papers/02_Grokking_and_Coherent_Bridges.pdf)

At training interpolation, applying a modular identity to the model's predictions recovers all 4,705 missing products. The model can still miss most of them when asked directly.

PDF pages 32–42. Author’s note on page 43.

### [03. Compatible Constraint Pools Direct Unseen Capability Formation](papers/03_Compatible_Constraint_Pools.pdf)

Neither pool alone solves any of 2,304 unseen products. Together they solve all 2,304 across five seeds. Equal exposure in separate phases solves none. In a second task, selection alone recovers the answer implied by a chain of relations.

PDF pages 44–54. Author’s note on page 55.

### [04. Low-Rank Adaptation Steers Functional Readouts Across Capability Boundaries](papers/04_LoRA_Functional_Readouts.pdf)

Across five seeds, median symbolic accuracy is 38.93% for the closest rank-two approximation to a full weight update and 98.72% for directly trained rank-two LoRA. Preserving a decision also requires tracking which rival now threatens it.

PDF pages 57–66.

### [05. Continual Learning by Append-Only Capability Paths](papers/05_Append_Only_Capability_Paths.pdf)

On two symbolic tasks, training one end leaves some targets unsolved. Training both ends solves every target in five of six runs. With routing fixed, adding new paths preserves the outputs of frozen paths.

PDF pages 67–77. Author’s note on page 78.

### [06. Functional Reachability Systems: Architecture Supplies the Family, Data Determine the Function](papers/06_Functional_Reachability_Systems.pdf)

Start with the function to be realized. Design paths that can express it and construct data that rule out shortcuts. Pairing the same story with different required words raises instruction switching from 1.30% to 99.48% at 600 updates.

PDF pages 80–102. Author’s note on page 103.

### [07. Which Distinctions Contract in Neural Collapse?](papers/07_Neural_Collapse.pdf)

Every input stays in training. Each has a class and a subtype. Once both are learned, switching which label remains active reverses which distinction contracts in all 40 comparisons. With classification still exact, imposed pairwise relations can even spell TLI.

PDF pages 105–115.

### [08. Active Training Constraints Determine Superposition Geometry](papers/08_Superposition_Geometry.pdf)

Four sets of constraints give one 15-parameter network four incompatible geometries. In a larger example, a two-dimensional bottleneck draws a cat. Change only the input-output relations and the cat becomes a fish.

PDF pages 116–120.

### [09. Shared Training Relations Direct Adversarial Transfer Across Architectures](papers/09_Adversarial_Transfer.pdf)

On digits both models classify correctly, 88.61% of successful checkerboard attacks transfer across architectures trained on the same weak cue. None transfer when the target learns to ignore or reverse the cue.

PDF pages 121–125.

### [10. Dark Knowledge Operates Through Explicit Relational Constraints](papers/10_Dark_Knowledge.pdf)

Which part of a teacher's probability distribution matters? On WikiText-103, discrete score gaps recover about 88% of the gain from soft targets in matching the teacher's ranking. Assign the same gaps to the wrong words and the gain disappears.

PDF pages 126–130.

### [11. Flatness and the Direction of Generalization](papers/11_Flatness_and_Generalization.pdf)

Two networks fit 4,704 equations each. One answers all 2,350 unseen questions correctly. The flatter one answers 48. Its equations admit 96 distinct rank-one completions.

PDF pages 131–135.

### [12. Active Training Constraints Determine Linear Mode Connectivity](papers/12_Linear_Mode_Connectivity.pdf)

Two models can solve the same task while assigning equivalent roles to different coordinates. Their average then performs poorly. Naming the outputs consistently during training lowers the barrier, as does aligning the anonymous assignments afterwards.

PDF pages 136–140.

### [13. Double Descent Is Not a Capacity-Only Curve](papers/13_Double_Descent.pdf)

Across the same eleven widths, noisy point targets produce an interior error peak in both architectures. One noisy anchor and 191 clean differences remove it. Even with the data fixed, the peak moves as training proceeds.

PDF pages 141–145.

### [14. Excursion and Residence under the Deadly Triad](papers/14_The_Deadly_Triad.pdf)

With all three ingredients present and a step size of 0.5, differentiating through both ends of the Bellman relation raises the number of runs meeting the final-window criterion from 2 of 10 to 10 of 10.

PDF pages 146–151.

### [15. Spatial Constraint Organization Determines Deep-Image-Prior Acquisition Order](papers/15_Deep_Image_Prior.pdf)

Smooth noise appears before the clean image in all 20 runs. Shuffle the same noise values across pixels and the image appears first in all 20. Both components survive to the end.

PDF pages 152–156. Author’s note on page 157.

### [16. Architecture, Data, and Optimization Factorize Spectral Acquisition Dynamics](papers/16_Spectral_Dynamics.pdf)

The architecture's response changes during training. With the target, optimizer and initial weights fixed, changing one basis scale reverses frequency order in five paired runs. Across a wider sweep, the initial response tracks the trend but misses individual outcomes.

PDF pages 159–163.

### [17. Architecture, Data, and Optimization Factorize Deep-Image-Prior Acquisition Dynamics](papers/17_Image_Prior_Dynamics.pdf)

Stage I reuses the 60 runs of Paper 15. In 80 new runs, 75 acquire both components. Only 50 retain both throughout the final window. After identical first updates, 40 of 40 runs with Adam's first-moment history retain both, compared with 10 of 40 without it.

PDF pages 164–170. Author’s note on page 171.

### [18. Architecture, Active Relations, and Optimization Factorize Temporal-Difference Stability](papers/18_Temporal_Difference_Stability.pdf)

At the same state, changing which endpoints contribute to the gradient changes the update even with rewards, transitions and residuals fixed. Detaching the successor can increase the replay-weighted squared Bellman error to first order.

PDF pages 172–178. Author’s note on page 179.

### [19. The Ordered Functional Operator: Architecture, Active Constraints, and Optimization Form One Learning System](papers/19_The_Ordered_Functional_Operator.pdf)

One local equation predicts residual changes in 160 interventions. It gives a period of 5.19517 updates in advance for the 20 oscillatory runs and specifies how to reverse or suppress a change on an unseen target.

PDF pages 181–189. Author’s note on page 190.

### [20. Neural Networks as Intermediate Mathematical Representations for Scientific Discovery](papers/20_Neural_Representations_for_Scientific_Discovery.pdf)

A frozen network selects phase shifts that delay enstrophy turnover in all 12 pairs tested in a separate flow solver. For a steering mirror, an equation extracted from the network runs on voltage alone. Its displacement error is 3.98% across nine measured drives.

PDF pages 192–203.

### [21. From neural representations to an explicit circuit correction for central solenoid current return in MAST](papers/21_MAST_Central_Solenoid.pdf)

A network trained on 6,207 discharges yields a three-term circuit balance. Rapid current returns expose where it fails. A second extraction revises the drive term while retaining the effective inductance and resistance.

PDF pages 204–214.

### [22. Extracting a common relation between stiffness loss and plastic drift from two neural architectures for cyclically loaded steel](papers/22_Stiffness_Loss_and_Plastic_Drift.pdf)

A quadratic fit links stiffness loss to plastic drift in a scalar model. Holding the exponent at two and fitting Reach2 gives a coefficient of 0.004324, close to the original 0.004514. Both fits overestimate drift at the two lowest stress levels.

PDF pages 216–225.

### [23. Recursive functional extraction reveals a hierarchy of constitutive relations in cyclic plasticity](papers/23_Recursive_Extraction_in_Cyclic_Plasticity.pdf)

Successive equations for S355 steel retain the location of the stiffness transition after load reversal. Differences between the equations reveal what is lost in predicting late changes in cyclic stress.

PDF pages 226–243.

### [24. Recursive functional extraction of acoustic relations in Egyptian fruit bat vocalizations](papers/24_Egyptian_Fruit_Bat_Acoustics.pdf)

Four equations preserve a spectral direction that distinguishes interaction settings. On equal-length voiced prefixes, recipient AUC is 0.5916 for the full equation and 0.4970 for the smallest. Their difference reveals a nonlinear coupling.

PDF pages 244–252.

### [25. What Is Machine Learning?](papers/25_What_Is_Machine_Learning.pdf)

Six observations force opposite answers in two architectures and leave both answers possible in a third. In a separate task, Reach2 and a Transformer learn the same rule across all 65,536 inputs. Reversing a hidden interaction switches the first answer on every input in four matched models.

PDF pages 254–270. Author’s note on page 271.

### [27. What Is Inference?](papers/27_What_Is_Inference.pdf)

Training shapes the function used at inference. Context supplies a missing distinction. A chain of thought composes simpler calls. Three models agree on all 2,304 answers yet require incompatible drafts.

PDF pages 272–282.
