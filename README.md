# Pandas E-Commerce Sales Analysis

## 📖 Overview

This project involves a comprehensive analysis of an e-commerce dataset using Python's Pandas library. The primary goal is to explore the data, clean it, and derive meaningful insights by answering key business questions. The entire analysis workflow, from data inspection to final insights, is documented in the `E-Commerce-Sales-Analysis-Project.ipynb` Jupyter Notebook.

---

## 📊 Analysis Workflow

The analysis was conducted in several structured steps:

1.  **Data Inspection:** Loaded four separate CSV files (`orders.csv`, `products.csv`, `suppliers.csv`, `users.csv`) and examined their structure, data types, and null values.
2.  **Data Cleaning:** Performed essential cleaning tasks such as renaming columns, handling missing values, and converting data types (e.g., changing the `order_date` column to a proper datetime format).
3.  **Data Merging:** Combined the separate datasets into a single, unified DataFrame to facilitate comprehensive analysis.
4.  **Filtering & Analysis:** Queried the data to answer specific business questions and used `groupby()` and `pivot_table()` to aggregate data.
5.  **Validation:** Ensured data integrity by checking for duplicates and confirming that critical columns were free of missing values.

---

## 💡 Key Findings

* **Top Revenue-Generating City:** The analysis revealed that **Pune** is the city with the highest total revenue.
* **Best-Selling Products:** The **Laptop** and **Phone** are the top products by total quantity sold.
* **Sales Insights:** The pivot table shows the total revenue for each product category broken down by city, highlighting which product lines are most successful in which regions.

---

## 💻 Technologies Used

* **Python**
* **Pandas:** For data manipulation and analysis.
* **Jupyter Notebook:** For interactive coding and documentation.
* *(Optional: Add Matplotlib & Seaborn if you add visualizations)*

---

## 🚀 Setup and Usage

To run this analysis on your local machine, follow these steps:

1.  **Clone the repository:**
    ```sh
    git clone [https://github.com/ishwar3917/Pandas-E-Commerce-Analysis.git](https://github.com/ishwar3917/Pandas-E-Commerce-Analysis.git)
    ```
2.  **Navigate to the project directory:**
    ```sh
    cd Pandas-E-Commerce-Analysis
    ```
3.  **Install the required libraries:**
    ```sh
    pip install -r requirements.txt
    ```
4.  **Launch Jupyter Notebook:**
    ```sh
    jupyter notebook
    ```
5.  Open the `E-Commerce-Sales-Analysis-Project.ipynb` file to view and run the analysis.