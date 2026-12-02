# Post Hoc Analyses

This directory contains the complementary analyses performed during the systematic literature review on lifecycle support for ML-enabled EDA and HW/SW co-design.

The analyses assess the robustness of the original lifecycle classification, document the availability of public study artifacts, characterize reported evaluation protocols, support a consistent Facet-1 taxonomy, and examine the temporal distribution of documented lifecycle capabilities.

The selected corpus and the original reconciled Facet-2 classification remain unchanged. The post hoc results are supplementary to the full-text extraction and inter-coder reliability artifacts in [`../03-data-extraction/`](../03-data-extraction/) and [`../04-reliability/`](../04-reliability/).

## Scope and unit of analysis

- Final selected corpus: **26 studies**.
- Empirical/technical studies: **22**, included in the Facet-2 analyses.
- Framing/survey studies: **4** (`P012`, `P031`, `P078`, `P111`), retained for contextual synthesis and excluded from implementation-level lifecycle counts.
- Facet-2 lifecycle capabilities: **10**, with 220 reconciled study-capability judgments.
- Publication years represented in the temporal analysis: **2020–2026**.

The first three CSVs contain one row per empirical/technical study. The Facet-1 CSV contains one row per selected study, including framing studies. The temporal CSV contains one row per publication year. Fully empty trailing CSV rows are not observations and must be excluded from all counts.

## Files

| File | Records | Description |
|---|---:|---|
| [`01_ts_rs_sensitivity_study_level.csv`](01_ts_rs_sensitivity_study_level.csv) | 22 | Comparison between original domain-adapted and proposed strict-MLOps classifications for training/selection (TS) and registry/serving (RS). |
| [`02_artifact_availability_study_level.csv`](02_artifact_availability_study_level.csv) | 22 | Public code/frameworks, data/benchmarks/logs, model checkpoints, supporting links, and observable evidence of operational practices. |
| [`03_evaluation_protocol_study_level.csv`](03_evaluation_protocol_study_level.csv) | 22 | Evaluation-protocol categories, split descriptions and ratios, external contexts, and evidence of random splitting or group/context separation. |
| [`facet1_study_level.csv`](facet1_study_level.csv) | 26 | Original study-level Facet-1 entries and normalized machine-readable codes for abstraction, design domain, ML role and ML family. |
| [`temporal_coverage_by_year.csv`](temporal_coverage_by_year.csv) | 7 | Annual descriptive statistics derived from the final reconciled Facet-2 matrix. |

## 1. Strict-MLOps sensitivity analysis

The original domain-adapted classification accounts for the relationship between the ML lifecycle and the EDA/HW/SW design lifecycle. The sensitivity analysis examines two capabilities under a more restrictive interpretation:

- **TS — Training/selection:** Explicit coverage requires documented training, fine-tuning, comparison, or selection of an ML model or learned policy. Selecting hardware/software configurations alone is insufficient for Explicit TS.
- **RS — Registry/serving:** Explicit coverage requires deployment or reuse of a learned model as an executable inference component. The generation or deployment of a hardware/design artifact alone is insufficient for Explicit RS.

The analysis retains the ordinal `Absent` / `Partial` / `Explicit` scale defined in [`../04-reliability/README.md`](../04-reliability/README.md). Only TS and RS are re-evaluated in this sensitivity analysis. The original codes remain the source of the main Facet-2 results.

### Coding fields

| Field | Description |
|---|---|
| `TS_domain_adapted`, `RS_domain_adapted` | Original reconciled classifications for TS and RS. |
| `TS_strict_proposed`, `RS_strict_proposed` | Alternative classifications under the strict interpretation. |
| `TS_changed`, `RS_changed` | `true` when the strict code differs from the original code; otherwise `false`. |

### Summary results

| Capability / interpretation | Absent | Partial | Explicit |
|---|---:|---:|---:|
| TS — Domain-adapted | 2 | 2 | 18 |
| TS — Strict | 4 | 2 | 16 |
| RS — Domain-adapted | 8 | 4 | 10 |
| RS — Strict | 11 | 5 | 6 |

The TS classification changes for `P064` and `P068` (Explicit to Absent). The RS classification changes for `P032` (Explicit to Partial), `P046`, `P064`, and `SB13` (Explicit to Absent).

Validation/testing (VT) is not re-coded in this analysis. The stricter interpretation reduces the Explicit counts for TS and RS without changing the original reconciled matrix. The strict codes should not be used to recompute the original inter-coder agreement statistics or the original lifecycle-coverage figure.

## 2. Public-artifact availability and operational evidence

The artifact audit records publicly identifiable study-specific implementations/frameworks, data/benchmarks/experimental logs, and trained-model checkpoints. It also documents observable evidence of release/version tags, continuous integration (CI), dataset versioning, and MLflow or other experiment-tracking practices.

### Coding fields

