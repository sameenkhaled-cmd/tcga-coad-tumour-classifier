# Colorectal Cancer (TCGA-COAD) Tumour vs. Normal Classifier

## Overview
A supervised machine learning pipeline built with `scikit-learn` to classify primary colorectal adenocarcinoma tissue (471 samples) versus adjacent normal tissue (41 samples) from bulk RNA-seq gene expression. This is a benchmark task: tumour and normal colon differ strongly, so near-perfect scores are expected and say little about harder clinical problems.

## Data Source
- **Dataset:** GDC TCGA Colon Cancer (`TCGA-COAD`) STAR FPKM-UQ gene expression matrix (`TCGA-COAD.star_fpkm-uq.tsv`), retrieved via the UCSC Xena API (`xenaPython`).
- **Value scale:** The values are not log-transformed (observed range 0.0 to 513.0 after filtering). No log transform was applied.
- **Samples:** Primary tumour (sample code 01, n = 471) and solid tissue normal (sample code 11, n = 41), from 458 patients. All 41 normal samples come from patients who also have a tumour sample, and 51 patients have more than one sample in the dataset.
- **Preprocessing:** Of 60,661 genes, those with mean expression of 1.0 or lower were removed using all samples before cross-validation, leaving 12,774 genes. This step does not use the labels.

## Methods
- **Patient-grouped validation:** 5-fold `StratifiedGroupKFold`, grouped by TCGA participant ID (the first 12 characters of the sample barcode), so all samples from one patient stay in the same fold. This matters here because every normal sample has a matched tumour sample from the same patient. Feature scaling (`StandardScaler`, logistic regression only) and univariate feature selection (`SelectKBest`, ANOVA F-value, top 100 genes) were done strictly inside each training fold.
- **Class imbalance:** `class_weight="balanced"` in both **Logistic Regression** and **Random Forest** (200 trees). Balanced accuracy and ROC-AUC are reported alongside accuracy.
- **Seed:** 42. Hyperparameters were fixed and not tuned.

## Results
Pooled out-of-fold predictions from one patient-grouped 5-fold split (n = 512):

| Model | ROC-AUC | Balanced accuracy | Accuracy | Errors |
|---|---|---|---|---|
| Logistic Regression | 1.000 | 1.000 | 1.000 | 0 of 512 |
| Random Forest | 1.000 | 1.000 | 1.000 | 0 of 512 |

Both models classified every sample correctly (confusion matrix: 41 normal and 471 tumour, no errors).

![ROC Curve](roc_curve.png)

**Top-weighted genes (logistic regression fitted on all samples; sanity check only).** The full table is in `top_genes.csv`. Genes with a negative weight are higher in normal tissue and genes with a positive weight are higher in tumour.

| Gene | Weight |
|---|---|
| CLEC3B | -0.231 |
| DPT | -0.225 |
| KRT80 | +0.209 |
| C7 | -0.206 |
| PTN | -0.206 |
| CDH3 | +0.197 |
| NKX2-3 | -0.185 |
| VIP | -0.181 |
| SCARA5 | -0.172 |
| CA7 | -0.171 |

Most top genes (for example *CLEC3B*, *DPT*, *C7*, *SCARA5*) are stromal or normal-colon genes with lower weight in tumour, and the tumour-side genes (*KRT80*, *CDH3*) are epithelial. This suggests the model is learning tissue biology. These genes are not claimed as biomarkers.

## Limitations
1. **Easy task:** Differences between bulk tumour and normal colon are large, so a perfect score does not translate to harder tasks such as early detection or treatment response.
2. **Class imbalance and small normal group:** There are about 11 times more tumour than normal samples, and the normal samples are adjacent tissue from cancer patients, not independent healthy donors.
3. **Single dataset, single split:** Performance comes from internal cross-validation on TCGA-COAD with one random split. No external validation was done (for example on a GEO cohort).
4. **Expression scale:** The values were used without a log transform. The mean > 1.0 gene filter applies to this scale.
5. **Gene weights:** They come from one fit on all samples and are exploratory.

## How to run
1. Open `tcga_coad_classifier.ipynb` in Google Colab and choose Runtime, then Run all (an internet connection is needed to download the data).
2. `requirements.txt` lists the Python packages used.

## Acknowledgements
The analysis code was developed with the assistance of an AI assistant (Claude). The author ran the analysis, checked the outputs and is responsible for the work.
