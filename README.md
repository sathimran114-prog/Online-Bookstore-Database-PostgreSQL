# 📚 Online Bookstore Database | PostgreSQL

## 📌 Project Overview

The **Online Bookstore Database Project** is a SQL-based database management project developed using PostgreSQL.

The project focuses on managing bookstore data, including books, customers, and orders. It demonstrates practical SQL skills through database creation, table relationships, data retrieval, aggregation, and advanced querying.

## 🎯 Project Objectives

- Design and manage a relational database for an online bookstore.
- Organize book, customer, and order information.
- Retrieve meaningful information using SQL queries.
- Analyze book sales, revenue, and customer purchasing behavior.
- Practice basic and advanced SQL concepts.

## 🛠️ Tools & Technologies

- PostgreSQL
- SQL
- pgAdmin / PostgreSQL Query Tool

## 🗄️ Database Structure

The database contains three main tables:

### 1. Books
Stores information about books.

- Book_ID (Primary Key)
- Title
- Author
- Genre
- Published_Year
- Price
- Stock

### 2. Customers
Stores customer information.

- Customer_ID (Primary Key)
- Name
- Email
- Phone
- City
- Country

### 3. Orders
Stores customer order details.

- Order_ID (Primary Key)
- Customer_ID (Foreign Key)
- Book_ID (Foreign Key)
- Order_Date
- Quantity
- Total_Amount

## 🔗 Database Relationships

- One customer can place multiple orders.
- Each order references a customer.
- Each order references a book.
- Primary and Foreign Keys establish relationships between tables.

## 📊 SQL Concepts Practiced

**Basic SQL:**
- CREATE DATABASE
- CREATE TABLE
- DROP TABLE
- SELECT
- WHERE
- DISTINCT
- ORDER BY
- LIMIT
- BETWEEN
- SUM
- AVG

**Advanced SQL:**
- INNER JOIN
- LEFT JOIN
- GROUP BY
- HAVING
- Aggregate Functions
- COALESCE
- Substantial data analysis using multiple tables

## 🔍 Analysis & Business Questions

The project includes queries to:

1. Retrieve books by genre.
2. Find books published after a specific year.
3. Identify customers by country.
4. Retrieve orders within a specific date range.
5. Calculate total book stock.
6. Identify the most expensive and lowest-stock books.
7. Calculate total revenue.
8. Analyze books sold by genre.
9. Calculate average book prices by genre.
10. Identify customers with multiple orders.
11. Find the most frequently ordered book.
12. Calculate total books sold by each author.
13. Identify customers with high-value orders.
14. Analyze customer spending.
15. Calculate remaining book quantities after orders.

## 📁 Project Structure

```text
Online-Bookstore-Database/
│
├── README.md
│
└── SQL-PROJECT.sql
```

## 📚 Learning Outcomes

Through this project, I strengthened my practical PostgreSQL and SQL skills, particularly in relational database design, data retrieval, joins, aggregation, and business-oriented data analysis.

## 👩‍💻 Author

**Fatima Imran**

GitHub: https://github.com/sathimran114-prog

LinkedIn: https://www.linkedin.com/in/fatima-imran-5a66b72a0


⭐ If you find this project interesting, feel free to explore the SQL queries!
