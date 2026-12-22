# Level 2 - Task 1 - Predicting House Prices with Linear Regression

## Overview
This project is a part of my Data Analytics Internship at Oasis Infobyte (OIBSIP).
In this task, I built a Regression model to predict House Prices (SalePrice) based on house features like quality, living area, garage, basement, year built, etc.

The notebook contains complete code, charts, model training, comparison, and final conclusion.

## Objective
- To understand the House Prices dataset.
- To explore which features affect SalePrice the most.
- To clean the data - handle missing values and categorical variables.
- To build Linear Regression, Ridge, and Lasso models.
- To compare models using R2 Score, RMSE, and MAE.
- To find the best model for predicting house prices.

## Dataset Used
- File Name: train.csv (House Prices - Ames Housing Dataset)
- Target Variable: SalePrice
- Total Rows: 1460 houses
- Total Columns: 81 columns

### Important Columns:
1.  SalePrice - Target Variable, price of house
2.  OverallQual - Overall material and finish quality
3.  GrLivArea - Above ground living area in sq ft
4.  GarageCars - Size of garage in car capacity
5.  GarageArea - Size of garage in sq ft
6.  TotalBsmtSF - Total basement area in sq ft
7.  1stFlrSF - First floor area in sq ft
8.  FullBath - Number of full bathrooms
9.  TotRmsAbvGrd - Total rooms above ground
10. YearBuilt - Year house was built
11. YearRemodAdd - Year house was remodelled
12. LotArea, Neighborhood, HouseStyle, etc.

## Tools and Technologies Used
- Python
- Google Colab
- Pandas, NumPy, Matplotlib, Seaborn
- Scikit-learn - For Model Building and Evaluation

## What I Did In This Task - Step by Step

### 1. Imported Libraries and Loaded Data
- Imported pandas as pd, numpy as np, matplotlib.pyplot as plt, seaborn as sns.
- Imported train_test_split, StandardScaler, LinearRegression, Ridge, Lasso, mean_squared_error, mean_absolute_error, r2_score, Pipeline.
- Loaded dataset using `pd.read_csv("train.csv")`.
- Used `df.head()` to see first rows.
- Used `df.shape` to check rows and columns - 1460 rows, 81 columns.

### 2. Checked Data Structure and Quality
- Used `df.info()` to check data types.
- Used `df.isnull().sum()` to check missing values.
- Observation - Columns with most missing values:
- PoolQC - 1453 missing
- MiscFeature - 1406 missing
- Alley - 1369 missing
- Fence - 1179 missing
- MasVnrType - 872 missing
- FireplaceQu - 690 missing
- LotFrontage - 259 missing
- GarageYrBlt - 81 missing
- GarageFinish - 81 missing, GarageQual - 81, GarageCond - 81, GarageType - 81
- BsmtExposure - 38, BsmtFinType2 - 38, BsmtFinType1 - 37, BsmtCond - 37, BsmtQual - 37
- MasVnrArea - 8 missing
- Electrical - 1 missing
- Used `df.describe()` for Target Variable SalePrice:
- Count: 1460
- Mean: 180921.19
- Std: 79442.50
- Min: 34900
- 25%: 129975
- 50% (Median): 163000
- 75%: 214000
- Max: 755000

### 3. Distribution of Target Variable - SalePrice
- Plotted Histogram - Distribution of Target Variable (SalePrice).
- Observation: SalePrice is right-skewed. Most houses are priced between 100,000 to 200,000. Very few houses are very expensive, above 500,000. Median price is 163,000, but Mean is 180,921 because expensive houses pull the average up.

### 4. Feature Selection
- I selected features which are most related to SalePrice and have less missing values.
- Selected Numerical Features: OverallQual, GrLivArea, GarageCars, GarageArea, TotalBsmtSF, 1stFlrSF, FullBath, TotRmsAbvGrd, YearBuilt, YearRemodAdd.
- Selected Categorical Features: Neighborhood, HouseStyle, etc. for One-Hot Encoding.
- Dropped columns with too many missing values like PoolQC, MiscFeature, Alley, Fence.
- Dropped Id column because it has no predictive value.
- Reason written in notebook: House prices are primarily driven by quality, living area, basement, and garage. These directly scale usable space, while features like neighbourhood and remodelling strongly anchor perceived value.

### 5. Correlation Analysis
- Created correlation matrix for Top Features vs SalePrice.
- Plotted Heatmap - Correlation Heatmap: Top
