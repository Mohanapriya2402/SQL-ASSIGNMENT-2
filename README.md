# MySQL Assignment 2 – Joins & Window Functions

## 📌 Project Overview
This project demonstrates practical SQL skills using MySQL. It focuses on retrieving and analysing employee data through different types of JOINs, aggregate functions, clauses, and window functions.

The project uses an Employee Database containing employee, department, and location information to perform relational data analysis.

## 🎯 Project Objectives
- Understand and implement different types of SQL JOINs.
- Retrieve related information from multiple tables.
- Perform sorting, grouping, and filtering operations.
- Calculate employee counts and salary summaries.
- Apply window functions to rank employees and calculate running totals.

## 🛠️ Tools & Technologies
- **Database:** MySQL
- **Tool:** MySQL Workbench
- **Language:** SQL

## 🗂️ Database Structure

The project contains three related tables:

| Table Name | Description |
|---|---|
| `employees` | Stores employee details, designation, salary, department ID, and location ID. |
| `departments` | Stores department IDs and department names. |
| `location` | Stores location IDs and location names. |

**Sample data included:**
- 30 employee records
- 13 department records
- 4 location records

## 📚 SQL Concepts Covered

### 1. SQL Clauses & Operators
- `ORDER BY` – Sort employee records by department and salary.
- `GROUP BY` – Group records based on departments, designations, and locations.
- `HAVING` – Filter grouped results based on aggregate conditions.
- `WHERE` – Filter records using conditions.
- `AND` – Apply multiple conditions.
- `LIKE` – Search for matching designation patterns.
- `LIMIT` – Restrict the number of returned records.
- `DISTINCT` – Retrieve unique salary values.

### 2. SQL JOIN Operations

**INNER JOIN**
- Retrieve employee names, designations, and their department names.

**LEFT JOIN**
- Display all departments with the total number of employees, including departments without employees.

**RIGHT JOIN**
- Display all locations along with the assigned employee names, including locations without employees.

**CROSS JOIN**
- Generate all possible combinations of departments and locations.

**SELF JOIN**
- Identify pairs of employees working in the same department while excluding self-pairs and duplicate pair ordering.

### 3. Window Functions

**RANK()**
- Rank employees based on salary in descending order.

**DENSE_RANK()**
- Rank employees by salary within each department.

**Running Total using SUM() OVER()**
- Calculate the running total of salaries within each department, ordered by hire date and employee ID.

## 📁 Project Files

```text
MySQL-Assignment-2/
│
├── SQL 2.sql
└── README.md
```

## ▶️ How to Run the Project
1. Open MySQL Workbench.
2. Open the `SQL 2.sql` file.
3. Execute the SQL script.
4. The script creates the employee database and its tables.
5. Sample records are inserted into the tables.
6. Execute the queries to explore JOINs, clauses, aggregate functions, and window functions.

**Note:** MySQL 8.0 or later is recommended for window function support.

## 📈 Learning Outcomes
Through this assignment, I gained practical experience in:
- Working with relational database tables.
- Understanding table relationships using primary and foreign keys.
- Retrieving data using different JOIN operations.
- Analysing employee data using aggregate functions.
- Applying ranking and running total calculations using window functions.
- Writing structured SQL queries for data analysis.

## 👩‍💻 About Me
I am an aspiring **Data Analyst** building my skills in SQL, Excel, Python, and Power BI through practical assignments and projects.

This repository is part of my learning journey and Data Analyst portfolio.

**Thank you for visiting my repository!**
