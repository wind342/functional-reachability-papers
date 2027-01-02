# Author’s annotated edition 12

[Paper 25](papers/25_What_Is_Machine_Learning.pdf) opens with subtraction in the space of realizable functions. [Paper 27](papers/27_What_Is_Inference.pdf) joins Part X and develops three consequences for inference. The first 24 papers and the page numbers of all earlier papers are unchanged. [Paper 25 evidence](https://github.com/wind342/What-Is-Machine-Learning/releases/download/v1.2.0/What_Is_Machine_Learning_Evidence.zip) and [Paper 27 evidence](https://github.com/wind342/What-Is-Machine-Learning/releases/download/inference-v1.0.0/What_Is_Inference_Evidence.zip) remain independent of these revisions.

## Author’s annotated edition 11

[Paper 25](papers/25_What_Is_Machine_Learning.pdf) adds references for WikiText-103, Adam, AdamW and integrated gradients. The Methods identify PyTorch, NumPy and Hugging Face Tokenizers. All experimental results and [evidence v1.2.0](https://github.com/wind342/What-Is-Machine-Learning/releases/download/v1.2.0/What_Is_Machine_Learning_Evidence.zip) remain unchanged. Papers 1–24 are byte-identical to edition 10.

## Author’s annotated edition 10

[Paper 25](papers/25_What_Is_Machine_Learning.pdf) adds path integration and hidden-state interventions to the full-domain test of the learned equations. [Evidence v1.2.0](https://github.com/wind342/What-Is-Machine-Learning/releases/download/v1.2.0/What_Is_Machine_Learning_Evidence.zip) includes the replay code, intervention records and frozen next-token checkpoints. Papers 1–24 are byte-identical to edition 9. Paper 25 occupies pages 254–270 and its note follows on page 271.

## Author’s annotated edition 9

[Paper 25](papers/25_What_Is_Machine_Learning.pdf) adds an exact function count, a uniform-read construction for both table orders and the WikiText-103 history interventions in Reach3. It distinguishes dynamic selection from caching. [Evidence v1.1.0](https://github.com/wind342/What-Is-Machine-Learning/releases/download/v1.1.0/What_Is_Machine_Learning_Evidence.zip) includes the added checks. Papers 1–24 are byte-identical to edition 8. Paper 25 occupies pages 254–268 and its note follows on page 269.

## Author’s annotated edition 8

Nine [retrospective notes](NOTES.md) follow the papers they discuss. The index on page 8 links to all nine. The other changes below apply to the individual reading copies as well.

- **Paper 19, pages 1 and 6.** Equation (1) orders the linearized factors for a fixed forward relation and target. Equation (25) composes finite updates on parameters and optimizer memory.
- **Paper 25, page 2.** Agreement among compatible functions determines an answer. Paper 6 also asks whether that answer equals the target.

The remaining 23 individual PDFs are byte-identical to edition 7. All evidence packages are unchanged.

## New analysis of Paper 2

The note compares the direct predictions stored at all 159 evaluations with perfect training accuracy. An unseen input counts once if any two of those evaluations disagree. The count is 3,561 of 4,705. This comparison was made for the annotated edition.

To reproduce the count, run `python -B tools/check_p02_decisions.py PATH_TO_ZIP` in the research workspace with `grokking_coherent_bridges_full_evidence_v5.zip`. The comparison uses archived evaluations and requires no retraining.

## Reading edition 7

The measurements and evidence packages carry over from edition 6. Page numbers in the guide follow the revised typesetting.

- **1–3.** Paper 1 distinguishes overall accuracy from the joint criterion. Paper 2 names the modular identity used in the bridge readout. In Paper 3 the 16 length-one endpoints are supervised. The archived zero for `endpoint_pairs_in_training` applies to the longer chains.
- **4–6.** Paper 4 distinguishes matrix approximation from performance at a given rank. Paper 5 reports which solutions training found and specifies how old routes are preserved. Paper 6 separates the reachable family, the compatible set and the trajectory. The 7,316 registered requirements and the new questions have separate scores.
- **7–13.** The revised comparisons specify what changes in the geometry, transfer and distillation experiments. Paper 9 gives the denominator for transfer. Paper 10 identifies the histogram preserved by the permutation. The guide specifies the rank-one family in Paper 11.
- **14–19.** Paper 14 reports excursions and residence within the observation window. Papers 15 and 17 describe the residual correlation after shuffling. Paper 16 distinguishes reversals from timing shifts. Paper 18 specifies the local linearization and replay weights. In Paper 19, Proposition 1 gives the forward implication and specifies what one trajectory identifies.
- **20–25.** Paper 20 traces the flow calculation back to the wave intervention. The guide to Paper 22 describes the fixed exponent in the second fit. Paper 24 compares equation widths at equal voiced lengths. Papers 11, 21, 22, 23 and 25 retain their individual PDFs.

## Earlier corrections retained from edition 6

- [Paper 4, abstract](papers/04_LoRA_Functional_Readouts.pdf). The reported 38.93% for rank-two truncation and 98.72% for direct LoRA are medians over five seeds.
- [Paper 6, Section 2.1](papers/06_Functional_Reachability_Systems.pdf). The prototype in Fig. 1B used 3,917 trainable parameters and three fixed-operation calls. The density sweep in Fig. 2A used 6,989 and six. The serial prototype finished ahead in three of three paired runs and reached full capability in one. The abstract's 10/10 applies to the elementwise separator. The dense separator in Fig. 1C reached 9/10.
- [Paper 17, introduction and reference 5](papers/17_Image_Prior_Dynamics.pdf). Stage I reuses all 60 runs from [Paper 15](papers/15_Deep_Image_Prior.pdf). Stage II contributes 80 additional runs.

## Replaying the corrected evidence

Run these commands from the corresponding extracted directory with Python and assertions enabled.

- **Paper 5, reviewer and full v6.** Run `python verify_evidence_release.py` followed by `python 04_REPRODUCE/append_only_capability_paths/validate_reported_results.py`. The second check now reads eight existing records from their locations under `03_EVIDENCE_BY_EXPERIMENT`. The obsolete path caused a file lookup error in v5.
- **Paper 23, S355 v2.** Run `python replay.py` with NumPy. The saved weights and the separate transfer equation now regenerate both LP9 curves from time, strain and material descriptors. The 193-record fit excludes records 59 and 341. Mean absolute errors on those records are 14.53 and 18.27 MPa. Use `python replay.py --full --fit` with SciPy to include profile exchanges and transition refits.
- **Paper 24, acoustic relations v2.** Run `python -B verify.py` with NumPy. The package brings together the four equations, split assignments, context matrices, scores, cross-caller comparisons and correction tables. Of 91,080 annotated interactions, 90,980 supplied a usable target. The replay begins with derived records and does not require the audio archive.

## Evidence archive SHA-256 digests

```text
2c203af0a63adbef8287d0a53af931ebcc95d3fdfd42ab4fa22cdb5b49ef03e5  append_only_capability_paths_full_evidence_v6.zip
ca9daceb2e4c6113bdab9a9fa971f6c33c9bfcccfff01e5caef3de4cc8ddfb77  append_only_capability_paths_reviewer_evidence_v6.zip
9f82c2112a91821c922f88a52c4d8bcb06baff4cd0a6bb83e99a02937264e3ea  Bat_Acoustic_Relations_v2.zip
b0bff018d9bef3214a3f9202555cfa1901d14bf7bee3e95c2dbe687776675c5b  S355_Recursive_Extraction.zip
```
