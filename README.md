# Differential Gene Expression Analysis of Erastin-Induced Ferroptosis in HCT116 Colon Cancer Cells

Independent re-analysis of a public microarray dataset examining gene expression changes in HCT116 colon cancer cells following Erastin-induced ferroptosis, with a focus on identifying integrated stress response (ISR) activation.

## Summary

Erastin induces ferroptosis by blocking the SLC7A11 cystine transporter, depleting glutathione and triggering lipid peroxidation. Since cystine deprivation is also a form of amino acid stress, this analysis asked whether Erastin treatment activates the ATF4-driven integrated stress response (ISR) in HCT116 colon cancer cells.

Using NCBI's GEO2R tool to re-analyze public microarray data (GEO: GSE299397), the top differentially expressed genes included **ASNS, DDIT4, CHAC1, and PCK2** — the same four genes identified as key ferroptosis biomarkers in the original published study associated with this dataset — plus **GDF15** and **PHGDH**. All six are upregulated in Erastin-treated cells and are known ATF4/ISR-responsive genes. Independently recovering the same biomarker genes as the original study, using a separate analysis pipeline applied directly to the raw public data, is a strong validation signal for this re-analysis.

## Contents

| File | Description |
|---|---|
| `ferroptosis_project_report.md` | Full write-up: background, methods, results, discussion, and abstract |
| `volcano_plot.png` | Volcano plot of differential expression (control vs. Erastin_24h, GEO2R) |
| `GSE299397_geo2r_results.csv` | Full differential expression results table exported from GEO2R |

## Data Source

- **Dataset:** [GSE299397](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE299397) — NCBI Gene Expression Omnibus
- **Cell line:** HCT116 human colorectal cancer cells
- **Comparison:** Control vs. Erastin-treated (24 hours)
- **Platform:** Affymetrix Human Transcriptome Array

## Method

Differential expression was computed using [GEO2R](https://www.ncbi.nlm.nih.gov/geo/geo2r/), NCBI's built-in tool that applies the `limma` R package to calculate moderated t-statistics, log fold-change, and adjusted p-values across all probes.

## Key Finding

| Gene | log FC | P-value | adj. P-value | Role |
|---|---|---|---|---|
| ASNS | -2.83 | 2.67e-07 | 0.028 | ATF4/ISR target — asparagine synthetase |
| PHGDH | -2.62 | 4.09e-07 | 0.028 | ATF4-responsive — serine biosynthesis enzyme |
| DDIT4 | -2.83 | 8.98e-07 | 0.031 | ATF4/ISR target — suppresses mTORC1 (REDD1) |
| GDF15 | -2.58 | 1.51e-06 | 0.036 | Stress-response cytokine |
| CHAC1 | -2.90 | 1.56e-06 | 0.036 | ATF4/ISR target — directly degrades glutathione, drives ferroptosis |
| PCK2 | -2.77 | 2.64e-06 | 0.052 | ATF4-responsive — mitochondrial metabolic enzyme |

*(Negative logFC = upregulated in Erastin-treated cells, since Control was set as the reference group. ASNS, DDIT4, CHAC1, and PCK2 match the key biomarker genes identified in the original published study for this dataset.)*

## Limitations

- Small sample size (typical of microarray studies), limiting power after multiple-testing correction
- Single cell line (HCT116) and single timepoint (24h) — the original dataset also includes HT-29 cells and a 4h timepoint
- Expression-level analysis only; no protein-level or functional validation
- Analysis used GEO2R's built-in pipeline rather than a custom raw-data pipeline

## Author

Tanisha, Ramaiah University of Applied Sciences
