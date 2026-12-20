<img src="images/ER-diagram.png"  width="1000"/>




# Online-Bookstore-Database-Management-System

## Overview

This project is a relational database for an online bookstore platform where customers browse and purchase books across multiple genres. It covers the core store workflow: from maintaining book inventory and customer records to tracking orders, quantities, and total sales revenue.

The database is normalized, uses primary and foreign keys to maintain data integrity, and comes pre-loaded with sample data (500 records per table) so SQL queries—from basic filtering to advanced window functions and CTEs—can be tested right away.

## Database Schema

| Table | Description |
| --- | --- |
| books | Available books with title, author, genre, publication year, price, and stock |
| customers | Registered buyers (name, email, phone, city, country) |
| orders | Orders placed by customers for books, including date, quantity, and total amount |

## Relationships

- One customer → many orders
- One book → many orders

## Key Objectives

- Design a normalized relational schema for an online bookstore
- Enforce data integrity using primary keys and foreign keys
- Track book inventory, stock levels, and out-of-stock risk
- Record customer profiles across cities and countries
- Monitor order history, quantities sold, and revenue over time (2022–2024)
- Provide a 500-row-per-table dataset to practice 30 SQL queries (Easy, Intermediate, and Advanced) covering joins, aggregations, subqueries, CTEs, and window functions

## Tools & Technologies Used

| Category | Tool |
| --- | --- |
| Database | MySQL |
| Language | SQL (DDL, DML & DQL) |
| Client/IDE | MySQL Workbench / MySQL CLI |
| Version Control | Git & GitHub |
## Online Bookstore Management ER Diagram

<img src="images/firstimg.png"  width="1000"/>

## Database Design

## **1. Books Table**
| Column | Type | Description |
| --- | --- | --- |
| Book_ID | INT | Primary Key – Unique book identifier |
| Title | VARCHAR(255) | Title of the book (NOT NULL) |
| Author | VARCHAR(150) | Author of the book (NOT NULL) |
| Genre | VARCHAR(100) | Book genre (e.g., Fantasy, Fiction, Biography, Mystery, Romance, Non-Fiction, Science Fiction) |
| Published_Year | INT | Year the book was published |
| Price | DECIMAL(10,2) | Price per unit (NOT NULL) |
| Stock | INT | Available stock quantity (default: 0) |

## **2. Customers Table**
| Column | Type | Description |
| --- | --- | --- |
| Customer_ID | INT | Primary Key – Unique customer identifier |
| Name | VARCHAR(150) | Customer's full name (NOT NULL) |
| Email | VARCHAR(150) | Customer's email address (UNIQUE) |
| Phone | VARCHAR(20) | Customer's contact number |
| City | VARCHAR(100) | Customer's city |
| Country | VARCHAR(100) | Customer's country |

## **3. Orders Table**
| Column | Type | Description |
| --- | --- | --- |
| Order_ID | INT | Primary Key – Unique order identifier |
| Customer_ID | INT | Foreign Key – References customers(Customer_ID) |
| Book_ID | INT | Foreign Key – References books(Book_ID) |
| Order_Date | DATE | Date the order was placed |
| Quantity | INT | Number of book units ordered (NOT NULL) |
| Total_Amount | DECIMAL(10,2) | Total order amount (NOT NULL) |
