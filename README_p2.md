# Exploratory Data Analysis (EDA) for Data Science

This project demonstrates a comprehensive EDA workflow on the **Diabetes** (regression) and **Iris** (classification) datasets. 

## 🎯 Project Objective
The goal is to improve a Linear Regression model's performance purely through data preprocessing and EDA insights—without changing the model's hyperparameters.

## 🛠️ Key Features
- **Missing Value Handling**: Experimented with dropping rows vs. mean/median imputation.
- **Feature Engineering**: One-Hot Encoding for categorical variables.
- **Statistical Analysis**: Used Shapiro-Wilk tests for normality.
- **Data Transformation**: Applied Log transformations to skewed features.
- **Outlier Removal**: Targeted top 0.1% extreme values to improve model generalization.
- **Visualizations**: Histograms, Boxplots, Heatmaps, and Class-aware Pair plots.

## 📈 Results (Diabetes Dataset)
| Step | Strategy | RMSE |
| :--- | :--- | :--- |
| 1 | Baseline (Drop Rows) | 56.03 |
| 2 | Mean Imputation | 55.73 |
| 3 | Median Imputation | 55.73 |
| 4 | Median + Log(s3) | 55.54 |
| 5 | Median + Log(s3) + Outlier Removal | **55.37** |

## 🚀 How to Run
1. Clone the repo: `git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Open `eda_project.ipynb` in Jupyter Notebook or VS Code.