# D212 – Data Mining II

**WGU Master of Science in Data Analytics**

## Overview
Applied advanced unsupervised learning techniques to segment telecom customers and reduce dimensionality, uncovering natural groupings within the data.

## Dataset
Telecom customer churn dataset + market basket transaction data

## What Was Done
- Standardized continuous variables for clustering
- Applied **K-Means clustering** with the Elbow Method to determine optimal K
- Identified and characterized 3 distinct customer segments
- Performed **Principal Component Analysis (PCA)**:
  - Calculated eigenvalues and component loadings
  - Reduced dimensionality while preserving variance
  - Interpreted principal components in business terms
- Conducted **Market Basket Analysis** (Task 3):
  - Generated association rules from transaction data
  - Evaluated by support, confidence, and lift

## Tools & Libraries
`Python` · `Pandas` · `Scikit-learn` · `Matplotlib` · `Jupyter Notebook`

## Files
| File | Description |
|------|-------------|
| `D212_3.ipynb` | Clustering + PCA notebook |
| `teleco_market_basket.csv` | Market basket input data |
| `mba_rules.xls` | Generated association rules |
| `mba_top3_rules.xls` | Top 3 rules by lift |
| `D212 Task 3 Performance Assessment.docx` | Written report |
