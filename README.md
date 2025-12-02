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
