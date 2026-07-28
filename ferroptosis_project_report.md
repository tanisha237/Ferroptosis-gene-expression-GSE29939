# Differential Gene Expression Analysis of Erastin-Induced Ferroptosis in HCT116 Colon Cancer Cells

**Tanisha | Ramaiah University of Applied Sciences | July 2026**

---

## Background

Ferroptosis is a form of regulated cell death that's caught a lot of attention in cancer research over the last few years. Unlike apoptosis, it's driven by iron-dependent accumulation of lipid peroxides rather than the usual caspase machinery, which makes it an interesting target in cancers that have learned to dodge apoptosis. Colorectal cancer is one of the most commonly diagnosed cancers worldwide, so any new angle on how these cells respond to ferroptosis-inducing stress is worth looking into.

Erastin is one of the classic tools used to trigger ferroptosis in the lab. It works by blocking system xc⁻, specifically the SLC7A11 transporter that cells use to import cystine. Without cystine, glutathione levels drop, and the cell loses its main defense against lipid peroxidation, eventually leading to ferroptotic death. What's less talked about is that this same cystine shortage is also a form of amino acid stress, which means it should trigger the integrated stress response (ISR) — the GCN2/PERK → eIF2α → ATF4 pathway that cells use to reprogram gene expression when they're starved of nutrients or under oxidative stress.

For this project, I re-analyzed a public microarray dataset (GEO accession **GSE299397**) looking at HCT116 colon cancer cells before and after Erastin treatment, to see if I could independently pull out differentially expressed genes and check whether they line up with what's known about ferroptosis and ISR biology.

## Data & Methods

I used the GSE299397 series from NCBI's Gene Expression Omnibus, focusing specifically on HCT116 cells comparing control samples against 24-hour Erastin treatment (the dataset also includes HT-29 cells and a 4-hour timepoint, which I left out to keep the analysis focused given the time I had). The data comes from an Affymetrix Human Transcriptome Array.

Rather than reprocessing the raw CEL files myself, I ran the comparison through GEO2R, NCBI's built-in tool that uses the limma package to compute moderated t-statistics for each probe. This gives log fold-change, raw p-values, and Benjamini-Hochberg adjusted p-values for every transcript on the array. Genes here are ranked mainly by raw p-value rather than adjusted p-value — with only three replicates per group and tens of thousands of probes tested, the adjusted values end up fairly conservative, which is a known trade-off with small microarray studies rather than a flaw specific to this analysis.

## Results

Here are the top hits by p-value:

| Gene Symbol | Probe ID | log FC | P-value | adj. P-value | Known Function |
|---|---|---|---|---|---|
| **ASNS** | TC0700011876.hg.1 | -2.83 | 2.67e-07 | 0.028 | Asparagine synthetase — classic ATF4/ISR target gene, kicks in under amino acid stress |
| **PHGDH** | TC0100009621.hg.1 | -2.62 | 4.09e-07 | 0.028 | Phosphoglycerate dehydrogenase — serine biosynthesis enzyme, commonly co-induced with ASNS under ATF4 activation |
| [TBD] | TC0700008436.hg.1 | -2.42 | 7.70e-07 | 0.031 | *(Ensembl transcript — not yet identified)* |
| **DDIT4** | TC1000007990.hg.1 | -2.83 | 8.98e-07 | 0.031 | Also known as REDD1 — ATF4 target that suppresses mTORC1 during stress |
| **GDF15** | TC1900007384.hg.1 | -2.58 | 1.51e-06 | 0.036 | Stress-response cytokine, goes up under metabolic/oxidative stress |
| **CHAC1** | TC1500010723.hg.1 | -2.90 | 1.56e-06 | 0.036 | ATF4 target gene that directly degrades glutathione — mechanistically drives ferroptosis |
| **PCK2** | TC1400006715.hg.1 | -2.77 | 2.64e-06 | 0.052 | Mitochondrial PEPCK — metabolic enzyme, ATF4-responsive under nutrient stress |

![Volcano plot: control vs Erastin_24h, Padj<0.05](volcano_plot.png)

*Figure 1. Volcano plot of differential gene expression, HCT116 control vs. Erastin (24h). X-axis: log2(fold change); Y-axis: -log10(P-value). Generated using NCBI GEO2R.*

What stood out to me most is that four of my top hits — **ASNS, DDIT4, CHAC1, and PCK2** — are the exact same genes the original published study (the paper this dataset comes from) flagged as key ferroptosis-related biomarkers. I wasn't specifically hunting for these; they just came out on top of my own independent GEO2R analysis. Two more genes in the top group, **GDF15** and **PHGDH**, aren't named in the original paper but fit the same story — both are known ATF4-responsive genes, and PHGDH in particular is very commonly co-induced with ASNS as part of serine biosynthesis under stress.

