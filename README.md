# triage_omop_study

ED triage misclassification on MIMIC-IV-ED, analysed with OMOP/OHDSI cohorts.

## Data
The OMOP database is built with [dbt_mimic_omop_ed](https://github.com/maxxhvo/dbt_mimic_omop_ed),
a fork of [CogStack/dbt_mimic_omop](https://github.com/CogStack/dbt_mimic_omop) that adds the
MIMIC-IV-ED module (ED stays as Emergency Room visits, concept 9203; triage vitals, ESI and chief
complaint) and fixes `observation_period`. See its
[implementation notes](https://github.com/maxxhvo/dbt_mimic_omop_ed/blob/main/docs/mimic-iv-ed_model_implementation_notes.md).

## Analysis plan
Builds on the MIMIC-IV-ED benchmark of Xie et al. (2022), using its cohort and outcome definitions.

| Step | Plan |
|---|---|
| Cohort | Adult ED visits with a triage acuity, as in the benchmark (441,437 in MIMIC-IV-ED v1.0) |
| Outcome | Critical outcome: ICU transfer within 12 hours or in-hospital death (5.9% of visits) |
| 1. Reproduce | ESI, early-warning scores and ML models on the OMOP cohort; compare AUROC with the paper (ESI 0.80, best model 0.88) |
| 2. Association | ESI level vs. the critical outcome, adjusted for age, then sex and arrival mode |
| 3. Under- and over-triage | Critically ill patients each method misses, and others it flags as urgent |
| Extension | Chief-complaint text; differences by patient group |

## Reference
Xie F, et al. Benchmarking emergency department prediction models with machine learning and public
electronic health records. *Scientific Data*, 2022.
