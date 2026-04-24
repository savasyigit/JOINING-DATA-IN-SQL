# 📊 SQL Data Analysis Project

A comprehensive SQL project focused on **data analysis, query optimization, and real-world problem solving** using structured datasets.

---

## 🚀 Project Overview

This repository contains a collection of SQL queries and exercises designed to:

* Strengthen SQL fundamentals
* Develop analytical thinking
* Solve real-world data problems
* Prepare for data analyst interviews

The project is built using relational datasets such as:

* 🌍 Countries
* 🏙️ Cities
* 👥 Populations
* 💰 Economies
* 🗣️ Languages

---

## 🧠 Topics Covered

### 🔗 SQL Joins

* INNER JOIN
* LEFT JOIN
* RIGHT JOIN
* FULL JOIN
* SELF JOIN
* CROSS JOIN

---

### 🧩 Subqueries

* Subquery in `WHERE`
* Subquery in `SELECT`
* Subquery in `FROM`
* Correlated subqueries

---

### 🔢 Set Operations

* UNION
* UNION ALL
* INTERSECT
* EXCEPT

---

### 📈 Data Analysis

* Aggregations (`COUNT`, `AVG`, etc.)
* GROUP BY & HAVING
* Filtering & sorting
* Derived metrics (percentages, ratios)

---



---

## 🔥 Example Query

```sql
SELECT 
    c.name AS country,
    COUNT(ci.name) AS cities_num
FROM countries c
LEFT JOIN cities ci
ON c.code = ci.country_code
GROUP BY c.name
ORDER BY cities_num DESC
LIMIT 10;
```

---

## 🎯 Key Features

* ✔️ Real-world SQL scenarios
* ✔️ Clean and readable queries
* ✔️ Step-by-step problem solving
* ✔️ Interview-focused practice

---

## 📊 Sample Analysis

Example: Calculating city population density

```sql
SELECT 
    name,
    city_proper_pop * 100.0 / metroarea_pop AS city_percentage
FROM cities
WHERE metroarea_pop IS NOT NULL;
```

---

## 🎓 Who Is This For?

* Data Analyst candidates
* SQL learners
* Students preparing for interviews
* Anyone improving data analysis skills

---

## 🛠️ Technologies Used

* PostgreSQL
* SQL
* Jupyter Notebook (`%%sql`)

---

## 📌 Future Improvements

* Add real datasets (CSV / SQL dumps)
* Data visualization (Python / Power BI)
* Advanced analytics (window functions, time series)

---

## 💡 Interview Questions Covered

* Difference between JOIN types
* When to use JOIN vs Subquery
* UNION vs UNION ALL
* Correlated subqueries
* Data aggregation strategies

---

## 🤝 Contributing

Contributions are welcome!
Feel free to fork this repository and improve it.

---

## ⭐ Support

If you find this project useful, consider giving it a **star ⭐**

---

## 📢 Connect

Feel free to connect and share feedback!

#SQL #DataAnalytics #DataScience

