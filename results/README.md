# Result tables

Every table here is written by `notebooks/analysis.ipynb`. Nothing is edited by hand.

| File | Contents |
|---|---|
| `ispy2_patients_clean.csv` | Cleaned discovery clinical table, 987 patients |
| `adme_gene_expression_summary.csv` | Expression summary and low-signal flag per gene |
| `q1_crude_comparisons.csv` | Mann–Whitney results, responders vs non-responders |
| `q2_adjusted_models.csv` | Logistic regression adjusted for subtype and arm |
| `q3_by_treatment_arm.csv` | SLC31A1 odds ratios within each treatment arm |
| `validation_two_cohorts.csv` | Discovery and GSE25066 side by side |
| `pooled_inputs.csv` | Per-cohort estimates feeding the first meta-analysis |
| `meta_cohort_estimates.csv` | Per-cohort estimates across all five cohorts |
| `meta_pooled.csv` | Pooled estimates with I² and heterogeneity p |
| `panel_meta_analysis.csv` | Full 37-gene panel, five-cohort meta-analysis |
| `panel_adjusted_summary.csv` | The three-barrier test: pooled, adjusted, adjusted |
| `duplicate_map.csv` | Pairwise duplicated samples between public cohorts |
