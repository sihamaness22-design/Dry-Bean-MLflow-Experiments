# Dry Bean Classification — MLflow Experiments

A reproducible machine learning workflow tracking five `RandomForestClassifier` classification experiments on the `Dry_Bean_Dataset.xlsx` dataset using **MLflow** in Google Colab.

## Overview

This project evaluates and compares five hyperparameter configurations for multi-class classification of dry bean varieties, logging parameters, evaluation metrics, and trained artifacts with MLflow.

## Key Results

- **Model:** `RandomForestClassifier`
- **Dataset:** `Dry_Bean_Dataset.xlsx`
- **Experiments Tracked:** 5 runs in MLflow
- **Best Performance:** `0.9203` Accuracy · `0.9203` Weighted F1-Score

## Tech Stack

- **Python**
- **Scikit-Learn** (`RandomForestClassifier`)
- **MLflow** (experiment tracking & metric logging)
- **Pandas / OpenPyXL** (data loading & preprocessing)
- **Google Colab**

## How to Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/sihamaness22-design/Dry-Bean-MLflow-Experiments.git](https://github.com/sihamaness22-design/Dry-Bean-MLflow-Experiments.git)
   cd Dry-Bean-MLflow-Experiments
