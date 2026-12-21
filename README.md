# 📊 Data Profiler
### Data Preprocessing and Feature Engineering using Python

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-purple?style=for-the-badge&logo=pandas" />
  <img src="https://img.shields.io/badge/NumPy-Numerical%20Computing-blue?style=for-the-badge&logo=numpy" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter" />
</p>

---

## 📌 Project Overview

Data Profiler is a Data Science project focused on **Data Preprocessing, Data Cleaning, Exploratory Data Analysis (EDA), and Data Profiling**.

The project analyzes customer purchase behavior data collected from different sources and prepares the dataset for machine learning applications.

The main objective is to understand customer data, identify patterns, handle data quality issues, and generate an automated profiling report.

## 🎯 Project Objectives

- Understand and analyze customer purchase behavior.
- Import datasets from CSV, JSON, SQL, and API sources.
- Perform data cleaning and preprocessing.
- Identify missing values and duplicate records.
- Perform Univariate, Bivariate, and Multivariate Analysis.
- Generate visualizations to identify data patterns.
- Create an automated Pandas Profiling Report.
- Frame a Machine Learning problem for customer churn prediction.

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Jupyter Notebook | Development Environment |
| Pandas | Data Manipulation |
| NumPy | Numerical Operations and Tensors |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| YData Profiling | Automated Data Profiling |
| SQLite | Database Operations |
| JSON | Data Handling |
| API | Data Acquisition |

## 📂 Project Structure

```text
Data-Profiler-Project/
│
├── Dataset/
│   ├── customer_data.csv
│   ├── customer_data.json
│   └── customer_data.db
│
├── Data_Profiler_Project.ipynb
│
├── Customer_Profiling_Report.html
│
├── Customer_Data.png
├── Distribution_Of_Customer_Age.png
├── Distribution_Of_Customer_Income.png
├── Distribution_Of_Customer_Purchase.png
├── Gender vs Purchases.png
├── Pair Plots.png
│
└── README.md
```

## 📊 Project Implementation

### Part A: Fundamentals

- Introduction to Data Analysis.
- Steps involved in a Data Science Project.
- Machine Learning Problem Statement.
- Understanding Tensors using NumPy.

### Part B: Data Acquisition

Data was imported from different sources:

- CSV file using Pandas.
- JSON file using Pandas.
- SQL database using SQLite.
- Customer-related information using an API.

### Part C: Data Understanding & Cleaning

- Dataset exploration using `head()`, `info()`, and `describe()`.
- Identification of missing values.
- Identification of duplicate records.
- Handling missing data.
- Correction of data types.
- Removal of irrelevant columns.

### Part D: Exploratory Data Analysis (EDA)

**1. Univariate Analysis**
- Distribution of Customer Age.
- Distribution of Customer Income.
- Distribution of Customer Purchases.

**2. Bivariate Analysis**
- Relationship between Gender and Purchases.
- Relationship between Income and Churn.

**3. Multivariate Analysis**
- Correlation Heatmap.
- Pair Plots to identify feature interactions.

### Part E: Data Profiling

Generated an automated profiling report using YData Profiling.

The report includes:

- Missing Values.
- Descriptive Statistics.
- Correlations.
- Potential Data Quality Warnings.

## 📸 Project Screenshots & Visualizations

### Customer Dataset

![Customer Dataset](Customer_Data.png)

### Univariate Analysis

**Customer Age Distribution**

![Age Distribution](Distribution_Of_Customer_Age.png)

**Customer Income Distribution**

![Income Distribution](Distribution_Of_Customer_Income.png)

**Customer Purchase Distribution**

![Purchase Distribution](Distribution_Of_Customer_Purchase.png)

### Bivariate Analysis

**Gender vs Purchases**

![Gender vs Purchases](Gender%20vs%20Purchases.png)

### Multivariate Analysis

**Pair Plot**

![Pair Plot](Pair%20Plots.png)

### Automated Data Profiling Report

[📄 View Customer Data Profiling Report](https://yashraj-datascience-ml.github.io/Data-Profiler-Project/Customer_Profiling_Report.html)

## 🤖 Machine Learning Problem Statement

**Customer Churn Prediction**

The objective is to predict whether a customer will leave the company based on their purchasing behavior.

- **Problem Type:** Supervised Learning
- **Learning Task:** Binary Classification
- **Target Variable:** Churn (Yes/No)

## 📈 Expected Outcomes

- Practical understanding of data acquisition from multiple sources.
- Improved knowledge of data cleaning and preprocessing.
- Understanding of customer purchase patterns.
- Visualization of relationships between variables.
- Automated data profiling and data quality analysis.
- Preparation of data for machine learning applications.

## 🚀 How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/Yashraj-datascience-ml/Data-Profiler-Project.git
```

**Step 2:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn ydata-profiling
```

**Step 3:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 4:** Open `Data_Profiler_Project.ipynb` and execute the notebook cells in order.

## 👨‍💻 Author

**Data Profiler Project**

Developed as part of the Data Preprocessing and Feature Engineering practical project.

---

<p align="center">
  <b>Thank You for Visiting My Project!</b><br>
  Made with Python and ❤️
</p>
