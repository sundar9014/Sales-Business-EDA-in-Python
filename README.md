# Sales Data Analysis Using Python

## Project Overview

This project focuses on analyzing sales data using Python to identify important business insights, understand customer purchasing behaviour, and discover sales trends.

The analysis combines 12 months of sales data into a single dataset, performs data cleaning and preprocessing, and uses Pandas and Matplotlib to explore sales performance, customer activity, and product purchasing patterns.

## Objectives

The main objectives of this project are:

1. Identify the best month in terms of sales revenue.
2. Find the city with the highest sales revenue.
3. Identify the best time to display advertisements to maximize the likelihood of customer purchases.
4. Discover which products are most frequently purchased together.
5. Identify the most sold products and explore possible reasons for their popularity.

## Tools and Technologies Used

- **Python** – Programming language used for data analysis.
- **Pandas** – Data cleaning, manipulation, grouping, and aggregation.
- **Matplotlib** – Data visualization and graphical representation.
- **NumPy** – Numerical computing support.
- **Jupyter Notebook** – Interactive development environment.

## Project Workflow

### 1. Data Collection and Merging
- Imported 12 monthly sales CSV files.
- Combined all monthly datasets into one DataFrame.
- Exported the combined dataset into a single CSV file.

### 2. Data Cleaning and Preprocessing
- Identified and removed missing values.
- Removed repeated header rows.
- Reset the DataFrame index.
- Converted columns into appropriate data types.
- Converted the Order Date column into datetime format.

### 3. Feature Engineering

Created additional columns to support the analysis:

- **Month:** Extracted the month from the order date.
- **Sales:** Calculated sales revenue using Quantity Ordered × Price Each.
- **City:** Extracted the city from the Purchase Address.
- **Hour:** Extracted the order hour.
- **Minute:** Extracted the order minute.

## Business Questions and Analysis

### Question 1: What was the best month for sales, and how much was earned that month?

Grouped sales data by month and calculated the total sales revenue. Used a bar chart to compare monthly sales performance.

### Question 2: Which city had the highest sales?

Extracted city names from customer purchase addresses and grouped sales revenue by city to identify the highest-performing location.

### Question 3: What time should advertisements be displayed to maximize the likelihood of customers buying products?

Extracted the hour from order timestamps and analyzed the number of orders placed during each hour using a line chart.

### Question 4: What products are most often sold together?

Identified orders containing multiple products using Order ID. Used Python's `itertools.combinations` and `collections.Counter` to find the most frequently purchased product combinations.

### Question 5: What product sold the most, and why?

Grouped products by their names and calculated the total quantity ordered for each product. Visualized the results using a bar chart to identify the most popular products.

## Key Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Aggregation using GroupBy
- Data Type Conversion
- Feature Engineering
- Customer Purchasing Behaviour Analysis
- Product Sales Analysis
- Data Visualization
- Business Insights Generation

## Project Structure

```text
Sales-Data-Analysis/
│
├── Sales_Data/
│   ├── Sales_January_2019.csv
│   ├── Sales_February_2019.csv
│   ├── ...
│   └── Sales_December_2019.csv
│
├── all_data.csv
├── Python_Analysis.ipynb
└── README.md
```

## Conclusion

This project provided practical experience in analyzing real-world sales data using Python. Through data cleaning, exploratory analysis, aggregation, and visualization, I explored monthly sales trends, city-wise revenue, customer purchasing times, frequently purchased product combinations, and product popularity.

The project helped strengthen my understanding of Python, Pandas, Matplotlib, and data-driven business analysis.

---

**Project Domain:** Data Analytics  
**Programming Language:** Python  
**Project Type:** Exploratory Data Analysis (EDA)
