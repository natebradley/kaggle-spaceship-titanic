# Kaggle Spaceship Titanic

This is a local Kaggle project for the Spaceship Titanic competition. The goal is to predict whether each passenger was `Transported` to another dimension.

## Project Goal

The competition provides passenger information in the training and test files. The training file includes the target column, `Transported`, and the test file does not. We will use the training data to learn useful patterns, then create a submission file with predictions for the test passengers.

## Workflow

This project will move through the work in small, practical steps:

1. Data overview
2. Exploratory data analysis
3. Feature engineering
4. Baseline modeling
5. Model comparison
6. Model evaluation
7. Kaggle submission file

## Project Structure

Raw Kaggle data lives in `data/raw`.

Generated figures will be saved in `reports/figures`.

Planned project folders:

- `data/raw`: original Kaggle files
- `notebooks`: Jupyter notebooks for analysis and modeling
- `reports/figures`: saved charts and visual outputs
- `src`: reusable project code, when needed later

## Getting Started

Install the project requirements in a virtual environment:

```bash
pip install -r requirements.txt
```

Then start with the first notebook:

```bash
jupyter notebook notebooks/01_data_overview.ipynb
```

The first notebook only checks the files, columns, missing values, and target distribution. It does not do feature engineering or model training yet.
