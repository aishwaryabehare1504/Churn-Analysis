# 📊 Customer Churn Analysis (Python | SQL | Data Analytics)

📂 **GitHub Repository:** https://github.com/aishwaryabehare1504/Churn-Analysis

---

## 📋 Project Overview

A Customer Churn Analysis project built using Python, SQL, Pandas, NumPy, Matplotlib, and Seaborn to clean, transform, analyze, and visualize customer subscription data.

💡 This project demonstrates practical data analytics skills including data cleaning, SQLite database integration, SQL operations, feature engineering, exploratory data analysis, business KPI calculation, customer churn analysis, correlation analysis, and data visualization.

### It allows:

- Analyze customer churn and retention
- Calculate important business KPIs
- Identify churn patterns across different plans and states
- Analyze customer complaints and escalations
- Calculate revenue at risk from churned customers
- Create customer churn risk categories
- Visualize churn trends and customer behavior
- Work with customer data stored in SQLite databases
- Export processed data into CSV format

---

## 🏗️ Project Workflow

### 🔹 Database Integration

- Connected Python with SQLite using `sqlite3`
- Retrieved tables from SQLite databases
- Loaded database tables into Pandas DataFrames
- Performed SQL operations for data analysis

### 🔹 Data Cleaning

- Renamed columns
- Removed unnecessary columns
- Converted date columns to datetime format
- Standardized categorical values
- Handled missing country values using state-country mapping
- Removed duplicate customer support records
- Prepared datasets for analysis

### 🔹 Feature Engineering

- Created `churn_flag`
- Created `complaint_count`
- Calculated customer tenure
- Created `churn_risk` categories
- Encoded categorical variables for correlation analysis

### 🔹 Data Analysis

- Churn rate
- Retention rate
- Churn by plan type
- Average Revenue Per User (ARPU)
- Average customer tenure
- Revenue at risk
- Escalation rate
- Average complaints per user
- Escalation vs churn relationship
- Monthly churn trends
- Churn rate by state
- Pivot table analysis
- Correlation analysis

---

## 🚀 Features

- Customer churn analysis
- Customer retention analysis
- SQLite database integration
- SQL data extraction
- Data cleaning with Pandas
- Feature engineering
- Business KPI calculation
- Revenue-at-risk analysis
- Customer complaint analysis
- Escalation analysis
- Customer churn risk classification
- Correlation analysis
- Data visualization
- CSV data export
- Jupyter Notebook-based analysis

---

## 📊 Key KPIs

### 📌 Churn Rate

Measures the percentage of customers who have churned.

### 📌 Retention Rate

Measures the percentage of customers who remain active.

### 📌 Churn by Plan Type

Compares customer churn across different subscription plans such as Basic, Standard, and Premium.

### 📌 ARPU

Calculates Average Revenue Per User based on monthly customer charges.

### 📌 Average Customer Tenure

Calculates the average duration customers have remained subscribed.

### 📌 Revenue at Risk

Measures monthly revenue associated with customers who have churned.

### 📌 Escalation Rate

Measures the percentage of customers associated with escalated support cases.

### 📌 Average Complaints Per User

Calculates the average number of complaints associated with each customer.

### 📌 Escalation vs Churn

Analyzes the relationship between customer escalations and churn.

---

## 📈 Data Visualization

The project uses Matplotlib and Seaborn to create visualizations for identifying customer behavior and churn patterns.

### Visualizations include:

- Monthly churn trend
- Churn rate by plan type
- Churn by state
- Correlation heatmap
- Pair plot
- Categorical comparisons
- Customer churn risk analysis
- Customer and subscription-related comparisons

---

## 🧮 Feature Engineering

### Churn Flag

Customers are classified as churned when their cancellation date is available.

    df_db_subscription['churn_flag'] = np.where(
        df_db_subscription['cancellation_date'].notna(),
        1,
        0
    )

### Churn Risk

Customers are categorized based on their churn score.

    Churn Score < 50       → Low Risk
    50 ≤ Churn Score < 70  → Medium Risk
    Churn Score ≥ 70       → High Risk

---

## 📁 Project Structure

    Churn-Analysis/
    │
    ├── churn_analysis.ipynb
    ├── exported_churn_data.csv
    ├── customer_churn.db
    ├── test_database.sqlite
    └── README.md

---

## ⚙️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQL
- SQLite
- Jupyter Notebook

---

## 🗄️ Database

The project uses SQLite databases for storing and analyzing customer-related data.

### Main Database

    customer_churn.db

Used for customer, subscription, and support-related analysis.

### Test Database

    test_database.sqlite

Used to demonstrate SQLite database creation, table creation, and data insertion using Python.

---

## 🔧 Data Processing Pipeline

    Load Data from SQLite
            ↓
    Inspect Tables and Columns
            ↓
    Clean Customer Data
            ↓
    Clean Subscription Data
            ↓
    Clean Support Data
            ↓
    Handle Missing Values
            ↓
    Remove Duplicates
            ↓
    Merge Datasets
            ↓
    Create Analytical Features
            ↓
    Calculate Business KPIs
            ↓
    Perform Exploratory Data Analysis
            ↓
    Create Visualizations
            ↓
    Export Processed Dataset

---

## 📤 Exported Dataset

The processed analytical dataset is exported as:

    exported_churn_data.csv

The exported dataset can be used for further analysis, visualization, or future machine learning applications.

---

## 💡 SQL Operations

The project demonstrates SQL and SQLite operations including:

- Retrieving database tables
- Inspecting database structures
- Creating tables
- Inserting records
- Reading data using SQL
- Loading SQL results into Pandas
- Working with SQLite through Python

Example:

    SELECT name
    FROM sqlite_master
    WHERE type = 'table';

---

## 🔍 Challenges

The project addresses several practical data analytics challenges:

- Connecting Python with SQLite databases
- Cleaning customer and subscription data
- Handling missing values
- Standardizing inconsistent categorical data
- Converting date columns into datetime format
- Removing duplicate support records
- Combining multiple customer-related datasets
- Creating meaningful churn-related features
- Encoding categorical variables for correlation analysis
- Calculating business-focused KPIs
- Identifying patterns through data visualization

---

## 📈 Future Enhancements

- Build an interactive Power BI dashboard
- Add machine learning-based churn prediction
- Implement customer segmentation
- Add automated KPI reporting
- Perform deeper customer behavior analysis
- Build an interactive churn monitoring dashboard
- Deploy the analysis as an interactive web application

---

## 🤝 Contributing

📌 This project is built for learning and demonstration purposes.

Currently, contributions are not open. However, suggestions and feedback are welcome.

---

## 📄 License

This project is for learning and demonstration purposes only.

---

## 🔗 Connect

- 💻 GitHub: https://github.com/aishwaryabehare1504
- 📊 Churn Analysis Repository: https://github.com/aishwaryabehare1504/Churn-Analysis
- 💼 LinkedIn: https://www.linkedin.com/in/aishwarya-behare-45191b307/
- 📧 Email: aishwaryabehare@gmail.com

---

## ❤️ Built With

Python + Pandas + NumPy + SQL + SQLite + Matplotlib + Seaborn 📊
