# Oasis Infobyte — Data Analytics Internship

A collection of completed **Data Analytics** and **Machine Learning** projects for the **Oasis Infobyte** internship (**Level 1: Tasks 1–4** | **Level 2: Tasks 1–2**).

## Projects Overview

| Level | Task | Project | Key Focus |
| :--- | :--- | :--- | :--- |
| Level 1 | Task 1 | EDA on Retail Sales Data | Trend analysis, demographics & business insights |
| Level 1 | Task 2 | Customer Segmentation Analysis | RFM features, K-Means clustering & Elbow Method |
| Level 1 | Task 3 | Cleaning Data | Quality report, imputation, outliers & standardization |
| Level 1 | Task 4 | Sentiment Analysis | Text preprocessing, TF-IDF & multi-model classification |
| Level 2 | Task 1 | House Price Prediction | Linear, Ridge & Lasso Regression with diagnostics |
| Level 2 | Task 2 | Wine Quality Prediction | Multi-class classification (RF, SGD, SVC) |

## Level 1

### Task 1: EDA on Retail Sales Data
- **Dataset:** `retail_sales_dataset.csv`
- **File:** `Task_1_Retail_Sales_Analysis.ipynb`
- **Work Done:** Checked shape, dtypes, and nulls; computed descriptive stats (mean, median, mode, std); plotted monthly/quarterly trends, gender & age-group distributions, category-level sales, correlation heatmap, and day-of-week/AOV visuals.
- **Key Insights:**
  - Quarterly sales peak in **Q2**, dip in **Q3**, and recover in **Q4**.
  - **50+** is the largest customer segment (~290 orders); gender is nearly balanced.
  - **Clothing** leads unit volume (800+ units); `Price per Unit` strongly correlates with `Total Amount` (**r = 0.91**).
- **Recommendations:** Keep Clothing well-stocked, target loyalty offers at the 50+ segment, and run Q3 promotions.

### Task 2: Customer Segmentation Analysis
- **Work Done:** Inspected and cleaned customer transaction data, engineered behavioral features (**RFM** — Recency, Frequency, Monetary), standardized data using `StandardScaler`, and applied **K-Means clustering** with the **Elbow Method** to find optimal `K`.
- **Evaluation:** Visualized clusters with scatter plots, profiled mean feature values per cluster, plotted customer counts per segment, and outlined targeted marketing actions for each group.

### Task 3: Cleaning Data
- **Work Done:** Built a data quality report (nulls, duplicates, dtype issues, range anomalies), handled missing values with documented strategies, removed duplicates, standardized inconsistent formatting/dates, detected outliers using IQR/Z-score, and corrected column data types.
- **Deliverable:** Included a *before vs. after* summary table and exported the cleaned dataset as a new CSV file.

### Task 4: Sentiment Analysis
- **Work Done:** Inspected class distribution (positive/negative/neutral), built a text preprocessing pipeline (lowercasing, punctuation/stopword removal, tokenization, stemming/lemmatization), and extracted features using **TF-IDF Vectorizer**.
- **Modeling:** Trained and compared **Naive Bayes** and secondary classifiers (SVM/Logistic Regression/LSTM) on an 80/20 split using accuracy, precision, recall, F1-score, and confusion matrices.

## Level 2

### Task 1: Predicting House Prices with Linear Regression
- **Dataset:** `train.csv` (1,460 rows, 81 columns; 260 encoded features after One-Hot Encoding)
- **Split:** 80/20 (`1,168` train / `292` test)
- **File:** `Level_2_Task_1_House_Prices.ipynb`

| Model | MSE | RMSE | R² |
| :--- | :---: | :---: | :---: |
| Linear Regression | 6.9037e+09 | 83,088.77 | 0.0999 |
| **Ridge (Bonus)** | **1.1819e+09** | **34,378.19** | **0.8459** |
| Lasso (Bonus) | 1.2248e+09 | 34,996.63 | 0.8403 |

- **Key Finding:** L2 regularization (**Ridge**) stabilized predictions across sparse One-Hot columns and outperformed unregularized Linear Regression.
- **Diagnostics:** Actual vs. Predicted scatter plot, residual plot, and top positive/negative coefficient analysis.

### Task 2: Wine Quality Prediction
- **Dataset:** `WineQT.csv` (binned into 3 classes: **Low ≤ 4**, **Medium 5–6**, **High ≥ 7**)
- **Split:** Stratified 80/20 (`914` train / `229` test; Medium 945, High 159, Lo
