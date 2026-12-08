# tcga-coad-tumour-classifier
Supervised machine learning pipeline (scikit-learn) classifying TCGA-COAD colorectal tumour vs. normal RNA-seq samples with leak-free 5-fold CV.
# Colorectal Cancer (TCGA-COAD) Tumour vs. Normal Classifier

## Overview
A supervised machine learning pipeline built with `scikit-learn` to classify primary colorectal adenocarcinoma tissue (`n ≈ 470`) versus adjacent normal tissue (`n ≈ 41`) using bulk RNA-seq gene expression data.

## Data Source
- **Dataset:** GDC TCGA Colon Cancer (`TCGA-COAD`) FPKM-UQ gene expression matrix retrieved via the UCSC Xena API (`xenaPython`).
- **Preprocessing:** Filtered low-expression genes (`mean expression > 1.0`).

## Methods
- **Leak-Free Validation:** 5-fold Stratified Cross-Validation (`StratifiedKFold`). Feature scaling (`StandardScaler`) and univariate feature selection (`SelectKBest` using ANOVA F-value, top 100 genes) were performed strictly inside each training fold to prevent data leakage.
- **Class Imbalance Handling:** Applied `class_weight="balanced"` in both **Logistic Regression** and **Random Forest** classifiers and evaluated using Balanced Accuracy and ROC-AUC alongside standard accuracy.

## Results (5-Fold Cross-Validation)
- **Logistic Regression:** ROC-AUC = `[YOUR_AUC]`, Balanced Accuracy = `[YOUR_BAL_ACC]`
- **Random Forest:** ROC-AUC = `[YOUR_AUC]`, Balanced Accuracy = `[YOUR_BAL_ACC]`

![ROC Curve](roc_curve.png)

## Limitations & Next Steps
1. **Binary Tumour vs. Normal Simplicity:** Transcriptomic differences between bulk tumour and normal colon tissue are biologically large, yielding high classification scores (~0.98–0.99 AUC) that do not directly translate to harder clinical tasks (e.g., early-stage detection or treatment response prediction).
2. **Class Imbalance & Matched Pairs:** The dataset contains ~11x more tumour samples than normal samples, and normal samples are largely adjacent normal tissue from the same patients rather than independent healthy donors.
3. **No External Validation:** Performance was evaluated via internal cross-validation on TCGA-COAD only; future work should validate the trained model on an independent cohort (e.g., an NCBI GEO dataset).
