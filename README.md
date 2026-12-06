# 🧬 Genetic Disorder Prediction

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

Predicting which **type of inherited genetic disorder** a patient has from medical, family-history and test data. The main work of this project is **cleaning a large, messy medical dataset**.

**Result: Logistic Regression, 54.6% accuracy on 3 classes** (majority-class baseline: about 51%)

## Dataset
[Of Genomes and Genetics (HackerEarth ML challenge)](https://www.kaggle.com/datasets/aryarishabh/of-genomes-and-genetics-hackerearth-ml-challenge): 22,083 patients and 45 columns. These cover patient and parent information, inherited genes, blood and lab tests, symptoms, and pregnancy history.

**Target:** `Genetic Disorder`, with 3 classes: mitochondrial, single-gene, and multifactorial inheritance disorders.

## Data cleaning
| Problem | What we did |
|---|---|
| Identifiers and names (patient ID, family and parent names, institute) | Dropped: they carry no medical information |
| Columns that are mostly empty (e.g. autopsy results, birth asphyxia) | Dropped |
| Missing numeric values | Mean (or median for columns with outliers) |
| Missing categorical values | Mode |
| Yes/No and Low/High style text columns | Mapped to 0/1, after checking the values with `unique()` |
| Other categorical columns | One-hot encoded with `pd.get_dummies()` |
| Rows still missing key values, or "Ambiguous" gender | Removed |

Before-and-after charts were used to check that cleaning didn't distort the distributions. The final dataset has **6,792 patients and 31 columns**. `Disorder Subclass` was removed from the inputs, because it would give away the answer.

<p align="center"><img src="images/class_distribution.png" width="60%"/></p>

## Exploration
Comparing each feature with the disorder type showed that **the class mix is almost the same whatever the feature's value**. For example, the share of each disorder barely changes with the father's gene or the respiratory rate:

<p align="center">
  <img src="images/paternal_gene_vs_disorder.png" width="48%"/>
  <img src="images/respiratory_rate_vs_disorder.png" width="48%"/>
</p>

## Model and results
- **Model:** Logistic Regression, 70/30 train/test split (2,038 test patients).
- **Accuracy:** **54.6%**.

**Honest reading:** about 51% of patients have a mitochondrial disorder, so always predicting that class would already score about 51%. The model is only slightly better than this baseline. That matches the exploration: the individual features carry little information about the disorder type. Accuracy alone also hides how the small multifactorial class is handled.

## What I'd do next
- Report **per-class precision, recall and macro-F1** and a confusion matrix, not only accuracy.
- Do the imputation **inside a pipeline fitted on the training set only**, to avoid information leaking from the test set.
- Try **class weights** and **tree-based models** (Random Forest, gradient boosting), and check feature importance.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook genetic_disorder_prediction.ipynb
```
Download `train.csv` from the dataset link above and put it at `/content/train.csv` (the Colab path), or change the path in the second cell. The outputs in the notebook are from the original Colab run.

## Team
Umm Al-Qura University, Dept. of Computer Science & AI: **Manar Turki Ahmed**, Hadeel Turki, Haden Al-Shaar and Maria Alzuhery. Instructor: Dr. Hanan Al-Shanbari.
