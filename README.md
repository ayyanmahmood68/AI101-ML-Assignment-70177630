====================================================================
1. PATH: A1_Imbalanced_Tabular_Classification/data/README.md
====================================================================
# Dataset Access: Imbalanced Tabular Classification (Task A1)

- **Source:** OpenML / Scikit-Learn / UCI Machine Learning Repository (Credit Card Fraud / Bank Marketing)
- **Preprocessing:** Stratified `70/15/15` split (`seed=42`) with training-only feature scaling and class-imbalance handling.

====================================================================
2. PATH: A2_Wine_Quality_Regression_Classification/data/README.md
====================================================================
# Dataset Access: UCI Wine Quality (Task A2)

- **Source:** UCI Machine Learning Repository (`winequality-red.csv` & `winequality-white.csv`)
- **Direct URL:** https://archive.ics.uci.edu/ml/machine-learning-databases/wine-quality/
- **Preprocessing:** Combined red and white datasets (`6,497` raw rows) and removed `1,177` exact duplicates (`5,320` unique rows).

====================================================================
3. PATH: A3_Time_Series_Forecasting/data/README.md
====================================================================
# Dataset Access: Multi-Horizon Time-Series Forecasting (Task A3)

- **Source:** OpenML / UCI / Statsmodels Benchmark Time-Series Dataset
- **Preprocessing:** Chronological `70/15/15` split without shuffling; lag and rolling-window features computed strictly from past observations.

====================================================================
4. PATH: B1_Ensemble_Feature_Engineering/data/README.md
====================================================================
# Dataset Access: Ensemble Learning & Feature Engineering (Task B1)

- **Source:** OpenML / UCI Structured Tabular Dataset
- **Preprocessing:** Leakage-free encoding, imputation, and domain interaction features fitted exclusively on the training partition (`seed=42`).

====================================================================
5. PATH: B2_CNN_Transfer_Learning/data/README.md
====================================================================
# Dataset Access: Image Classification with CNNs & Transfer Learning (Task B2)

- **Source:** Torchvision / Hugging Face Vision Benchmark Dataset
- **Preprocessing:** Standardized resizing, ImageNet channel normalization, and training-only random spatial augmentations (`seed=42`).

====================================================================
6. PATH: B3_Clustering_Dimensionality_Reduction/data/README.md
====================================================================
# Dataset Access: Clustering & Dimensionality Reduction (Task B3)

- **Source:** UCI / Scikit-Learn Multivariate Dataset
- **Preprocessing:** Duplicate removal, missing-value check, and `StandardScaler` feature normalization prior to PCA/UMAP and clustering.

====================================================================
7. PATH: C1_Calibration_Cost_Sensitive/data/README.md
====================================================================
# Dataset Access: Probability Calibration & Cost-Sensitive Learning (Task C1)

- **Source:** UCI / OpenML Binary Risk & Churn Dataset
- **Preprocessing:** Stratified `70/15/15` split (`seed=42`) with validation-set isotonic/sigmoid calibration and cost-matrix threshold selection.

====================================================================
8. PATH: C2_Transformer_Text_Classification/data/README.md
====================================================================
# Dataset Access: Transformer Sequence Text Classification (Task C2)

- **Source:** Hugging Face `datasets` NLP Text Classification Benchmark
- **Preprocessing:** Text normalization, deduplication, and subword tokenization (`seed=42`) with stratified `70/15/15` splits.

====================================================================
9. PATH: C3_20Newsgroups_Topic_Classification/data/README.md
====================================================================
# Dataset Access: 20 Newsgroups (Task C3)

- **Source:** Hugging Face (`SetFit/20_newsgroups`) / Scikit-Learn (`sklearn.datasets.fetch_20newsgroups`)
- **Original Archive:** http://qwone.com/~jason/20Newsgroups/
- **Leakage Control:** Metadata-stripped corpus (`headers`, `footers`, and `quotes` removed)

## How to Load in Python
```python
from datasets import load_dataset
ds = load_dataset("SetFit/20_newsgroups")
