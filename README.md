# TASK 1 - EDA on Retail Sales Data

## Objective
To perform Exploratory Data Analysis (EDA) on a Retail Sales Dataset to understand sales patterns, customer behaviour and business insights.

## Dataset
- File: `retail_sales_dataset.csv`
- Columns: Transaction ID, Date, Customer ID, Gender, Age, Product Category, Quantity, Price per Unit, Total Amount

## What I Did

### 1. Data Loading & Inspection
- Loaded the dataset using Pandas
- Checked `shape`, `df.head()`, `df.dtypes`, `df.isnull().sum()`
- No missing values found

### 2. Descriptive Statistics
- Calculated mean, median, mode, std for Age, Quantity, Price per Unit, Total Amount
- Example: Avg Age ~ 41, Avg Quantity ~ 2.5, Avg Total Amount ~ 456

### 3. Time Series Analysis
- Monthly Sales Trend (Line Chart)
- Quarterly Sales Trend (Line Chart)
- Observation: Monthly sales fluctuate across the year. Quarterly sales peak in Q2, drop in Q3 and rise again in Q4

### 4. Customer Demographics
- Gender Breakdown (Bar Chart) - Male and Female transactions are nearly balanced
- Age Group Distribution - 50+ age group is the largest segment (nearly 290 transactions)

### 5. Product Analysis
- Revenue by Product Category - Electronics, Clothing, Beauty (no sub-SKU column in CSV)
- Top Product Categories by Quantity - Clothing leads (800+ units), followed by Electronics and Beauty
- Top Product Categories by Revenue - Clothing leads overall volume/revenue trend

### 6. Correlation Heatmap
- Correlation heatmap of all numerical variables
- Price per Unit shows strong positive correlation (0.91) with Total Amount
- Quantity shows moderate positive correlation with Total Amount

### 7. Additional Visualisation
- Sales by Day of Week - Sales are fairly steady across the week, slightly higher on Thursday
- Average Order Value by Product Category and Gender

## Conclusion / Business Recommendations
1. Focus on Clothing - it has the highest units sold
2. 50+ age group are the main customers, plan offers for them
3. Sales drop in Q3, run discounts / promotions during that period

## Tech Stack
Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook

## File
- `Task_1_Retail_Sales_Analysis.ipynb`
