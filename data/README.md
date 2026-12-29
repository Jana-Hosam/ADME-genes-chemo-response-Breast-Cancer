# Obtaining the data

Raw data are **not** included in this repository. All files are public on NCBI GEO and must be
downloaded into this folder before running the notebook.

## 1. Discovery cohort (I-SPY2)

[GSE194040](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE194040)

- From **Supplementary file** at the bottom of the page, download the file whose name contains
  `geneLevel_n988` — this is the gene-level expression matrix.
- From **Series Matrix File(s)**, download **both** files:
  `GSE194040-GPL20078_series_matrix.txt.gz` and `GSE194040-GPL30493_series_matrix.txt.gz`.
  The cohort spans two array platforms and the clinical variables sit in these headers.

## 2. Validation cohorts

Download the **Series Matrix File** for each. These contain both expression and clinical data.

| Accession | File |
|---|---|
| [GSE25066](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE25066) | `GSE25066_series_matrix.txt.gz` |
| [GSE22093](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE22093) | `GSE22093_series_matrix.txt.gz` |
| [GSE32646](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE32646) | `GSE32646_series_matrix.txt.gz` |
| [GSE41998](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE41998) | `GSE41998_series_matrix.txt.gz` |

Optional, used only for the duplicate-overlap analysis:
[GSE23988](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE23988),
[GSE20194](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE20194),
[GSE20271](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE20271).

## 3. Platform annotations

The Affymetrix cohorts label genes by probe identifier, so three annotation files are needed.
The notebook downloads them automatically, or fetch them manually:

```bash
wget https://ftp.ncbi.nlm.nih.gov/geo/platforms/GPLnnn/GPL96/annot/GPL96.annot.gz
wget https://ftp.ncbi.nlm.nih.gov/geo/platforms/GPLnnn/GPL570/annot/GPL570.annot.gz
wget https://ftp.ncbi.nlm.nih.gov/geo/platforms/GPLnnn/GPL571/annot/GPL571.annot.gz
```

## 4. Expected contents

After downloading, this folder should contain:

```
GSE194040_ISPY2ResID_AgilentGeneExp_990_FrshFrzn_meanCol_geneLevel_n988.txt
GSE194040-GPL20078_series_matrix.txt.gz
GSE194040-GPL30493_series_matrix.txt.gz
GSE25066_series_matrix.txt.gz
GSE22093_series_matrix.txt.gz
GSE32646_series_matrix.txt.gz
GSE41998_series_matrix.txt.gz
GPL96.annot.gz
GPL570.annot.gz
GPL571.annot.gz
```

Do not decompress the `.gz` files; the notebook reads them directly.

## Citation

If you use these data, cite the original studies, not this repository. Accession numbers and
publications are listed in the project report.