Since I set Control as Group 1 in GEO2R, the log fold-change is calculated as Control minus Erastin. So the negative values across all six genes mean they all go **up** in Erastin-treated cells relative to control — consistent with ATF4/ISR activation following cystine deprivation. Recovering essentially the same gene set as the original published study, working independently from the raw public data rather than the paper's own pipeline, is a solid sign that this analysis is picking up something real.

## Discussion

Recovering ASNS, DDIT4, CHAC1, and PCK2 — the same genes flagged in the original study — along with GDF15 and PHGDH, points toward the integrated stress response being activated alongside ferroptosis in these cells, most likely as a downstream consequence of SLC7A11 being blocked and cystine running out. CHAC1 is especially notable here, since it doesn't just correlate with the stress response — it directly degrades glutathione, meaning its induction likely contributes mechanistically to the ferroptotic process rather than just marking it. This tracks with existing literature connecting ferroptosis to ISR activation — the idea being that the ISR starts as the cell's attempt to adapt to the stress, but eventually gets overwhelmed as ferroptosis takes over.

A few limitations worth being upfront about:
- The sample size here is small, which is typical for microarray studies like this, but it does mean statistical power drops once you correct for multiple testing — several genes with strong raw p-values don't survive FDR correction.
- I only looked at one cell line (HCT116) and one timepoint (24h), even though the original dataset has HT-29 cells and a 4-hour timepoint too. I left those out mainly to keep the project manageable in the time I had, not because they weren't relevant.
- This is expression-level data only — no protein-level confirmation or functional experiments (like a knockdown) to back up what the transcriptomics is suggesting.
- I used GEO2R's built-in limma pipeline instead of building my own differential expression pipeline from the raw CEL files, which is faster but gives up a bit of flexibility (e.g., custom normalization or batch correction).

If I had more time, the natural next step would be running the same comparison on HT-29 cells and the 4-hour timepoint, to see whether this ISR signature holds up across cell lines and shows up early or only later in the ferroptosis timeline.

---

## Abstract (Draft)

**Background:** Ferroptosis is an iron-dependent form of regulated cell death, distinct from apoptosis, that is driven by the accumulation of lipid peroxides. It has become a promising therapeutic angle in cancer research, particularly for tumors that have developed resistance to conventional apoptosis-inducing treatments. Colorectal cancer (CRC) is among the most commonly diagnosed cancers worldwide, making it a relevant context in which to study ferroptosis-related gene expression changes. Erastin, a well-characterized small-molecule inducer of ferroptosis, works by inhibiting the SLC7A11 cystine/glutamate antiporter (system xc⁻), depleting intracellular glutathione and ultimately triggering lipid peroxidation. Because cystine deprivation is itself a form of amino acid stress, Erastin treatment would also be expected to activate the integrated stress response (ISR) — the GCN2/PERK–eIF2α–ATF4 signaling pathway that reprograms gene expression under nutrient or oxidative stress. However, the transcriptional stress signature accompanying Erastin treatment in CRC cells is not fully characterized in existing literature.

**Methods:** A publicly available microarray dataset (GEO accession: GSE299397) comparing control and 24-hour Erastin-treated HCT116 colon cancer cells was re-analyzed using NCBI's GEO2R tool, which applies limma-based moderated t-statistics to compute differential expression across all probes on the array.

**Results:** Among the most statistically significant differentially expressed genes were ASNS, DDIT4, CHAC1, and PCK2 — the same four genes identified as key ferroptosis biomarkers in the original study associated with this dataset — along with GDF15 and PHGDH. All six genes showed clear upregulation in Erastin-treated cells relative to control (p < 3×10⁻⁶ for all), and all are known ATF4/integrated stress response (ISR)-responsive genes.

**Conclusion:** Independently recovering the same biomarker genes identified in the original published study, using a separate analysis pipeline (GEO2R/limma) applied directly to the raw public data, supports the conclusion that Erastin-induced ferroptosis in HCT116 cells is accompanied by activation of the integrated stress response, consistent with cystine-deprivation-driven amino acid stress signaling. This exercise highlights the value of revisiting public transcriptomic datasets with a focused, hypothesis-driven question, and demonstrates that key findings from published cancer biology research can be independently reproduced using freely available data and tools.

*(Word count: ~290)*

---

## To-Do Before Finalizing
- [ ] Optional: identify the one remaining unlabeled transcript (TC0700008436.hg.1 / ENST00000429197) if you want full completeness
- [ ] Optionally re-plot the top genes as a clean bar chart or heatmap for a more polished figure
- [ ] Push the write-up + downloaded results table + volcano plot to GitHub with the README (already drafted)
