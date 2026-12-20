# Retail Sales Data Analysis – Exploratory Data Analysis (EDA)

## 1. Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a Retail Sales Dataset using Python.

The main objective is to analyse retail transaction data, understand customer purchasing behaviour, identify sales patterns, and explore product category performance through data analysis and visualisation.

This project was completed as part of the Oasis Infobyte Data Analytics Internship.

## 2. Internship Details

- **Organization:** Oasis Infobyte
- **Internship Track:** Data Analytics
- **Project:** Level 1 – EDA on Retail Sales Data
- **Task:** Exploratory Data Analysis

## 3. Technologies and Libraries Used

- **Python 3.13** – Programming language
- **Pandas** – Data loading, cleaning and manipulation
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualisation
- **Seaborn** – Statistical data visualisation
- **Jupyter Notebook** – Interactive data analysis

## 4. Dataset Description

The project uses a retail sales dataset containing transaction and customer information.

The dataset includes the following columns:

| Column | Description |
|---|---|
| Transaction ID | Unique transaction identifier |
| Date | Date of transaction |
| Customer ID | Customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Product Category | Category of purchased product |
| Quantity | Number of items purchased |
| Price per Unit | Price of one item |
| Total Amount | Total transaction amount |

## 5. Project Workflow

### Step 1: Data Loading
Imported the required Python libraries and loaded the CSV dataset using Pandas.

### Step 2: Data Exploration
- Displayed the first five records.
- Checked the dataset dimensions.
- Examined column names and data types.
- Generated descriptive statistical summaries.

### Step 3: Data Cleaning
- Checked for missing values.
- Identified duplicate records.
- Converted the Date column into datetime format.
- Removed duplicate records.
- Handled missing values.

### Step 4: Exploratory Data Analysis
Analysed the dataset to understand:
- Overall sales performance.
- Product category sales.
- Gender-wise sales performance.
- Customer age distribution.
- Monthly sales trends.
- Customer purchasing behaviour.

### Step 5: Data Visualisation
Created the following visualisations:

1. Total Sales by Product Category – Bar Chart
2. Total Sales by Gender – Bar Chart
3. Customer Age Distribution – Histogram
4. Monthly Sales Trend – Line Chart
5. Sales Contribution by Product Category – Pie Chart
6. Correlation Heatmap

### Step 6: Additional Analysis
- Calculated average spending by gender.
- Analysed sales across different age groups.
- Identified popular product categories based on quantity sold.
- Examined correlations between numerical variables.

## 6. Key Insights

The analysis focuses on identifying:

- Product categories contributing the most and least to total sales.
- Differences in sales performance across genders.
- Customer age groups with higher purchasing activity.
- Monthly sales variations and trends.
- Relationships between numerical variables such as age, quantity, price and total amount.

Refer to the Jupyter Notebook for the calculated results and corresponding visualisations.

## 7. Project Structure

```text
DataAnalytics-L1-EDARetailSales/
│
├── retail_sales_analysis.ipynb
├── dataset.csv
├── README.md
└── screenshots/
    ├── dataset.png
    ├── cleaning.png
    ├── category_sales.png
    ├── gender_sales.png
    ├── age_distribution.png
    ├── monthly_sales.png
    └── correlation.png
```

## 8. Conclusion

This project provided practical experience in performing Exploratory Data Analysis using Python.

The dataset was explored, cleaned and analysed to understand retail sales performance and customer purchasing patterns. Different statistical techniques and visualisations were used to identify trends and relationships within the data.

The project demonstrates how data analysis can help businesses understand customer preferences, evaluate product performance and support data-driven decision-making.

## 9. Skills Gained

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Manipulation using Pandas
- Numerical Analysis using NumPy
- Data Visualisation
- Statistical Analysis
- Python Programming

## 10. Author

**Aaditi Shedge**

GitHub: [aditishedge18](https://github.com/aditishedge18)

**Project Repository:**  
[DataAnalytics-L1-EDARetailSales](https://github.com/aditishedge18/DataAnalytics-L1-EDARetailSales)
