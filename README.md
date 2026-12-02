# 📊 Retail Sales Analytics

## 📌 Project Overview

Retail Sales Analytics is a Data Cleaning and Visualization project developed as part of my internship at **Thiranex**.

The project transforms raw retail transaction data into meaningful business insights using Python, data cleaning, preprocessing, feature engineering, exploratory data analysis and visualization.

## 🎯 Project Objectives

- Clean and preprocess raw retail sales data.
- Handle missing values and duplicate records.
- Detect outliers using the IQR method.
- Implement an ETL pipeline.
- Analyse business performance using KPIs.
- Develop a retail sales dashboard.
- Generate meaningful business insights.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Development and analysis |
| Git & GitHub | Version control |

## 📂 Dataset

The dataset contains retail transaction information, including customer details, product categories, prices, quantities and payment methods.

- Original records: 12,575
- Original columns: 11
- Cleaned records: 11,971
- Incomplete transactions separated: 604

**Dataset Source:** [Kaggle – Retail Store Sales Dataset](https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning)

## ⚙️ Project Workflow

```
Raw Retail Dataset
        ↓
Data Exploration
        ↓
Data Cleaning
        ↓
Outlier Detection
        ↓
Feature Engineering
        ↓
Business KPI Analysis
        ↓
Data Visualization
        ↓
Sales Dashboard
        ↓
Cleaned Dataset
```

## 🧹 Data Cleaning and Preprocessing

- Identified missing values and duplicate records.
- Recovered missing prices using quantity and total spending.
- Recovered 609 missing product names using category and price relationships.
- Separated 604 incomplete transactions for further investigation.
- Classified missing discount information as Unknown.
- Applied IQR-based outlier detection.
- Preserved potentially genuine high-value transactions.

## 🔄 ETL Pipeline

### Extract

Loaded the raw CSV dataset using Pandas.

### Transform

Performed data cleaning, missing value handling, feature engineering, outlier detection and data validation.

### Load

Exported the processed dataset into a cleaned CSV file and stored incomplete transactions separately.

## 📈 Key Performance Indicators

- Total Revenue
- Total Transactions
- Unique Customers
- Total Quantity Sold
- Average Order Value
- Best-Selling Products
- Revenue by Category

## 📉 Data Visualizations

- Revenue by Category — Bar Chart
- Payment Method Distribution — Pie Chart
- Monthly Revenue Trend — Line Chart
- Sales Distribution — Histogram
- Correlation Heatmap
- Top-Selling Products — Bar Chart
- Outlier Detection — Boxplot

## 📊 Retail Sales Dashboard

![Retail Sales Dashboard](visualizations/sales_dashboard.png)

## 💡 Key Business Insights

- Butchers generated the highest revenue among all product categories.
- Milk Products generated the lowest revenue.
- Furniture recorded the highest number of transaction records.
- Monthly sales analysis helps identify revenue trends.
- Product performance analysis supports inventory planning.
- Payment method analysis helps understand customer preferences.

## 📁 Project Structure

```
Retail-Sales-Analytics/
│
├── data/
│   ├── retail_store_sales.csv
│   ├── cleaned_retail_sales.csv
│   └── incomplete_transactions.csv
│
├── visualizations/
│   ├── revenue_by_category.png
│   └── sales_dashboard.png
│
├── retail_sales_analysis.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

Dataset CSV files are excluded from the GitHub repository. Download the original dataset from Kaggle before running the project.

## 🚀 Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/rupeshholkar27-cell/Retail-Sales-Analytics.git
```

### 2. Navigate to the project directory

```bash
cd Retail-Sales-Analytics
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Download the dataset

Create a `data` folder and place the downloaded dataset inside it as `retail_store_sales.csv`.

### 5. Launch Jupyter Notebook

```bash
python -m notebook
```

### 6. Run the project

Open `retail_sales_analysis.ipynb` and execute all cells sequentially.

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Python programming
- Data cleaning and preprocessing
- Pandas and NumPy
- ETL pipeline implementation
- Exploratory data analysis
- Feature engineering
- Data visualization
- Business analytics
- Git and GitHub

## 🔮 Future Enhancements

- Develop an interactive dashboard using Streamlit.
- Automate the ETL pipeline.
- Integrate a SQL database.
- Implement sales forecasting using machine learning.
- Deploy the dashboard to a cloud platform.

## 🎓 Internship Details

**Organization:** Thiranex

**Project:** Data Cleaning and Visualization

This project was developed as part of my internship at Thiranex to gain hands-on experience in data analytics, data engineering and real-world data processing.

## 👨‍💻 Author

**Rupesh Holkar**

B.E. Student | M.S. Ramaiah Institute of Technology

Aspiring Data Engineer | Data Science and AI/ML Enthusiast

**GitHub:** [rupeshholkar27-cell](https://github.com/rupeshholkar27-cell)

---

⭐ If you find this project useful, consider starring the repository.
