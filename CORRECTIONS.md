# Reading edition 6

The paper numbers, page ranges and reported measurements are unchanged. This revision clarifies three manuscripts and updates three accompanying evidence packages. The archive fingerprints below identify the separate evidence files. This reading repository contains the papers, not the underlying research archives.

## Manuscripts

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
