# Level 1 - Task 2 - Customer Segmentation

## Overview
This project is a part of my Data Analytics Internship at Oasis Infobyte (OIBSIP).
In this task, customers are segmented using RFM Analysis and K-Means Clustering.

## Dataset Used
- File Name: data.csv
- Loaded using: pd.read_csv("data.csv", encoding='latin1')

### Columns in Dataset:
1. InvoiceNo - object
2. StockCode - object
3. Description - object
4. Quantity - int64
5. InvoiceDate - object
6. UnitPrice - float64
7. CustomerID - float64
8. Country - object

## Tools Used
- Python
- Google Colab
- Pandas, NumPy, Matplotlib, Seaborn
- Scikit-learn - StandardScaler, KMeans

## Steps Done in Notebook

### 1. Load and Check Data
- print(df.shape)
- print(df.dtypes)
- print(df.isnull().sum())
- df.head()

### 2. Missing Values - As per df.isnull().sum() in notebook
- InvoiceNo - 0
- StockCode - 0
- Description - 1454
- Quantity - 0
- InvoiceDate - 0
- UnitPrice - 0
- CustomerID - 135080
- Country - 0

### 3. Data Cleaning
- df = df.dropna(subset=['CustomerID'])
- df = df.drop_duplicates()
- df = df[~df['InvoiceNo'].astype(str).str.startswith('C')]
- df = df[(df['Quantity'] > 0) & (df['UnitPrice'] > 0)]
- df['InvoiceDate'] = pd.to_datetime(df['InvoiceDate'])
- df['CustomerID'] = df['CustomerID'].astype(int)

### 4. Feature Engineering
- df['TotalPrice'] = df['Quantity'] * df['UnitPrice']

### 5. RFM Analysis
- snapshot_date = df['InvoiceDate'].max() + pd.Timedelta(days=1)
- RFM created by groupby('CustomerID'):
- Recency = (snapshot_date - max InvoiceDate).days
- Frequency = nunique of InvoiceNo
- Monetary = sum of TotalPrice
- rfm.describe() and rfm.head() are shown in notebook.

### 6. Scaling
- X = rfm[['Recency', 'Frequency', 'Monetary']]
- scaler = StandardScaler()
- rfm_scaled = scaler.fit_transform(X)

### 7. Elbow Method
- wcss calculated for K = 1 to 10 using KMeans
- Elbow Method chart plotted - Number of Clusters vs Inertia
- Observation written in notebook: Elbow at K = 4, where inertia starts to level off.

### 8. K-Means Clustering
- kmeans = KMeans(n_clusters=4, random_state=42, n_init=10)
- rfm['Cluster'] = kmeans.fit_predict(rfm_scaled)

### 9. Cluster Visualization
- Scatter plot: Recency vs Monetary
- Scatter plot: Frequency vs Monetary

### 10. Cluster Profile
- profile = rfm.groupby('Cluster')[['Recency', 'Frequency', 'Monetary']].mean().round(2)
- cluster_summary['Customer_Count'] = rfm['Cluster'].value_counts().sort_index()
- Customers per Cluster bar chart plotted.

## Files in This Folder
- Task_2_Customer_Segmentation.ipynb
- README.md

## Author
Radhika Gagare
OIBSIP - Data Analytics Internship
