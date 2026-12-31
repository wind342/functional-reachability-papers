# Functional Reachability

**Mian Wang** · Architecture, Constraints, and Optimization

[**Read the complete collection**](Functional_Reachability_25_Papers.pdf) · 25 papers · 10 parts · 259 pages

Which observations determine a new answer before training begins? How does a machine acquire the ability to give that answer? What can the resulting function tell us about the system that produced the observations?

## Where to start

- [Paper 25](papers/25_What_Is_Machine_Learning.pdf) · When observations force an answer, when training selects it and how two architectures learn the same rule
- [Paper 06](papers/06_Functional_Reachability_Systems.pdf) · Designing the architecture, data and optimization process together
- [Paper 19](papers/19_The_Ordered_Functional_Operator.pdf) · Predicting how a learned function changes during training
- [Paper 20](papers/20_Neural_Representations_for_Scientific_Discovery.pdf) · Using a learned function to study a physical system
- [Paper 23](papers/23_Recursive_Extraction_in_Cyclic_Plasticity.pdf) · Extracting progressively smaller equations from a model of steel

## Papers in reading order

### I. A Coordinate System for Learning

| No. | Individual PDF | Book pages |
|---:|---|---:|
| 01 | [Unified Dynamics of Training, Learning, and Inference in Neural Networks](papers/01_Unified_Dynamics.pdf) | 9–29 |

### II. Data Determine the Function

| No. | Individual PDF | Book pages |
|---:|---|---:|
| 02 | [Algebraic Generalization through Coherent Bridges: Grokking as a Delayed Regime](papers/02_Grokking_and_Coherent_Bridges.pdf) | 31–41 |
| 03 | [Compatible Constraint Pools Direct Unseen Capability Formation](papers/03_Compatible_Constraint_Pools.pdf) | 42–52 |

### III. Functional Boundaries and Complete Paths

| No. | Individual PDF | Book pages |
|---:|---|---:|
| 04 | [Low-Rank Adaptation Steers Functional Readouts Across Capability Boundaries](papers/04_LoRA_Functional_Readouts.pdf) | 54–63 |
| 05 | [Continual Learning by Append-Only Capability Paths](papers/05_Append_Only_Capability_Paths.pdf) | 64–75 |

### IV. Functional Reachability Systems

| No. | Individual PDF | Book pages |
|---:|---|---:|
| 06 | [Functional Reachability Systems: Architecture Supplies the Family, Data Determine the Function](papers/06_Functional_Reachability_Systems.pdf) | 77–99 |

### V. Causal Interventions

| No. | Individual PDF | Book pages |
|---:|---|---:|
| 07 | [Which Distinctions Contract in Neural Collapse?](papers/07_Neural_Collapse.pdf) | 101–111 |
| 08 | [Active Training Constraints Determine Superposition Geometry](papers/08_Superposition_Geometry.pdf) | 112–116 |
| 09 | [Shared Training Relations Direct Adversarial Transfer Across Architectures](papers/09_Adversarial_Transfer.pdf) | 117–121 |
| 10 | [Dark Knowledge Operates Through Explicit Relational Constraints](papers/10_Dark_Knowledge.pdf) | 122–126 |
| 11 | [Flatness and the Direction of Generalization](papers/11_Flatness_and_Generalization.pdf) | 127–131 |
| 12 | [Active Training Constraints Determine Linear Mode Connectivity](papers/12_Linear_Mode_Connectivity.pdf) | 132–136 |
| 13 | [Double Descent Is Not a Capacity-Only Curve](papers/13_Double_Descent.pdf) | 137–141 |
| 14 | [The Deadly Triad Does Not Determine Divergence](papers/14_The_Deadly_Triad.pdf) | 142–147 |
| 15 | [Spatial Constraint Organization Determines Deep-Image-Prior Acquisition Order](papers/15_Deep_Image_Prior.pdf) | 148–152 |

### VI. From Static Roles to Dynamic Paths

| No. | Individual PDF | Book pages |
|---:|---|---:|
| 16 | [Architecture, Data, and Optimization Factorize Spectral Acquisition Dynamics](papers/16_Spectral_Dynamics.pdf) | 154–158 |
| 17 | [Architecture, Data, and Optimization Factorize Deep-Image-Prior Acquisition Dynamics](papers/17_Image_Prior_Dynamics.pdf) | 159–165 |
| 18 | [Architecture, Active Relations, and Optimization Factorize Temporal-Difference Stability](papers/18_Temporal_Difference_Stability.pdf) | 166–172 |

### VII. The Ordered Functional Operator

| No. | Individual PDF | Book pages |
|---:|---|---:|
| 19 | [The Ordered Functional Operator: Architecture, Active Constraints, and Optimization Form One Learning System](papers/19_The_Ordered_Functional_Operator.pdf) | 174–182 |

### VIII. From Learning to Discovery

| No. | Individual PDF | Book pages |
|---:|---|---:|
| 20 | [Neural Networks as Intermediate Mathematical Representations for Scientific Discovery](papers/20_Neural_Representations_for_Scientific_Discovery.pdf) | 184–195 |
| 21 | [From neural representations to an explicit circuit correction for central solenoid current return in MAST](papers/21_MAST_Central_Solenoid.pdf) | 196–206 |

### IX. Relations Across Representations

| No. | Individual PDF | Book pages |
|---:|---|---:|
| 22 | [Extracting a common relation between stiffness loss and plastic drift from two neural architectures for cyclically loaded steel](papers/22_Stiffness_Loss_and_Plastic_Drift.pdf) | 208–217 |
| 23 | [Recursive functional extraction reveals a hierarchy of constitutive relations in cyclic plasticity](papers/23_Recursive_Extraction_in_Cyclic_Plasticity.pdf) | 218–235 |
| 24 | [Recursive functional extraction of acoustic relations in Egyptian fruit bat vocalizations](papers/24_Egyptian_Fruit_Bat_Acoustics.pdf) | 236–244 |

### X. What Is Machine Learning?

| No. | Individual PDF | Book pages |
|---:|---|---:|
| 25 | [What Is Machine Learning?](papers/25_What_Is_Machine_Learning.pdf) | 246–259 |

## Reading edition 6

[Corrections and replay instructions](CORRECTIONS.md) · Papers 4, 5, 6, 17, 23 and 24. The page ranges and experimental results are unchanged.

[Paper 25](papers/25_What_Is_Machine_Learning.pdf) distinguishes answers forced by observations from answers repeatedly selected by training. Figure 4 shows all eleven functions that fit the same six observations across two architectures. All nine sign functions answer 0 and both binary PFH functions answer 1. Reach2 can give either answer. All sixteen fits gave 1.

Figure 5 compares attention across three initializations. In Figure 6, Reach2 and a Transformer trained on language B yield the same sixteen equations. The comparison covers all 65,536 inputs.

[Paper 25 code and data](https://github.com/wind342/What-Is-Machine-Learning) · [CPU replay guide](https://github.com/wind342/What-Is-Machine-Learning/blob/paper/evidence/README.md)

These are author manuscripts. Some early papers retain their original anonymous bylines. The public reading copies omit correspondence addresses and submission banners. Page ranges refer to the combined PDF. Select a part on the cover or a title in the guide to jump to it.

The [earlier Zenodo archive](https://doi.org/10.5281/zenodo.25332622) covers Papers 1–19. This edition adds Papers 20–25. [File checksums](SHA256SUMS.txt) cover the combined PDF and all 25 individual PDFs.