| Field | Description |
|---|---|
| `code_or_framework_public` | Public implementation or framework identified. |
| `data_benchmark_or_logs_public` | Public study-specific data, benchmarks, or experimental logs identified. |
| `trained_model_checkpoint_public` | Public trained-model checkpoint identified. |
| `repo_or_primary_artifact_url`, `data_or_benchmark_url`, `model_checkpoint_url` | Recorded locations of the corresponding artifacts. |
| `source_paper_link` | Source artifact link associated with the paper, when recorded. |
| `release_or_version_tag_evidence`, `ci_pipeline_evidence` | Explicit evidence of release/version tags or CI pipelines. |
| `release_or_version_tag_url`, `ci_pipeline_url` | Supporting evidence links, when recorded. |
| `dataset_versioning_evidence` | Explicit evidence of dataset versioning. |
| `mlflow_or_experiment_tracking_evidence` | Explicit evidence of MLflow or other experiment-tracking practices. |

Artifact-availability fields use `Yes` and `Not identified`. Operational-evidence fields use `Yes` and `Not established`. A blank URL means that no corresponding link was recorded in the dataset.

### Summary results

| Public artifact | Yes | Not identified | Total |
|---|---:|---:|---:|
| Code/framework | 8 | 14 | 22 |
| Data/benchmark/logs | 5 | 17 | 22 |
| Trained-model checkpoint | 2 | 20 | 22 |

Among the eight studies with identified public implementations/frameworks, one (`P001`) has recorded evidence of both release/version tags and CI support. Explicit dataset versioning and experiment tracking were not established in the recorded audit. The operational-evidence fields are also provided for the complete 22-study corpus; `Not established` for a study without a public implementation does not imply a negative repository inspection.

The artifact categories are not mutually exclusive. Counts refer to studies rather than the number of repositories, datasets, or checkpoints. Public availability does not establish an open-source license, completeness, executability, reproducibility, or ongoing maintenance. External links may change over time, and the CSV records the evidence identified during the revision rather than a continuously updated audit.

## 3. Evaluation-protocol analysis

This analysis documents the reported evaluation protocol as a post hoc sub-attribute of validation/testing (VT). It distinguishes sample-level evaluation, external-context evaluation, combinations of these approaches, insufficient reporting, and cases where a conventional train/test split does not apply.

### Coding fields

| Field | Description |
|---|---|
| `evaluation_task` | Description of the evaluation task associated with the study. |
| `evaluation_protocol_proposed` | Study-level post hoc evaluation-protocol category. |
| `sample_split_description` | Reported sample-level split or other relevant evaluation description. |
| `reported_split_ratio` | Reported partition ratio or cross-validation configuration, when recorded. |
| `external_context_or_heldout_group` | Reported external benchmark, design, function, platform, workload, or other relevant context. |
| `random_split_explicit` | `yes` if random splitting is explicitly reported; `not_reported` otherwise. |
| `has_explicit_group_or_context_separation` | `yes` if explicit group or context separation is established; `not_established` otherwise. |

### Protocol categories and results

| CSV category | Interpretation | Studies |
|---|---|---:|
| `sample_level_predefined` | Sample-level or predefined evaluation partition; the exact ratio or randomization procedure may not be reported. | 3 |
| `group_aware_external` | Evaluation in a distinct group or external context. | 1 |
| `mixed` | Sample-level evaluation combined with evaluation in an additional design or workload context. | 3 |
| `NR` | Insufficient reporting to determine the evaluation protocol. | 7 |
| `NA` | A conventional train/test split is not applicable to the reported task. | 8 |
| **Total** | | **22** |

Explicit random splitting is recorded for two studies (`P093`, `P095`), both classified as `mixed`. Explicit group or context separation is established for three studies (`SB32`, `P093`, `P095`). The remaining mixed study (`P145`) reports evaluation on unseen circuits, but explicit separation is not established in the recorded evidence.

The protocol category and the explicit-separation flag must be interpreted separately. A study may report an external evaluation context without establishing how that context was separated from the training data. Similarly, `not_reported` does not mean that random splitting was not used. These results quantify reporting practices and do not demonstrate the presence or absence of data leakage in individual studies. They do not change the original VT classification.

## 4. Machine-readable Facet-1 taxonomy

`facet1_study_level.csv` preserves the study-level Facet-1 classification from the manuscript and provides normalized values for consistent aggregation.

| Field group | Description |
|---|---|
| `study_class`, `facet2_included` | Distinction between technical and framing studies and eligibility for Facet-2 coding. |
| `abstraction_raw_table7`, `design_domain_raw_table7`, `ml_role_raw_table7`, `ml_family_raw_table7` | Original manuscript-oriented entries. |
| `abstraction_codes`, `design_domain_codes`, `ml_role_codes`, `ml_family_codes` | Normalized machine-readable classification codes. |
| `review_note` | Notes on framing studies or mixed-family interpretation, where applicable. |

Multiple values within a normalized field are separated by the pipe character (`|`).

### Abstraction and design-domain codes

- `Sys` — System; `Alg` — Algorithmic; `RTL` — Register-transfer level; `Gate` — Gate level.
- `B` — Behavioral; `S` — Structural; `P` — Physical; `X` — Cross-domain.
- `multiple` indicates a framing-study entry spanning multiple abstraction levels.

