# Final_Project

# Sales & E-Commerce Data Analysis using Pandas, Matplotlib, and Seaborn

## 1. Project Overview

This project focuses on analyzing an E-Commerce sales dataset using Python libraries such as Pandas, Matplotlib, Seaborn, and Plotly. The objective is to perform end-to-end Exploratory Data Analysis (EDA) to identify sales trends, customer purchasing behavior, product performance, payment preferences, and business insights that can support data-driven decision-making.

The project covers the complete analytics workflow, including data loading, preprocessing, exploratory analysis, statistical summaries, visualizations, and insight generation.

---

## 2. Tools Used

* **Pandas** – Data loading, cleaning, manipulation, and analysis
* **NumPy** – Numerical operations and calculations
* **Matplotlib** – Data visualization and plotting
* **Seaborn** – Statistical and advanced visualizations
* **Plotly** – Interactive visualizations
* **Google Colab / Jupyter Notebook** – Development environment

---

## 3. Dataset

### Source

Sample E-Commerce Sales Dataset

### Description

The dataset contains structured information related to customer orders and sales transactions.

### Key Columns

* OrderID
* Date
* CustomerID
* Product
* Quantity
* UnitPrice
* TotalPrice
* PaymentMethod
* OrderStatus
* ItemsInCart
* CouponCode
* ReferralSource

The dataset contains both categorical and numerical variables that support sales, customer, and product analysis.

---

## 4. Steps Followed

### 1. Data Loading and Initial Overview

* Imported the dataset using Pandas
* Examined dataset structure using:

  * head()
  * info()
  * describe()
  * shape
  * dtypes

### 2. Data Preprocessing

Performed data cleaning by:

* Handling missing values
* Filling missing CouponCode values with "No Coupon"
* Removing duplicate records
* Converting Date column to datetime format
* Creating derived columns:

  * Year
  * Month
  * Month_Name
  * Day

### 3. Exploratory Data Analysis (EDA)

Conducted:

* Univariate Analysis
* Bivariate Analysis
* Multivariate Analysis

Performed:

* GroupBy Analysis
* Pivot Table Analysis
* Correlation Analysis

### 4. Data Visualization

Created multiple visualizations using Matplotlib and Seaborn to identify trends and patterns.

### 5. Insight Generation

Analyzed outputs and interpreted business insights based on statistical summaries and visual findings.

---

## 5. Key Insights

* Certain products generated significantly higher revenue than others.
* Digital payment methods such as Online Payments and Credit/Debit Cards were the most preferred payment options.
* Higher purchase quantities generally resulted in higher total sales values.
* Delivered orders represented the majority of transactions, indicating strong order fulfillment performance.
* Referral sources contributed differently to customer acquisition and sales generation.
* Monthly sales showed variations that may indicate seasonal purchasing behavior.
* Product performance varied significantly across categories and sales volume.

---

## 6. Visualizations

The project includes the following visualizations:

### Univariate Analysis

* Histogram
* Count Plot
* Pie Chart
* Bar Plot
* Box Plot

### Bivariate Analysis

* Scatter Plot
* Line Plot
* Product-wise Sales Analysis

### Multivariate Analysis

* Box Plot with Hue
* Correlation Heatmap
* Pair Plot
* Violin Plot

### Additional Visualizations

* KDE Plot
* Area Plot
* Stacked Bar Chart
* Donut Chart

---

## 7. Statistical Analysis

Statistical summaries were generated using descriptive statistics to evaluate:

* Mean
* Median
* Minimum Values
* Maximum Values
* Standard Deviation
* Count

These measures helped understand customer purchasing behavior and sales distribution.

---

## 8. GroupBy, Pivot Table, and Correlation Analysis

### GroupBy Analysis

Used to summarize:

* Product-wise sales
* Quantity sold
* Payment method performance

### Pivot Table Analysis

Used to compare:

* Product sales across payment methods
* Revenue distribution across categories

### Correlation Analysis

A correlation heatmap was used to identify relationships among:

* Quantity
* UnitPrice
* TotalPrice
* ItemsInCart

---

## 9. Files Included

* ecommerce_orders_dataset.xlsx – Raw dataset
* Sales_Ecommerce_Analysis.ipynb – Complete notebook containing preprocessing, EDA, and visualizations
* README.md – Project documentation

---

## 10. How to Use

1. Open the notebook using Google Colab or Jupyter Notebook.
2. Mount Google Drive or upload the dataset.
3. Run all cells sequentially.
4. Review preprocessing, EDA, statistical analysis, and visualizations.
5. Explore additional business insights by modifying the analysis.

---

## 11. Conclusion

This project successfully demonstrated the complete data analytics workflow using Python. Through data preprocessing, exploratory analysis, statistical summaries, and visualizations, meaningful insights were derived regarding sales performance, customer behavior, product demand, and payment preferences.

The analysis highlighted important business trends and revealed opportunities for improving sales strategies, customer engagement, inventory planning, and marketing effectiveness. The findings demonstrate how data analytics can support informed decision-making and contribute to business growth.

Overall, this project fulfills all requirements of the Data Analytics Final Project by incorporating data cleaning, exploratory data analysis, statistical summaries, GroupBy and Pivot Table analysis, correlation analysis, and multiple visualizations to generate actionable business insights.
