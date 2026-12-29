# Predictive Value of Intratumoral Drug Transport and Metabolism Genes in Neoadjuvant Breast Cancer Therapy: Analysis of the I-SPY 2 Trial and Four Validation Cohorts

Of 37 drug-handling (ADME) genes screened against pathologic complete response (pCR),
**SLC31A1** and **CBR3** were associated with higher odds of response in HR-positive breast
cancer, replicated across five independent cohorts, and survived adjustment for genomic
grade and PAM50 subtype.

CBIO310 Data Analysis and Visualization capstone project
Jana Hosam Abd El Wahab · Student ID 241000888 · Bioinformatics, Nile University · December 2026

---

## Question

Most patients with HR-positive, HER2-negative breast cancer receive neoadjuvant chemotherapy,
yet only about 10% achieve pCR. Genes governing drug absorption, distribution, metabolism and
excretion determine how much active drug reaches a cell, but their expression inside the tumor
has not been screened systematically against response.

Three questions were asked:

1. Which ADME genes differ between responders and non-responders?
2. Do those differences survive adjustment for tumor subtype and treatment?
3. Does any surviving association replicate in independent patients?

## Main results

| Finding | Detail |
|---|---|
| Crude associations | 12 of 36 genes (FDR < 0.05) |
| After adjustment | 3 of 12 survive — most crude signal was tumor subtype |
| Full panel, 5 cohorts | 9 of 35 genes pass FDR correction |
| After adjustment in both cohorts | **SLC31A1** and **CBR3** only |
| Pooled SLC31A1 | OR 1.60 (1.32–1.94), n = 895, 131 responders, I² = 0% |
| Pooled CBR3 | OR 1.62, I² = 0% |
| Incremental value | ΔAUC +0.043 and +0.045 across the two cohorts |
| ABCB1 | No association (p = 0.49) |
| NAT1 | Strong crude association (OR 0.57) fully explained by PAM50 subtype (0.98, p = 0.95) |

Two further observations:

- **Duplicated samples in public data.** GSE23988 shares 87% of its samples with GSE25066, and
  GSE20194 shares 187 of 278. Meta-analyses pooling these datasets without screening will count
  the same patients more than once. Pairwise overlap is reported in `results/duplicate_map.csv`.
- **CBR3 contradicts its own pharmacology.** It converts doxorubicin to the less active
  doxorubicinol, so higher expression should predict worse response. The observed direction is
  the opposite, consistently across cohorts.

## Data

All data are public and from NCBI GEO. **Raw data are not redistributed.**

| Accession | Patients | Platform | Role |
|---|---|---|---|
| [GSE194040](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE194040) | 987 | Agilent 44K | Discovery (I-SPY2) |
| [GSE25066](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE25066) | 508 | Affymetrix U133A | Validation; PAM50 + grade |
| [GSE22093](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE22093) | 103 | Affymetrix U133A | Validation |
| [GSE32646](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE32646) | 115 | Affymetrix U133 Plus 2.0 | Validation |
| [GSE41998](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE41998) | 279 | Affymetrix U133A 2.0 | Validation |
| [GSE23988](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE23988) | 61 | Affymetrix U133A | Excluded (duplicates GSE25066) |

See [`data/README.md`](data/README.md) for exact download steps.

## Reproducing the analysis

```bash
git clone https://github.com/Jana-Hosam/ADME-genes-chemo-response-Breast-Cancer.git
cd ADME-genes-chemo-response-Breast-Cancer
pip install -r requirements.txt
```

1. Download the files listed in `data/README.md` into `data/`.
2. Open `notebooks/analysis.ipynb`.
3. Run all cells from a clean kernel (`Runtime → Restart and run all` in Colab).

The notebook runs end to end on a standard laptop in a few minutes. No GPU, no paid compute,
and no model training. If running locally rather than in Colab, replace the Drive path in the
setup cell with `data/`.

## Repository contents

```
notebooks/analysis.ipynb    full analysis, structured by project stage
data/README.md              how to obtain the raw data (not included)
results/                    every table produced by the notebook
figures/                    the eight figures used in the report
requirements.txt            package versions
```

## Methods in brief

- Gene panel fixed before any outcome was examined: 32 core PharmaADME genes plus
  ABCC1, ALDH1A1, CBR1, CBR3, SLC31A1.
- Mann–Whitney U tests with rank-biserial effect sizes; Benjamini–Hochberg correction.
- Logistic regression on standardised expression, adjusted for HR, HER2, MammaPrint and arm.
- Inverse-variance fixed-effect meta-analysis with Cochran's Q and I².
- Duplicate screening by probe-level correlation (r > 0.99) across all cohort pairs.
- Incremental AUC by five-fold cross-validation over ten splits, standardising within folds only.

## Limitations

Bulk tumor mRNA is a distant proxy for protein activity and drug exposure, and cannot separate
tumor cells from stroma. Expression was measured once, before treatment. Pooled estimates are
unadjusted by design; adjustment for grade and PAM50 was possible in one cohort only. All cohorts
are retrospective. The +0.04 AUC gain is modest and does not constitute a clinical test.

## AI assistance

An AI assistant (Claude, Anthropic) was used to help write and debug the analysis code and to
draft documentation. All code was run by the author, every analytical choice was made by the
author, and the author is responsible for every result reported here.

## License

Code is released under the MIT License (see `LICENSE`). The underlying datasets remain subject to
the terms of their original depositors on NCBI GEO.
