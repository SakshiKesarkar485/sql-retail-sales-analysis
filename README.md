# 🛒 SQL Retail Sales Analysis Project

## 📌 Project Overview

This project focuses on analyzing retail sales data using **SQL** to extract meaningful business insights.
The analysis includes data cleaning, exploration, and answering real-world business questions such as customer behavior, sales trends, category performance, and peak sales time.

The project demonstrates strong command over:

* SQL queries
* Data cleaning
* Aggregations
* Window functions
* Business analysis logic

---

## 🗂️ Dataset Description

The dataset contains transactional retail sales data with the following fields:

| Column Name    | Description                    |
| -------------- | ------------------------------ |
| transaction_id | Unique ID for each transaction |
| sale_date      | Date of sale                   |
| sale_time      | Time of sale                   |
| customer_id    | Unique customer identifier     |
| gender         | Gender of customer             |
| age            | Age of customer                |
| category       | Product category               |
| quantity       | Quantity purchased             |
| price_per_unit | Price per unit                 |
| cogs           | Cost of goods sold             |
| total_sale     | Total sale amount              |

---

## 🛠️ Tools & Technologies Used

* **SQL (PostgreSQL / MySQL compatible)**
* SQL Functions
* Aggregate Functions
* Window Functions
* CTE (Common Table Expressions)

---

## 🧹 Data Cleaning Steps

* Removed records with **NULL values**
* Ensured data consistency for:

  * Dates
  * Time
  * Category
  * Sales values
* Verified primary key integrity

---

## 📊 Key Business Questions Solved

### 1️⃣ Total number of sales

```sql
SELECT COUNT(*) FROM retail_sales;
```

---

### 2️⃣ Unique customers count

```sql
SELECT COUNT(DISTINCT customer_id) FROM retail_sales;
```

---

### 3️⃣ Sales on a specific date

```sql
SELECT * 
FROM retail_sales
WHERE sale_date = '2022-11-05';
```

---

### 4️⃣ Clothing sales in November 2022 (Quantity ≥ 4)

```sql
SELECT *
FROM retail_sales
WHERE category = 'Clothing'
  AND TO_CHAR(sale_date, 'YYYY-MM') = '2022-11'
  AND quantity >= 4;
```

---

### 5️⃣ Total sales per category

```sql
SELECT category, 
       SUM(total_sale) AS total_sales,
       COUNT(*) AS total_orders
FROM retail_sales
GROUP BY category;
```

---

### 6️⃣ Average age of customers buying Beauty products

```sql
SELECT ROUND(AVG(age), 2)
FROM retail_sales
WHERE category = 'Beauty';
```

---

### 7️⃣ High-value transactions (>1000)

```sql
SELECT *
FROM retail_sales
WHERE total_sale > 1000;
```

---

### 8️⃣ Transactions by gender & category

```sql
SELECT category, gender, COUNT(*) AS total_transactions
FROM retail_sales
GROUP BY category, gender;
```

---

### 9️⃣ Best selling month per year

```sql
SELECT year, month, avg_sale
FROM (
    SELECT 
        EXTRACT(YEAR FROM sale_date) AS year,
        EXTRACT(MONTH FROM sale_date) AS month,
        AVG(total_sale) AS avg_sale,
        RANK() OVER(PARTITION BY EXTRACT(YEAR FROM sale_date)
                    ORDER BY AVG(total_sale) DESC) AS rank
    FROM retail_sales
    GROUP BY 1, 2
) t
WHERE rank = 1;
```

---

### 🔟 Sales by Time Shift

```sql
WITH hourly_sale AS (
    SELECT *,
        CASE
            WHEN EXTRACT(HOUR FROM sale_time) < 12 THEN 'Morning'
            WHEN EXTRACT(HOUR FROM sale_time) BETWEEN 12 AND 17 THEN 'Afternoon'
            ELSE 'Evening'
        END AS shift
    FROM retail_sales
)
SELECT shift, COUNT(*) AS total_orders
FROM hourly_sale
GROUP BY shift;
```

---

## 📈 Key Insights

* Identified **best-performing categories**
* Found **peak sales hours**
* Determined **top customers**
* Analyzed **monthly sales trends**
* Understood **customer demographics**

---

## ✅ Skills Demonstrated

✔ SQL Joins & Aggregations
✔ Window Functions
✔ Data Cleaning
✔ Business Analytics
✔ Query Optimization
✔ Problem Solving

---

## 📌 Use Case

This project is useful for:

* Retail Sales Analysis
* Business Intelligence
* SQL Interview Preparation
* Data Analyst Portfolio

---

## 👩‍💻 Author

**Sakshi Kesarkar**
📧 Email: [imsakshikesarkar08@gmail.com](mailto:imsakshikesarkar08@gmail.com)
🔗 GitHub: [https://github.com/SakshiKesarkar485](https://github.com/SakshiKesarkar485)
🔗 LinkedIn: [www.linkedin.com/in/sakshikesarkar](http://www.linkedin.com/in/sakshikesarkar)

---