### ML families and roles

The technical ML-family codes are `predictive_statistical`, `representation_learning`, `generative_AI`, `search_optimization`, `hybrid_surrogate`, and `adaptive_online`. The corresponding role codes are `prediction_estimation`, `detection_classification`, `optimization_DSE`, `generation_repair_verification`, and `lifecycle_orchestration`.

The framing entries use `multiple_families` and `framing` and remain separate from the technical taxonomy.

To reproduce the aggregated technical Facet-1 taxonomy, filter to `study_class = technical`, split each multi-valued field, and take the union of abstraction, design-domain and role codes for each ML family. A study assigned to multiple ML families contributes to each applicable family (e.g., `P015` contributes to both `generative_AI` and `hybrid_surrogate`). Do not infer additional codes from the names of representative methods. For study counts, count each distinct `study_id` only once within a given family.

The technical corpus has no study-level Physical domain code or Physical abstraction entry. The Physical domain code occurs in a framing study (`P078`), which should not be counted as implementation-level evidence in the technical taxonomy.

## 5. Temporal Facet-2 coverage

The temporal analysis uses the `final_consensus` column in [`../04-reliability/facet2_reconciliation.csv`](../04-reliability/facet2_reconciliation.csv). Each empirical/technical study has ten reconciled capability classifications. Studies are grouped by publication year, not by the date of coding or revision.

### Summary fields

- `year`, `n_technical_studies`, `study_ids`: year, contributing study count, and pipe-separated study IDs.
- `mean_Explicit_per_study`, `median_Explicit_per_study`, `mean_Partial_per_study`: descriptive statistics of the per-study capability counts.
- `sum_Explicit_cells`, `sum_Partial_cells`, `sum_Absent_cells`: total judgments by classification within each year.
- `n_CF_Explicit_studies`, `n_MD_Explicit_studies`, `n_RE_Explicit_studies`, `n_TV_Explicit_studies`: number of studies with Explicit cross-stage feedback, monitoring/drift, retraining/evolution, or traceability/versioning, respectively.
- `n_any_MD_RE_TV_Explicit_studies`: number of distinct studies with at least one of MD, RE, or TV classified as Explicit (not the sum of those three columns).

### Summary results

| Year | Technical studies | Mean Explicit per study | Median Explicit per study | Explicit CF studies |
|---|---:|---:|---:|---:|
| 2020 | 3 | 4.33 | 4 | 2 |
| 2021 | 1 | 4.00 | 4 | 0 |
| 2022 | 4 | 3.50 | 4 | 0 |
| 2023 | 3 | 4.33 | 4 | 3 |
| 2024 | 4 | 3.25 | 3 | 2 |
| 2025 | 5 | 4.00 | 5 | 4 |
| 2026 | 2 | 4.00 | 4 | 1 |

The mean number of Explicit capabilities per study does not increase monotonically over the observed years. Explicit MD and RE each occur in one study (`SB32`, 2025), while no study has Explicit TV in the reconciled matrix. These are descriptive results for the selected corpus, not evidence of a general field-wide temporal trend. The number of technical studies per year is small and uneven.

## Reproduction and audit guidance

1. Load the final study list from [`../03-data-extraction/final_selected_papers.csv`](../03-data-extraction/final_selected_papers.csv) and the reconciled lifecycle matrix from [`../04-reliability/facet2_reconciliation.csv`](../04-reliability/facet2_reconciliation.csv).
2. Match study-level records using `study_id` and verify that the three audit CSVs each cover the same 22 technical studies as the reconciliation matrix. For Facet 1, retain all 26 records and filter framing studies when reproducing the technical taxonomy.
3. For the sensitivity analysis, match the domain-adapted TS/RS codes to the original `final_consensus` values by `study_id + capability_code`. Count `Absent`, `Partial`, and `Explicit` independently for the original and strict columns. Verify the change flags against the two classifications.
4. For the artifact audit, count the availability and evidence categories independently for each field. Consult the corresponding recorded URLs when checking individual cases. Use the eight studies with identified public code/frameworks as the denominator for repository-specific evidence, distinguishing them from the complete corpus of 22 studies.
5. For the evaluation-protocol audit, count `evaluation_protocol_proposed` and verify that the five categories sum to 22. Count explicit random splitting and explicit context separation using their respective flags, not by inferring them from the protocol label.
6. For Facet 1, aggregate the normalized pipe-separated codes by family using the rules above. Preserve the original study-level entries and the distinction between technical and framing studies.
7. For the temporal analysis, count the ten `final_consensus` values per study, group studies by year, and compute means, medians and category totals. For each year, the sum of Explicit, Partial and Absent cells must equal ten times the number of technical studies. Across all years, the number of studies must sum to 22 and the number of study-capability judgments to 220.

The CSV files are machine-readable and can be inspected with standard tabular-data tools. The repository provides the recorded coding and aggregate results; it does not contain a dedicated analysis script for this directory. Reproducing the recorded counts is distinct from independently repeating the full-text coding and public-artifact inspection.