# 👩‍💼 Employee Data Analysis using MySQL

## 📌 Project Overview

This project focuses on analyzing **employee data using MySQL** to demonstrate practical SQL skills in data management, querying, filtering, aggregation, and business-oriented analysis.

The project uses an `employees` table containing employee information such as personal details, salary, department, hiring date, and manager relationships.

The objective is to transform raw employee data into meaningful insights that can support **HR and business decision-making**.

---

## 🎯 Business Objectives

The project aims to answer common HR and management questions such as:

* How many employees are working in each department?
* What is the average salary by department?
* Which employees have the highest salaries?
* What is the employee distribution by gender?
* How many employees were hired each year?
* Who reports to each manager?
* Which departments have the highest average salary?
* How does salary vary across employees?
* Which employees have been with the organization the longest?

---

## 🗂️ Dataset Structure

The main table used in this project is:

### `employees`

| Column       | Data Type    | Description                |
| ------------ | ------------ | -------------------------- |
| employee_id  | INT          | Unique employee identifier |
| first_name   | VARCHAR(50)  | Employee first name        |
| last_name    | VARCHAR(50)  | Employee last name         |
| email        | VARCHAR(100) | Employee email             |
| gender       | ENUM         | Employee gender            |
| age          | INT          | Employee age               |
| hire_date    | DATE         | Employee joining date      |
| salary       | INT          | Employee salary            |
| manager_id   | INT          | Employee's manager ID      |
| department   | VARCHAR(50)  | Employee department        |
| phone_number | VARCHAR      | Employee contact number    |

---

## 🛠️ Tools & Technologies

* 🗄️ **MySQL**
* 🧮 **SQL**
* 📊 Aggregate Functions
* 🔗 Joins
* 📈 GROUP BY & HAVING
* 🔍 WHERE & ORDER BY
* 🪟 Window Functions
* 📅 Date Functions
* 🧩 Subqueries
* 🔄 Self Joins
* 🗺️ Entity Relationship Diagram (ERD)

---

## 🔎 SQL Analysis Performed

The project includes SQL queries for:

### 1. Basic Data Exploration

* Viewing employee records
* Checking table structure
* Counting employees
* Identifying departments

### 2. Employee Analysis

* Employee count by department
* Employee count by gender
* Age distribution
* Newest and oldest employees

### 3. Salary Analysis

* Average salary
* Minimum and maximum salary
* Department-wise salary comparison
* Highest-paid employees
* Salary ranking

### 4. Hiring Analysis

* Employees hired by year
* Employees hired by month
* Department hiring trends

### 5. Manager Analysis

* Manager-employee relationships
* Employees reporting to each manager
* Self JOIN analysis

### 6. Advanced SQL

* Subqueries
* CASE statements
* Window functions
* Ranking employees
* CTE-based analysis

---

## 💡 Key Business Insights

The analysis can help HR teams understand:

* Workforce distribution across departments
* Salary patterns and compensation differences
* Employee hiring trends
* Management structures
* Workforce demographics
* Potential salary disparities
* Department-level workforce concentration

---

## 📁 Repository Structure

```text
Employee-SQL-Analysis/
│
├── README.md
│
├── dataset/
│   └── employee_data.csv
│
├── sql/
│   ├── 01_database_setup.sql
│   ├── 02_data_exploration.sql
│   ├── 03_employee_analysis.sql
│   ├── 04_salary_analysis.sql
│   ├── 05_department_analysis.sql
│   ├── 06_manager_analysis.sql
│   └── 07_advanced_sql.sql
│
├── er_diagram/
│   └── employee_erd.png
│
└── screenshots/
    └── sql_outputs.png
```

---

## 📚 SQL Skills Demonstrated

```text
SELECT
WHERE
ORDER BY
GROUP BY
HAVING
DISTINCT
COUNT()
SUM()
AVG()
MIN()
MAX()
CASE
JOINS
SELF JOIN
SUBQUERIES
CTEs
WINDOW FUNCTIONS
DATE FUNCTIONS
```

---

## 👩‍💼 Business Analyst Perspective

This project demonstrates how SQL can be used not only to retrieve data but also to answer **business questions**.

As a Business Analyst, SQL helps me:

**Raw Data → Data Analysis → Business Insights → Better Decisions**

The project demonstrates my ability to translate business requirements into SQL queries and convert data into actionable insights.

---

## 🚀 Future Improvements

Future versions of this project could include:

* 📊 Power BI HR Dashboard
* 📈 Tableau Employee Analytics Dashboard
* 🐍 Python-based exploratory analysis
* 👥 Employee attrition analysis
* 💰 Compensation benchmarking
* 📌 HR KPI reporting

---

## 👩‍💻 Author

**Neha Bhatt**

Aspiring Business Analyst | SQL | Excel | Power BI | Tableau | Python

This project is part of my Business Analyst portfolio, demonstrating practical data analysis and SQL capabilities.
