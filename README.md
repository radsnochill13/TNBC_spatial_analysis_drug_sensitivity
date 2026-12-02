# TNBC_spatial_analysis_drug_sensitivity
Analysis of TNBC spatial data and Beyondcell drug score to evaluate if hypoxic niches are drug-specific
[README.md](https://github.com/user-attachments/files/35765081/README.md)
# Hypoxic Niches and Predicted Chemotherapy Sensitivity in Triple-Negative Breast Cancer

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-USERNAME/YOUR-REPO/blob/main/Python_project_clean.ipynb) <!-- Replace YOUR-USERNAME/YOUR-REPO in the badge link with your own GitHub username and repository name. -->

A Python notebook that analyses 10x Visium spatial transcriptomics data from 43 sections of 22 primary triple-negative breast cancer (TNBC) tumours. It asks whether hypoxic niches show lower predicted sensitivity to chemotherapy signatures than the rest of the tissue, and whether any such shift is drug-specific.

## Background and question

In triple-negative breast cancer (TNBC), chemotherapy is the main systemic treatment. Hypoxia (low oxygen) in these tumours occurs as distributed niches rather than as a single core, as described for this dataset by Bassiouni et al. (2023). This project defines hypoxic (IC5-like) and immune (IC3-like) niches from published marker genes, then asks: **do hypoxic niches show lower predicted sensitivity to chemotherapy signatures (paclitaxel, doxorubicin, carboplatin), and is the effect drug-specific?** The patient, not the spot, is the unit of replication, and the decision rule was fixed before the drug scores were examined.

## Data

The data are **not included in this repository**. The notebook downloads what it needs when you run it (see "How to run").

