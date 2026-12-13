# A Machine Learning Framework for Interpretable Survival Prediction in Lung Adenocarcinoma

## 1. Project Overview

This repository contains the implementation and supporting dataset for the research study **"A Machine Learning Framework for Interpretable Survival Prediction in Lung Adenocarcinoma."**

The study investigates machine learning-based approaches for predicting overall survival in Lung Adenocarcinoma (LUAD) using clinical data from The Cancer Genome Atlas (TCGA). It explores survival modelling, clinical data analysis, patient stratification, and identification of prognostic factors.

## 2. Repository Structure

| File | Description |
|---|---|
| `Lung cancer_ML_NEW.ipynb` | Machine learning implementation and analysis. |
| `lung cancer_datainsights_NEW.ipynb` | Exploratory data analysis, outlier detection using Isolation Forest, and patient clustering using DBSCAN and PCA. |
| `lung cancer_GBRF_NEW.ipynb` | Gradient Boosting Survival Analysis, hyperparameter tuning, survival prediction, and permutation-based feature importance. |
| `lung cancer_RSF_new.ipynb` | Random Survival Forest modelling and survival prediction. |
| `clinical_tcga_TCGA-LUAD.csv` | Clinical dataset used for model development and analysis. |

## 3. Methodology

The research workflow consists of the following stages:

1. **Data Preprocessing:** Clinical data cleaning, missing-value handling, categorical encoding, and feature scaling.
2. **Exploratory Analysis:** Examination of clinical variables, survival outcomes, correlations, and outliers.
3. **Patient Stratification:** Identification of patient subgroups using clustering techniques.
4. **Survival Modelling:** Development and evaluation of Random Survival Forest and Gradient Boosting Survival Analysis models.
5. **Model Interpretation:** Assessment of prognostic features using feature importance analysis.
6. **Performance Evaluation:** Assessment of survival prediction using metrics including the Concordance Index (C-index) and AUROC, as applicable to the evaluation procedure.

## 4. Technologies and Libraries

- Python
- Google Colab / Jupyter Notebook
- Pandas and NumPy
- Scikit-learn
- Scikit-survival
- Matplotlib and Seaborn

## 5. Dataset

The study uses clinical data from the TCGA Lung Adenocarcinoma (TCGA-LUAD) cohort. The dataset includes clinical characteristics and survival-related variables, including overall survival and vital status.

## 6. Running the Notebooks

The notebooks can be executed using Google Colab or Jupyter Notebook.

1. Clone or download this repository.
2. Install the required Python libraries.
3. Load `clinical_tcga_TCGA-LUAD.csv` into the notebook environment.
4. Update dataset file paths where necessary.
5. Execute the notebooks to reproduce the respective analysis and modelling workflows.

## 7. Research and Usage

This repository is intended to support the research manuscript and facilitate transparency and reproducibility of the computational experiments.

**Disclaimer:** This work is intended for academic and research purposes and is not designed to replace clinical expertise or serve as a standalone clinical decision-making tool.
