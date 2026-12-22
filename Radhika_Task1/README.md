# Task 1 - Exploratory Data Analysis on Retail Sales Data

## Overview
This project is a part of my Data Analytics Internship at Oasis Infobyte (OIBSIP).
In this task, I performed a complete Exploratory Data Analysis (EDA) on a Retail Sales dataset to understand sales trends, customer behaviour, and product performance.

The notebook contains code, charts, and observations after every chart.

## Dataset Used
- File Name: retail_sales_dataset.csv
- Columns: Transaction ID, Date, Customer ID, Gender, Age, Product Category, Quantity, Price per Unit, Total Amount

## Tools Used
- Python
- Google Colab
- Pandas, NumPy, Matplotlib, Seaborn

## What I Did In This Task - Step by Step

### 1. Imported Libraries and Loaded Data
- Imported pandas as pd, numpy as np, matplotlib.pyplot as plt, and seaborn as sns.
- Loaded the dataset using `pd.read_csv("retail_sales_dataset.csv")`.
- Used `df.head()` to see the first rows of the data.

### 2. Checked Data Structure and Quality
- Used `df.shape` to check total rows and columns.
- Used `df.info()` to check data types of each column.
- Used `df.isnull().sum()` to check missing values in each column.
- Result: Transaction ID - 0, Date - 0, Customer ID - 0, Gender - 0, Age - 0, Product Category - 0, Quantity - 0, Price per Unit - 0, Total Amount - 0. No missing values found.
- Used `df.describe()` to get Mean, Std, Min, 25%, 50%, 75%, Max for Quantity, Price per Unit, and Total Amount.

### 3. Monthly Sales Trend
- Converted Date column to datetime format.
- Extracted Month from Date using `df['Date'].dt.month`.
- Grouped data by Month and calculated sum of Total Amount.
- Plotted a Line Chart - Monthly Sales Trend.
- Observation: Monthly sales fluctuate noticeably across the year, showing strong seasonal pattern. Some months have sharp peaks and some months have dips.

### 4. Quarterly Sales Trend
- Extracted Quarter from Date using `df['Date'].dt.quarter`.
- Grouped data by Quarter and calculated sum of Total Amount.
- Plotted a Line Chart - Quarterly Sales Trend.
- Observation: Sales begin around 135,000 in Q1, rise to a peak near 155,000 in Q2, then drop sharply to around 85,000 in Q3, and recover in Q4. Q2 is the strongest quarter and Q3 is the weakest.

### 5. Gender Breakdown
- Used `df['Gender'].value_counts()` to count Male and Female customers.
- Plotted a Bar Chart - Gender Breakdown.
- Observation: Male and Female customers are almost equal in number. Both contribute equally to sales.

### 6. Age Group Distribution
- Created Age Groups using `pd.cut()` - 18-25, 26-35, 36-50, 50+.
- Counted customers in each age group.
- Plotted a Bar Chart - Age Group Distribution.
- Observation: Customers aged 50+ form the largest segment (340 transactions), followed by 36-50. Younger customers 18-25 are the smallest group. This shows older customers shop more.

### 7. Product Category Analysis by Quantity
- Grouped data by Product Category and calculated total Quantity.
- Plotted a Bar Chart - Top Product Categories by Quantity.
- Observation: Clothing, Beauty, and Electronics all have high quantity sales, but Clothing leads in quantity.

### 8. Top Product Categories by Revenue
- Grouped data by Product Category and calculated sum of Total Amount.
- Plotted a Horizontal Bar Chart - Top Product Categories by Revenue.
- Observation: Electronics, Clothing, and Beauty generate strong revenue right around 130,000 to 140,000 each. No single category dominates totally, all three are important for revenue.

### 9. Correlation Heatmap
- Selected only numerical columns - Age, Quantity, Price per Unit, Total Amount.
- Created correlation matrix using `.corr(numeric_only=True)`.
- Plotted Heatmap using Seaborn with annotations.
- Observation: Quantity and Total Amount have a strong positive correlation. Price per Unit also positively affects Total Amount. Age has very low correlation with sales.

### 10. Average Order Value by Product Category
- Grouped data by Product Category and calculated mean of Total Amount.
- Plotted a Bar Chart - Average Order Value by Product Category.
- Observation: Average o
