# Level 2 - Task 2 - Wine Quality Prediction

## Overview
This project is a part of my Data Analytics Internship at Oasis Infobyte (OIBSIP).
In this task, I built a Machine Learning Classification model to predict the quality of Red Wine based on its physicochemical properties.

The notebook contains complete code, charts, model training, evaluation, and final conclusion.

## Objective
- To understand the Wine Quality dataset.
- To explore how different chemical features affect wine quality.
- To convert the quality score into 3 groups - Low, Medium, High.
- To build and compare Logistic Regression, Random Forest, and SVC models.
- To find the best model for predicting wine quality.

## Dataset Used
- File Name: winequality.csv / WineQuality.csv
- Total Rows: 1599 wines
- Total Columns: 12 columns
- Target Variable: quality

### Columns in Dataset:
1.  fixed acidity
2.  volatile acidity
3.  citric acid
4.  residual sugar
5.  chlorides
6.  free sulfur dioxide
7.  total sulfur dioxide
8.  density
9.  pH
10. sulphates
11. alcohol
12. quality - Target Variable (Score 3 to 8)

## Tools and Technologies Used
- Python
- Google Colab
- Pandas, NumPy, Matplotlib, Seaborn
- Scikit-learn - For Model Building and Evaluation

## What I Did In This Task - Step by Step

### 1. Imported Libraries and Loaded Data
- Imported pandas as pd, numpy as np, matplotlib.pyplot as plt, seaborn as sns.
- Imported train_test_split, StandardScaler, LogisticRegression, RandomForestClassifier, SVC, accuracy_score, classification_report, confusion_matrix.
- Loaded dataset using `pd.read_csv("winequality.csv")`.
- Used `df.head()` to see first rows.
- Used `df.shape` to check rows and columns - 1599 rows, 12 columns.

### 2. Checked Data Structure and Quality
- Used `df.info()` to check data types - all columns are float64 / int64.
- Used `df.isnull().sum()` to check missing values.
- Result: All columns - 0 missing values. Dataset is clean, no missing value handling needed.
- Used `df.duplicated().sum()` to check duplicate rows.
- Used `df.describe()` to get Mean, Std, Min, Max for all chemical features.

### 3. Distribution of Raw Wine Quality Scores
- Used `df['quality'].value_counts().sort_index()` to count each quality score.
- Plotted Bar Chart - Distribution of Raw Wine Quality Scores.
- Observation - Actual Counts:
- Quality 3 - 10 wines
- Quality 4 - 53 wines
- Quality 5 - 681 wines
- Quality 6 - 638 wines
- Quality 7 - 199 wines
- Quality 8 - 18 wines
- Conclusion: Most wines are concentrated in the middle ratings (5 and 6), while extreme scores (3 and 8) are very few. This shows data is highly imbalanced.

### 4. Distribution of Physicochemical Features - Histograms
- Plotted Histograms for all 11 features - fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, free sulfur dioxide, total sulfur dioxide, density, pH, sulphates, alcohol.
- Observation: Most features are slightly skewed. Residual sugar, chlorides, free sulfur dioxide, and total sulfur dioxide have long right tails. Fixed acidity, pH, and alcohol are more normally distributed. Density is very narrowly distributed.

### 5. Correlation Analysis
- Created correlation matrix using `df.corr(numeric_only=True)`.
- Plotted Heatmap - Correlation Heatmap: Chemical Features & Quality.
- Observation:
- Alcohol has positive correlation with quality - around 0.48. Higher alcohol generally means better quality.
- Volatile acidity has negative correlation with quality - around -0.39. Higher volatile acidity means lower quality.
- Sulphates has positive correlation - around 0.25.
- Citric acid has positive correlation - around 0.23.
- Density has negative correlation with alcohol - around -0.50, and negative with quality.

### 6. Target Variable Creation - Quality Group
- Original quality scores 3 to 8 are too many and imbalanced, so I grouped them into 3 classes:
- Quality 3, 4 = Low Quality
- Quality 5, 6 = Medium Quality
- Quality 7, 8 = High Quality
- Created new column `quality_group` using a function.
- Reason written in notebook: Predicting Low / Medium / High is more ba
