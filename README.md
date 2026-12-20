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

## SQL QUERIES AND OUTPUTS

Q1.  List all columns for books in the Fantasy genre, ordered by Price from highest to lowest.

SELECT * FROM books WHERE Genre = 'Fantasy' ORDER BY Price DESC;

<img src="images/q.1.png"  width="1000"/>

Q2.  Find the total number of customers and how many distinct countries they come from.

SELECT COUNT(*) AS total_customers, COUNT(DISTINCT Country) AS distinct_countries FROM customers;

<img src="images/q.2.png"  width="1000"/>

Q3. Retrieve all orders placed in 2024 where Quantity is greater than or equal to 5.

SELECT * FROM orders WHERE YEAR(Order_Date) = 2024 AND Quantity >= 5;

<img src="images/q.3.png"  width="1000"/>
## Advantages
- Centralised data: Books, customers, and orders are stored in one relational database instead of scattered spreadsheets or manual registers.
- Less redundancy: Tables are linked by foreign keys (`Customer_ID` and `Book_ID`), so customer details and book metadata are stored once.
- Data integrity: Primary keys, foreign keys, and `UNIQUE` constraints (such as on customer emails) protect referential consistency across records.
- Rich sample dataset: Pre-loaded with 500 records per table (1,500 rows total) across 2022–2024 orders so real filtering, joins, and trends can be tested immediately.
- Inventory & customer visibility: Tracks stock levels, out-of-stock risk, genres, and buyer locations across cities and countries.
- Fast analytics: Joins, aggregations, CTEs, and window functions support genre revenue shares, MoM growth, customer quartiles, and tiering.

## Limitations
- No user interface: Operates purely through SQL scripts and the MySQL CLI with no web storefront or admin portal.
- No security or user roles: Lacks authentication, role-based access control, encryption, and audit logging.
- Simplified checkout model: Does not include separate order-line items, payments, discounts, taxes, or shipment statuses.
- No automatic stock/total enforcement: Placing or updating orders does not automatically decrement `Stock` or validate `Total_Amount` against `Price * Quantity`.
- Static sample data: Customer phone numbers follow a sequential pattern, and historical order dates are fixed rather than streamed in real time.

## Future Scope
- Web or mobile storefront: Build a front end with separate logins for customers, catalog managers, and admins.
- Triggers and stored procedures: Automatically decrement book stock on orders, block overselling, and recalculate order totals.
- Expanded schema: Add `authors`, `publishers`, `order_items`, `payments`, `reviews`, and `shipping` tables.
- Payment and invoicing: Integrate gateways, store transaction histories, and generate receipts or refund records.
- Dashboards and security: Connect Power BI/Excel live views for revenue and stock alerts, and add TLS, RBAC, and automated backups.

## Conclusion
The Online Bookstore Database Management System establishes a clean, normalized MySQL foundation for managing books, customers, and orders while providing a practical dataset for SQL analytics. Adding a front end, automated integrity rules, and payment/inventory workflows would turn it into a production-ready commerce backend.
