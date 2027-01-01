# OIBSIP — Data Analytics Internship

Data Analytics internship projects completed under **AICTE OIB-SIP (Oasis Infobyte)** by **Radhika Gopinath Gagare**.

- **GitHub:** https://github.com/radhikagagare1681-netizen
- **LinkedIn:** https://www.linkedin.com/in/radhika-gagare-31272a30a

## Folders & What Was Done

| Folder | Source Notebook | Work Done (Confirmed) |
| :--- | :--- | :--- |
| `Radhika_Task_1` | `Task_1_Retail_Sales_Analysis_.ipynb` | Retail Sales Exploratory Data Analysis (EDA) notebook uploaded. |
| `Radhika_Task_2` | `Task_2_Customer_Segmentation_Clean.ipynb` | Customer Segmentation & cleaned data workflow notebook uploaded. |
| `Radhika_Task_3` | `Task_3_Data_Cleaning_.ipynb` | Data cleaning and preprocessing notebook uploaded. |
| `Radhika_Level_2_Task_1` | `House_Price_Prediction_.ipynb` | House price prediction (`SalePrice`) pipeline: library imports, dataset loading (`train.csv`), missing value handling & dropping `Id`, EDA (`SalePrice` distribution & top numeric correlations), feature selection & one-hot encoding (`Neighborhood`, `MSZoning`), 80/20 train-test split, Linear Regression training/evaluation (`MSE`, `RMSE`, `R²`), diagnostic/residual plots & feature coefficients, and comparison with Ridge (`alpha=10.0`) and Lasso (`alpha=100.0`). |

## Tech Stack
- **Python:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`
- **Machine Learning:** `scikit-learn` (`train_test_split`, `StandardScaler`, `LinearRegression`, `Ridge`, `Lasso`, `mean_squared_error`, `r2_score`)
- **Environment:** Jupyter Notebook / VS Code

## Outputs & Images Note
Saved cell outputs (charts, tables, and metrics) are inside each `.ipynb` file rather than separate image files in this repository. To view the generated plots directly on GitHub:
1. Open the respective `.ipynb` file inside its folder.
2. Ensure the notebook was saved with executed outputs (for `House_Price_Prediction_.ipynb`, plots include `SalePrice` histogram, top-10 correlation heatmap, Actual vs. Predicted scatter, and Residuals vs. Predicted plot).

## How to Run
1. Open the required folder and launch its `.ipynb` notebook in VS Code or Jupyter Notebook.
2. Place the matching CSV dataset in the expected working directory (or update the path in the load cell).
3. Run cells sequentially from top to bottom.
