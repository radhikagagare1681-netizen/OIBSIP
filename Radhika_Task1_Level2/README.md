# Level 2 - Task 2 - Wine Quality Prediction

## Overview
This project is a part of my Data Analytics Internship at Oasis Infobyte (OIBSIP).
In this task, I built a Machine Learning model to predict the quality of wine based on its chemical properties.

The notebook contains complete code, charts, model training, evaluation, and final conclusion.

## Objective
- To understand the Wine Quality dataset.
- To explore how different chemical features affect wine quality.
- To build a classification model that can predict whether wine quality is Low, Medium, or High.
- To compare different models and find the best one.

## Dataset Used
- File Name: WineQuality.csv / winequality dataset
- Target Column: quality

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
12. quality - Target Variable

## Tools and Technologies Used
- Python
- Google Colab
- Pandas, NumPy, Matplotlib, Seaborn
- Scikit-learn - For Model Building and Evaluation

## What I Did In This Task - Step by Step

### 1. Imported Libraries and Loaded Data
- Imported pandas, numpy, matplotlib.pyplot, seaborn.
- Imported train_test_split, StandardScaler, LogisticRegression, RandomForestClassifier, accuracy_score, classification_report, confusion_matrix.
- Loaded the dataset using `pd.read_csv()`.
- Used `df.head()` to see first rows.

### 2. Checked Data Structure and Quality
- Used `df.shape` to check total rows and columns.
- Used `df.info()` to check data types.
- Used `df.isnull().sum()` to check missing values.
- Used `df.describe()` to get Mean, Std, Min, Max for all chemical features.
- Used `df['quality'].value_counts()` to see how many wines are in each quality score.

### 3. Distribution of Wine Quality
- Plotted a Bar Chart / Count Plot for `quality` column.
- Observation: Most wines have quality score 5 and 6. Very few wines have quality 3 or 8. This means data is imbalanced - middle quality wines are more common.

### 4. Distribution of Chemical Features - Histograms
- Plotted Histograms for all features - fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, free sulfur dioxide, total sulfur dioxide, density, pH, sulphates, alcohol.
- Observation: Most features are slightly skewed. For example, residual sugar and chlorides have long tails. Alcohol and pH are more normally distributed.

### 5. Correlation Analysis
- Created correlation matrix using `df.corr(numeric_only=True)`.
- Plotted Heatmap using Seaborn.
- Observation: Alcohol has positive correlation with quality - higher alcohol generally means better quality. Volatile acidity has negative correlation with quality - higher volatile acidity means lower quality. Density has negative correlation with alcohol.

### 6. Target Variable Creation
- Original quality scores were from 3 to 8. For better classification, I created a new target:
- Quality 3, 4 = Low Quality
- Quality 5, 6 = Medium Quality
- Quality 7, 8 = High Quality
- Created new column `quality_label` using this mapping.
- This made the problem a 3-class classification problem.

### 7. Train Test Split and Feature Scaling
- Separated Features (X) and Target (y).
- X = All chemical features, y = quality_label
- Split data into Train and Test using `train_test_split(test_size=0.2, random_state=42)`.
- 80% data for Training, 20% data for Testing.
- Applied StandardScaler to scale all features so that no single feature dominates the model.

### 8. Model 1 - Logistic Regression
- Trained Logistic Regression model on training data.
- Predicted on test data.
- Evaluated using Accuracy Score, Classification Report, and Confusion Matrix.
- Observation: Logistic Regression gave a baseline performance. It was able to predict Medium quality well, but struggled with Low and High quality because of class imbalance.

### 9. Model 2 - Random Forest Classifier
- Trained Random Forest Classifier with 100 trees.
- Predicted on test data.
- Evaluated using Accuracy Score, Classification Rep
