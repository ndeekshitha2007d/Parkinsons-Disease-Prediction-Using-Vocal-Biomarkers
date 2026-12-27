# Parkinson's Disease Prediction Using Vocal Biomarkers

## Overview
This project explores the prediction of Parkinson's disease using vocal biomarkers and machine learning techniques. It uses voice-related measurements from the Oxford Parkinson's Disease dataset to analyze patterns and build classification models.

## Objectives
- Explore vocal features associated with Parkinson's disease.
- Perform data preprocessing and exploratory data analysis (EDA).
- Build and evaluate machine learning classification models.
- Compare the performance of different algorithms.

## Dataset
**Oxford Parkinson's Disease Dataset**

The dataset contains biomedical voice measurements collected from individuals with and without Parkinson's disease.

The notebook uses the dataset for feature analysis, model training, and evaluation.

Dataset source: [UCI Machine Learning Repository – Parkinsons Dataset](https://archive.ics.uci.edu/dataset/174/parkinsons)

## Technologies Used
- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn

## Machine Learning Algorithms
The following classification algorithms are implemented:
- Logistic Regression
- Random Forest Classifier

## Methodology
1. Dataset loading and inspection
2. Data preprocessing
3. Exploratory Data Analysis and visualization
4. Stratified train-test splitting
5. Model training using Logistic Regression and Random Forest
6. Model evaluation using 5-fold cross-validation

## Evaluation Metrics
Model performance is assessed using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

## Repository Structure
```text
Parkinsons-Disease-Prediction/
│
├── parkinsons_prediction.ipynb
└── README.md
```

## Current Status
The repository currently contains the initial Jupyter Notebook implementation of the machine learning workflow. Further improvements and application development may be added in future updates.

## Disclaimer
This project is intended for educational and research purposes only. It is not a clinically validated diagnostic system and should not be used for medical diagnosis or treatment decisions.