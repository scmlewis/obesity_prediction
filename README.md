# Predicting Obesity

This repository contains the exploratory analysis and modeling notebook `Predicting_Obesity.ipynb` used to classify obesity levels from the "data-obesity" dataset.

## Key Findings
- **Top-performing model:** Random Forest Classifier — accuracy ≈ **0.962**, precision/recall/F1 ≈ **0.962**.
- **Other models:** Decision Tree — accuracy ≈ **0.934**; Logistic Regression — accuracy ≈ **0.875** (after scaling numeric features).
- **Feature engineering:** Body Mass Index (`BMI = Weight / Height^2`) was engineered and used with one-hot encoded categorical features.
- **Data patterns:** Weight and BMI increase with higher obesity categories; `family_history_with_overweight` and several lifestyle-related categorical features show strong associations with obesity levels.
- **Practical recommendation:** Random Forest is recommended for pilot deployment. Next steps: cross-validation/hyperparameter tuning, analyze Random Forest feature importances, consider calibration for probability outputs.

## Project Summary
- **Objective:** Train and compare models to predict obesity category (`NObeyesdad`) using demographic, anthropometric and lifestyle features.
- **Preprocessing:** Numerical missing values imputed with column means; categorical missing values filled with the mode. Categorical variables were one-hot encoded (target excluded). The target was mapped to ordinal integers (0–6).
- **Models trained:** Logistic Regression (with `StandardScaler` for numeric features), Decision Tree, Random Forest.
- **Evaluation metrics:** Accuracy, Precision, Recall, F1-score, classification reports; results summarized and plotted for quick comparison.

## Quick Reproduce
1. Create & activate a conda environment and install dependencies:

```powershell
conda create -n obesity python=3.10 -y; conda activate obesity
pip install -r requirements.txt
```

2. Run the notebook:

```powershell
jupyter lab
# or
jupyter notebook
```

The notebook attempts to download the dataset via `kagglehub`; if that fails, place `original_data.csv` in the working directory and update the path in the notebook.

## Contents
- `Predicting_Obesity.ipynb` — full EDA, feature engineering, modeling, and evaluation.
- `requirements.txt` — Python dependencies.

## Recommended Next Steps
- Run cross-validation and hyperparameter tuning (GridSearchCV or RandomizedSearchCV) to get robust performance estimates.
- Extract and document feature importances from the Random Forest to surface actionable risk factors.
- If deploying, serialize the trained model and add a lightweight inference API (Flask/FastAPI) or CLI wrapper.

---

If you'd like, I can also add a `results.md` containing the exact metrics table and the comparison plots exported from the notebook, or create a small `predict.py` inference example. Tell me which you'd prefer next.
# Predicting Obesity

This repository contains the exploratory analysis and modeling notebook `Predicting_Obesity.ipynb`, which demonstrates data preparation, feature engineering, model training, and evaluation for predicting obesity-related outcomes.

Contents
- `Predicting_Obesity.ipynb` — The main Jupyter notebook with analysis and models.
- `requirements.txt` — Python dependencies for running the notebook.

Setup (recommended)

1. Create and activate a conda environment (optional but recommended):

```powershell
conda create -n obesity python=3.10 -y; conda activate obesity
pip install -r requirements.txt
```

2. Start Jupyter and open the notebook:

```powershell
# Predicting Obesity

This repository contains the exploratory analysis and modeling notebook `Predicting_Obesity.ipynb`, which demonstrates data preparation, feature engineering, model training, and evaluation for predicting obesity-related outcomes.

**Notebook Summary**
- **Objective:** Build and evaluate models to predict obesity categories using the "data-obesity" dataset (downloaded in the notebook via `kagglehub.dataset_download("jbasurtod/data-obesity")`).
- **Data:** The notebook loads `original_data.csv`. Initial inspection revealed missing values in both numerical and categorical columns.
- **Preprocessing:** Numerical missing values (Age, Height, Weight, FCVC, NCP, CH2O, FAF, TUE) were imputed with column means; categorical missing values (Gender, family_history_with_overweight, FAVC, CAEC, SMOKE, SCC, CALC, MTRANS, NObeyesdad) were imputed with the mode. Categorical features were one-hot encoded (excluding the target), and a BMI feature was engineered (`BMI = Weight / Height^2`). The target `NObeyesdad` was mapped to ordinal integers (0–6).
- **Exploratory Data Analysis (EDA):** The notebook produces histograms for numerical features, countplots for categorical features, boxplots of numerical features across obesity categories, and a correlation heatmap to inspect relationships.
- **Modeling:** Features and encoded target were split with `train_test_split(..., test_size=0.2, stratify=y)`. Models trained include:
	- Logistic Regression (with `StandardScaler` on numerical features),
	- Decision Tree Classifier,
	- Random Forest Classifier.
- **Evaluation:** Models were evaluated using Accuracy, Precision, Recall, F1-score and classification reports. Performance was summarized in a DataFrame and plotted (accuracy and F1 comparisons).
- **Key Results:** The Random Forest Classifier performed best (reported accuracy ~0.9622), followed by Decision Tree (~0.9338) and Logistic Regression (~0.8747). The notebook recommends Random Forest for deployment and suggests investigating feature importances and further tuning.
- **Next Steps / Recommendations:** Perform cross-validation and hyperparameter tuning (GridSearch/RandomizedSearch), analyze feature importances from the Random Forest, and consider calibration or class-weight adjustments if needed.

## Contents
- `Predicting_Obesity.ipynb` — The main Jupyter notebook with analysis and models.
- `requirements.txt` — Python dependencies for running the notebook.

## Setup (recommended)

1. Create and activate a conda environment (optional but recommended):

```powershell
conda create -n obesity python=3.10 -y; conda activate obesity
pip install -r requirements.txt
```

2. Start Jupyter and open the notebook:

```powershell
jupyter lab
# or
jupyter notebook
```

## Data
Place any dataset files in a `data/` folder in the repository root or update paths inside the notebook. The notebook downloads the dataset automatically when run (via `kagglehub`), but large datasets are not included in this repo.

## How to reproduce the analysis
- Run the notebook `Predicting_Obesity.ipynb` from top to bottom. Ensure the conda environment is active and `requirements.txt` packages are installed.

## Notes
- Add a `LICENSE` if you want to apply one.
- See `CONTRIBUTING.md` for contribution guidelines.
