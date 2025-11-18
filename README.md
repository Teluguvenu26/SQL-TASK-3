📘 Task 3 — SQL for Data Analysis

This project is part of my learning series where I build hands-on tasks to strengthen my backend and data skills.
The goal of this task is to use SQL (MySQL 5.7) to create a small e-commerce database and perform various analytical queries.

🚀 Objective

Use SQL to extract and analyze structured data from a relational database.

🛠 Tools Used

db-fiddle.com (MySQL 5.7)

SQL (DDL + DML + Queries)

📂 What This Repository Contains

schema.sql → MySQL database schema + sample data

queries.sql → SQL queries for analysis (SELECT, JOINs, GROUP BY, views, subqueries)

screenshots/ → Output screenshots from db-fiddle

README.md → Documentation of the task (this file)

🏗 Database Schema

The project uses 5 tables:

Table	Description
users	Customer information
categories	Product categories
products	Products with price & stock
orders	Order-level details
order_items	Line items for each order

A view user_order_summary is created for analysis.

💡 What I Learned

Designing relational schemas

Adding foreign keys

Using joins to combine tables

Aggregating data using SUM, AVG, COUNT

Filtering grouped results with HAVING

Creating reusable views

Writing subqueries

Using MySQL in an online environment

📬 Submission

The GitHub repo link containing:

SQL QUERIES.tct

screenshots

README.md