| Source | Link | What it is | How it is used |
|---|---|---|---|
| GEO **GSE210616** | [NCBI GEO](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE210616) | Visium spatial transcriptomics of 43 sections (GSM6433585 to GSM6433627) from 22 primary TNBC patients (Bassiouni et al. 2023) | Steps 2 to 8. The 43-section loop in Step 2 downloads each section from the NCBI GEO FTP server. |
| Zenodo **14247036** | [Zenodo record](https://zenodo.org/records/14247036) | Beyondcell SSc breast drug-signature collection (CNIO; Jiménez-Santos et al. 2024) | Gene-set (GMT) files give the drug and control signatures for Step 4. Two official Beyondcell objects are used for the sign benchmark. Only these files are fetched from the remote zip (`remotezip`), not the whole archive. |

The single-sample QC example in Step 2a (patient 9, section 1) reads files that you upload by hand to `/content` in Colab.

## Pipeline

Steps are named as in the notebook headings.

1. **Data and cohort**: define the cohort (22 patients) and the reference resources.
2. **Preprocessing and quality control**: the same QC, normalisation and marker scoring for all 43 sections.
3. **Hypoxic (IC5-like) and immune (IC3-like) niches**: define niches from fixed marker genes, then test patchiness (Moran's I, join-count) and hypoxia-immune avoidance.
4. **Drug-signature scoring and sign benchmark**: score locked drug, control and random gene-set signatures per spot, and check the score orientation against official Beyondcell output.
5. **Predicted sensitivity in hypoxic patches (Step 4b)**: patient-level hypoxic-versus-rest shifts with bootstrap intervals, random gene-set and second-database comparisons.
6. **Pre-set decision rule**: the four conditions a drug effect had to meet, stated before results were read.
7. **Variation within hypoxic patches (Step 4c)**: interior versus rim, immune-adjacent versus not, dose-response (exploratory).
8. **Gene-group decomposition (Step 4d, exploratory)**: how much of the shift comes from niche-defining, hypoxia-annotated and other genes.

```mermaid
flowchart LR
    A[GEO GSE210616<br/>43 Visium sections] --> B[2. QC and normalisation]
    B --> C[3. IC5-like / IC3-like niches]
    Z[Zenodo 14247036<br/>Beyondcell signatures] --> D[4. Drug-signature scoring]
    B --> D
    C --> E[5. Hypoxic vs rest]
    D --> E
    E --> F[6. Pre-set decision rule]
    E --> G[7. Within-patch variation]
    E --> H[8. Gene-group decomposition]
```

## Key results

Patient-level medians across 22 patients, from the run with all hypoxia-signature genes removed. Effects are in within-section SD units; a negative value means lower predicted sensitivity in hypoxic niches.

- Hypoxic niches are patchy in 22/22 patients and avoid immune regions in 20/22.
- Paclitaxel shifted by -0.30 SD (17/22 patients negative) and carboplatin by -0.21 SD (18/22).
- The shift replicates in a second database and exceeds matched random gene sets.
- The negative-control drug dabrafenib shifted in the opposite direction (+0.10). Read strictly, no drug passed the pre-set rule, so the shift is shared and non-specific rather than drug-specific.
- Step 4d (exploratory): hypoxia-annotated genes carry about 14% (paclitaxel) and 8% (carboplatin) of the shift.

## How to run

1. Open the notebook in **Google Colab** (use the badge at the top) and run the cells in order, from top to bottom.
2. Mount Google Drive when prompted. Each file-handling cell sets
   `PROJECT = "/content/drive/MyDrive/spatial_ml_project"`. Change this path if you want to use another folder. Intermediate files and results are written there, so a reset runtime can resume from Drive.
3. **If `sc.read_h5ad` fails** with an error mentioning `StringDtype ... na_value`, run this in a new cell, restart the session (Runtime, Restart session), then run the setup cell near the top of the notebook first:
   ```python
   !pip install -q -U scanpy "pandas>=2.3"
   ```
4. In the sign benchmark of Step 4, `%load_ext rpy2.ipython` must run in its own cell before the `%%R` cell.
5. The loops in Steps 2 and 4 skip finished sections, so they can be re-run after an interruption. The Step 3 cell has `RESET = True` and discards earlier Step 3 results when run.

Stored outputs come from the original Colab run; cells edited for submission have empty outputs, as noted in the notebook. Runtime and storage figures are not stated in the notebook or report, so none are given here.

## Repository contents

| File | Description |
|---|---|
| `Python_project_clean.ipynb` | The analysis notebook (Steps 1 to 8) |
| `README.md` | This file |
| `requirements.txt` | Python packages used by the notebook |
| `figures/` | (optional) saved figures from the notebook |

## Limitations

- The drug signatures are derived from cell-line data and are not validated against patient response.
- Hypoxia is inferred from gene expression, not from measured oxygen.
- Only a single cohort (GSE210616) was analysed, with no external test set.
- No multiple-testing correction was applied; the pre-set decision rule is the safeguard.
- Steps 7 and 8 are exploratory and were chosen after seeing earlier results.

## References

- Bassiouni, Rania, Michael O. Idowu, Lee D. Gibbs, et al. 2023. "Spatial Transcriptomic Analysis of a Diverse Patient Cohort Reveals a Conserved Architecture in Triple-Negative Breast Cancer." *Cancer Research* 83 (1): 34–48. https://doi.org/10.1158/0008-5472.CAN-22-2682.
- Fustero-Torre, Coral, María José Jiménez-Santos, Santiago García-Martín, et al. 2021. "Beyondcell: Targeting Cancer Therapeutic Heterogeneity in Single-Cell RNA-Seq Data." *Genome Medicine* 13 (1): 187. https://doi.org/10.1186/s13073-021-01001-x.
- Jiménez-Santos, María José, Santiago García-Martín, Marcos Rubio-Fernández, Gonzalo Gómez-López, and Fátima Al-Shahrour. 2024. "Spatial Transcriptomics in Breast Cancer Reveals Tumour Microenvironment-Driven Drug Responses and Clonal Therapeutic Heterogeneity." *NAR Cancer* 6 (4): zcae046. https://doi.org/10.1093/narcan/zcae046.
- Wolf, F. Alexander, Philipp Angerer, and Fabian J. Theis. 2018. "SCANPY: Large-Scale Single-Cell Gene Expression Data Analysis." *Genome Biology* 19 (1): 15. https://doi.org/10.1186/s13059-017-1382-0.

## Data use

The datasets remain under the terms of their original sources (GEO and Zenodo).
