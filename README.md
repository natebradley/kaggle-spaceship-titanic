# Spaceship Titanic Kaggle Project

## 1. Project Overview

This repository is a local data science project for the Kaggle Spaceship Titanic competition. The task is to predict whether each passenger was `Transported` based on passenger, cabin, travel, and onboard spending information.

The project follows a full beginner-friendly machine learning workflow: data overview, exploratory data analysis, feature engineering, baseline modeling, model tuning, and final local submission file creation.

## 2. Business/Data Science Objective

The objective is to build a classification model that predicts the binary target `Transported`.

From a data science perspective, this project demonstrates how to:

- inspect and validate raw competition data
- identify useful relationships between features and the target
- engineer reusable features from structured text fields
- compare multiple baseline models
- tune a selected model in a controlled way
- create a Kaggle-ready submission file

## 3. Dataset Summary

The raw Kaggle data is stored locally in `data/raw/`.

Main files:

- `train.csv`: labeled training data with the `Transported` target
- `test.csv`: unlabeled test data for Kaggle prediction
- `sample_submission.csv`: required submission format

Key source columns include:

- passenger identifiers: `PassengerId`, `Name`
- passenger attributes: `HomePlanet`, `CryoSleep`, `Destination`, `Age`, `VIP`
- cabin information: `Cabin`
- spending columns: `RoomService`, `FoodCourt`, `ShoppingMall`, `Spa`, `VRDeck`
- target: `Transported`

Raw Kaggle data files and local workspace metadata are ignored by `.gitignore` where appropriate. Kaggle credentials are not included or exposed.

## 4. Project Workflow

The notebooks are organized as a step-by-step project workflow:

1. `01_data_overview.ipynb`: load files, inspect shapes, columns, missing values, and target distribution
2. `02_eda.ipynb`: explore relationships between features and `Transported`
3. `03_feature_engineering.ipynb`: create reusable processed train/test feature files
4. `04_baseline_modeling.ipynb`: train first-pass baseline models
5. `05_model_tuning.ipynb`: tune selected model families with lightweight cross-validation
6. `06_final_model_and_submission.ipynb`: train the final model and create a local submission CSV

## 5. Exploratory Data Analysis

EDA focused on understanding which raw fields appeared related to `Transported`.

Areas explored:

- target balance
- numeric feature distributions
- spending behavior by target class
- categorical transport rates for `HomePlanet`, `CryoSleep`, `Destination`, and `VIP`
- cabin-derived patterns from deck and side
- passenger group patterns from `PassengerId`

Generated figures are saved in `reports/figures/`.

## 6. Feature Engineering

The feature engineering notebook created enriched train and test datasets in `data/processed/`.

Engineered features included:

- `PassengerGroup`, `PassengerNumber`, `GroupSize`, `IsAlone`
- `CabinDeck`, `CabinNum`, `CabinSide`, `HasCabin`
- `TotalSpend`, `AnySpend`, `NumServicesUsed`
- log-transformed spending features
- missingness flags for spending and selected categorical columns
- `AgeMissing` and `AgeBand`
- `LastName` and `HasName`

For later tuned modeling, `LastName` was dropped from model input because it is high-cardinality and can make one-hot encoding much slower.

## 7. Models Trained

The project compared several classification models:

- Logistic Regression
- Decision Tree
- Random Forest
- Extra Trees
- Gradient Boosting

Baseline modeling established a Random Forest as the strongest initial model. Model tuning then compared lightweight tuned versions of Logistic Regression, Random Forest, Extra Trees, and Gradient Boosting.

## 8. Model Tuning Results

Tuning results were saved to `reports/model_tuning_results.csv`.

Best validation result by accuracy:

| Model | CV Accuracy | Validation Accuracy | Validation ROC AUC |
| --- | ---: | ---: | ---: |
| Random Forest | 0.7915 | 0.7964 | 0.8891 |
| Gradient Boosting | 0.7985 | 0.7953 | 0.9010 |
| Logistic Regression | 0.7916 | 0.7936 | 0.8852 |
| Extra Trees | 0.7813 | 0.7769 | 0.8791 |

The tuned Random Forest was selected as the final model because it had the highest validation accuracy.

Selected Random Forest parameters:

- `n_estimators=100`
- `min_samples_leaf=1`
- `max_features="sqrt"`
- `max_depth=None`

## 9. Final Submission

The final notebook trains the tuned Random Forest pipeline on the full processed training dataset and predicts the processed test dataset.

Local submission file:

```text
submissions/spaceship_titanic_submission_random_forest.csv
```

The final submission contains exactly:

- `PassengerId`
- `Transported`

The notebook validates row count, column names, PassengerId order, missing values, and boolean `Transported` values before saving.

## 10. Kaggle Public Score

Public Kaggle score:

```text
0.79518
```

## 11. Key Lessons Learned

- Careful feature engineering from `PassengerId` and `Cabin` can add useful predictive signal.
- Spending behavior and `CryoSleep` are important parts of the prediction problem.
- A simple Random Forest can perform competitively on this dataset after modest tuning.
- Validation accuracy and Kaggle public score were closely aligned, which suggests the local validation setup was reasonable.
- High-cardinality categorical variables such as names can slow preprocessing and tuning if used directly.

## 12. Possible Future Improvements

Potential next steps:

- use cross-validation more extensively for final model selection
- tune Gradient Boosting further, since it produced the strongest ROC AUC in this run
- inspect feature importances or permutation importance
- test alternative encodings for high-cardinality fields
- add more robust imputation strategies
- try additional models such as HistGradientBoosting or external gradient boosting libraries
- build a reusable `src/` pipeline for repeatable training and submission generation

## 13. Repository Structure

```text
.
├── README.md
├── requirements.txt
├── data/
│   ├── raw/
│   │   ├── train.csv
│   │   ├── test.csv
│   │   └── sample_submission.csv
│   └── processed/
│       ├── train_features.csv
│       └── test_features.csv
├── notebooks/
│   ├── 01_data_overview.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_baseline_modeling.ipynb
│   ├── 05_model_tuning.ipynb
│   └── 06_final_model_and_submission.ipynb
├── reports/
│   ├── figures/
│   └── model_tuning_results.csv
├── submissions/
│   └── spaceship_titanic_submission_random_forest.csv
└── src/
```

Note: raw data files, processed generated CSVs, Kaggle credential files, environment files, notebook checkpoints, and local assistant metadata are ignored where appropriate.

## 14. How to Reproduce the Project

Create and activate a virtual environment, then install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebooks in order:

```text
notebooks/01_data_overview.ipynb
notebooks/02_eda.ipynb
notebooks/03_feature_engineering.ipynb
notebooks/04_baseline_modeling.ipynb
notebooks/05_model_tuning.ipynb
notebooks/06_final_model_and_submission.ipynb
```

The final notebook creates a local submission CSV in `submissions/`. Uploading to Kaggle is intentionally manual and is not performed by this repository.
