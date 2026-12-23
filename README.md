# Anatomy-Guided Segmentation and Interpretable Decision Support for Circle of Willis Abnormality Differentiation in TOF-MRA

**Yuan Ze University · CS531 Data Science · Individual Final Project**  
石俊傑 · 23 December 2026

A left–right label error can change which artery serves as the reference for a diameter measurement. This project investigates whether anatomical correction improves vessel segmentation and whether diameter profiles can distinguish focal narrowing, diffuse narrowing and simulated vessel absence.

## Reviewing the notebook

Open [Final_cleaned.ipynb](Final_cleaned.ipynb) in JupyterLab and read the saved outputs. No dataset or GPU is needed for review. The 398 cells document development, troubleshooting and evaluation. Earlier training logs include failed attempts and recovery steps.

> **Do not use Run All.** STEP 12.21 can terminate a training process. STEP 13.23 has `CONFIRM_DELETE = True` and can delete local backup directories. Skip both cells. Other cells modify the local nnU-Net checkout or launch training.

For a quick review, search for the following headings in the notebook.

| Search term | What to inspect |
| --- | --- |
| `STEP 20.01` | Final segmentation metrics for 40 external scans, combined and by site |
| `STEP 18.06C` | Comparison of raw predictions, laterality correction and post-processing |
| `C8.2: evaluate` | Reference-mask validation. See the `C53_Focal_Diffuse` row in the following output cell |
| `STEP 25.06D/E` | External synthetic image evaluation. See the `Union_final` row in the output of `full_evaluation` |
| `STEP 26.01` | Final audit. The next cell verifies the 590-mask split and checks for donor overlap |

## Main findings

### Segmentation on 40 external scans

The two-stage nnU-Net used 125 TopCoW training scans. A binary model identified vessel voxels, and a five-fold multiclass ensemble assigned anatomical labels. Anatomy-guided laterality correction (AGLC V3) used spatial and graph evidence to check left–right assignments.

| Processing stage | Mean multiclass Dice ↑ | HD95 (mm) ↓ | Diameter MAE (mm) ↓ |
| --- | ---: | ---: | ---: |
| Raw predictions | 0.5842 | 16.07 | 0.2570 |
| After AGLC V3 | 0.7783 | 11.69 | 0.2018 |
| After AGLC V3 and topology-aware post-processing | **0.7944** | **9.34** | **0.1452** |

### Classification on synthetic variants

The rules use vessel presence and diameter measurements along the centerline. The four synthetic classes are normal, stenosis, hypoplasia and aplasia. Cases with insufficient evidence can remain unresolved.

| Experiment | Evaluation set | Correct | Accuracy |
| --- | --- | ---: | ---: |
| Morphology rules on reference masks | 19 donors × 10 variants | 184 / 190 | 96.84% |
| Complete pipeline on external images | 35 donors × 6 variants | 149 / 210 | 70.95% |

Each external donor contributed one control, two focal reductions, two diffuse reductions and one simulated removal. Both reduction patterns used 40% and 60% target levels. The pipeline made 9 incorrect decisions and left 52 cases unresolved. It issued a definite label for 158 of 210 cases (75.24% coverage) and recognized 16 of 35 simulated removals.

The original evaluation designated `Union_corroborated` as primary. The final report selected **`Union_final`** after comparing methods on the same 35 donors. When a residual vessel remains after a failed or incomplete measurement, this rule can resolve an uncertain case as aplasia if the residual lies at least 10 mm from its anatomical anchor or has at most 50% binary support. The rule uses the final anatomical mask for both checks and requires no confirmation from the earlier multiclass mask.

The two experiments used different donors and severity levels, so the accuracy gap cannot be attributed to segmentation alone. Variants from one donor share anatomy. These results describe a synthetic benchmark and do not establish clinical diagnostic accuracy.

## Reproducing individual stages

The recorded Windows environment used Python 3.14.6, PyTorch 2.11.0+cu128 and an NVIDIA GeForce RTX 4070 SUPER. The notebook references local data, checkpoints, generated scripts and timestamped experiment folders. A full rerun requires those inputs and a compatible environment.

- **Setup and Steps 03–13** cover data preparation, cbDice integration, training and checkpoint checks. Use a separate source checkout and review `WORK_DIR`, `REPO` and the nnU-Net paths before executing setup cells.
- **Steps 14–20** cover external inference, label orientation, AGLC and post-processing. Restore the corresponding checkpoints and external scan manifest before inference.
- **Steps 21–24** document exploratory screening, retrieval and anatomical experiments. The final classification results come from STEP 25.
- **Steps 25–26** cover synthetic generation, classification and verification. Match `ROOT`, `SOURCE`, `INF`, `PP` and `SRC` to the relevant run directories and retain the source integrity checks.

### Upstream code

- [NIC-VICOROB · TopCoW 2024 segmentation baseline](https://github.com/NIC-VICOROB/CoW-multiclass-segmentation-TopCoW24/tree/e47cc66e9211d3dab8400ffac599c3523d0f08d9)
- [Pengcheng Shi et al. · cbDice loss implementation](https://github.com/PengchengShi1220/cbDice/tree/a970c1d4e2fed9725b14a7556cc45979892dcce7/loss)
