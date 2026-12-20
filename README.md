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

Q3. Retrieve all orders placed in 2024 where Quantity is greater than or equal to 9.

SELECT * FROM orders WHERE YEAR(Order_Date) = 2024 AND Quantity >= 9;

<img src="images/q.3.png"  width="1000"/>

Q4.  Find the top 10 most expensive books (Book_ID, Title, Author, Price).

   SELECT Book_ID, Title, Author, Price FROM books ORDER BY Price DESC LIMIT 10;
   
   <img src="images/q.4.png"  width="1000"/>

Q5. List all books that are currently out of stock (Stock = 0).

SELECT * FROM books WHERE Stock = 0;

 <img src="images/q.5.png"  width="1000"/>
 
Q6. Find all customers whose Email ends with r@gmail.com, sorted alphabetically by Name.

SELECT * FROM customers WHERE Email LIKE 'r%@gmail.com' ORDER BY Name ASC;


<img src="images/q.6.png"  width="1000"/>

Q7. Calculate the total revenue (SUM(Total_Amount)), average order value, and maximum single-order amount across orders.

SELECT ROUND(SUM(Total_Amount), 2) AS total_revenue, ROUND(AVG(Total_Amount), 2) AS avg_order_value, MAX(Total_Amount) AS max_order_amount FROM orders;

 <img src="images/q.7.png"  width="1000"/>
 
Q8. Count how many books were published in each Genre.

SELECT Genre, COUNT(*) AS book_count FROM books GROUP BY Genre ORDER BY book_count DESC;

 <img src="images/q.8.png"  width="1000"/>

Q9. Find all orders with Total_Amount between 130 and 150 (inclusive), ordered by Order_Date.

SELECT * FROM orders WHERE Total_Amount BETWEEN 130 AND 150 ORDER BY Order_Date;

 <img src="images/q.9.png"  width="1000"/>
 
Q10. List the distinct Country values that have at least 5 customers.

SELECT Country, COUNT(*) AS customer_count FROM customers GROUP BY Country HAVING COUNT(*) >= 5 ORDER BY customer_count DESC;

 <img src="images/q.10.png"  width="1000"/>
 
Q11.  Retrieve each order's Order_ID, Order_Date, customer Name, book Title, Quantity, and Total_Amount.

SELECT o.Order_ID, o.Order_Date, c.Name, b.Title, o.Quantity, o.Total_Amount FROM orders o JOIN customers c ON o.Customer_ID = c.Customer_ID JOIN books b ON o.Book_ID = b.Book_ID;

 <img src="images/q.11.png"  width="1000"/>
 
Q12.Calculate total revenue generated per Genre (using orders joined with books).

SELECT b.Genre, ROUND(SUM(o.Total_Amount), 2) AS total_revenue FROM orders o JOIN books b ON o.Book_ID = b.Book_ID GROUP BY b.Genre ORDER BY total_revenue DESC;

 <img src="images/q.12.png"  width="1000"/>

 
Q13.Find the top 5 customers by total spending (SUM(Total_Amount)), including their Customer_ID, Name, and Country.

SELECT c.Customer_ID, c.Name, c.Country, ROUND(SUM(o.Total_Amount), 2) AS total_spent FROM orders o JOIN customers c ON o.Customer_ID = c.Customer_ID GROUP BY c.Customer_ID, c.Name, c.Country ORDER BY total_spent DESC LIMIT 5;


 <img src="images/q.13.png"  width="1000"/>
 
Q14. List all books that have never been ordered (LEFT JOIN or NOT EXISTS).

SELECT b.Book_ID, b.Title, b.Author, b.Genre FROM books b LEFT JOIN orders o ON b.Book_ID = o.Book_ID WHERE o.Order_ID IS NULL;

 <img src="images/q.14.png"  width="1000"/>
 
Q15.  Find customers who have placed more than 3 orders, along with their order count and total quantity purchased.

SELECT c.Customer_ID, c.Name, COUNT(o.Order_ID) AS order_count, SUM(o.Quantity) AS total_quantity FROM orders o JOIN customers c ON o.Customer_ID = c.Customer_ID GROUP BY c.Customer_ID, c.Name HAVING COUNT(o.Order_ID) > 3 ORDER BY order_count DESC;

 <img src="images/q.15.png"  width="1000"/>
 
Q16. Calculate monthly revenue and order counts for 2023 and 2024, grouped by year and month.

SELECT YEAR(Order_Date) AS yr, MONTH(Order_Date) AS mn, COUNT(*) AS order_count, ROUND(SUM(Total_Amount), 2) AS monthly_revenue FROM orders WHERE YEAR(Order_Date) IN (2023, 2024) GROUP BY YEAR(Order_Date), MONTH(Order_Date) ORDER BY yr, mn;

 <img src="images/q.16.png"  width="1000"/>
 
Q17. Find authors whose books have generated more than 1,000 in total Total_Amount.

SELECT b.Author, ROUND(SUM(o.Total_Amount), 2) AS total_revenue FROM orders o JOIN books b ON o.Book_ID = b.Book_ID GROUP BY b.Author HAVING SUM(o.Total_Amount) > 1000 ORDER BY total_revenue DESC;

 <img src="images/q.17.png"  width="1000"/>

 
Q18. Identify orders where Total_Amount differs from books.Price * orders.Quantity (check for pricing/rounding discrepancies).

SELECT o.Order_ID, o.Quantity, b.Price, ROUND(b.Price * o.Quantity, 2) AS expected_total, o.Total_Amount FROM orders o JOIN books b ON o.Book_ID = b.Book_ID WHERE ABS(o.Total_Amount - (b.Price * o.Quantity)) > 0.01;

 <img src="images/q.18.png"  width="1000"/>
 
Q19. Find the average Price of books in each Genre, and return only genres whose average price is above the overall dataset average price.

SELECT Genre, ROUND(AVG(Price), 2) AS avg_genre_price FROM books GROUP BY Genre HAVING AVG(Price) > (SELECT AVG(Price) FROM books) ORDER BY avg_genre_price DESC;

 <img src="images/q.19.png"  width="1000"/>
 
Q20.List each customer's most recent Order_Date alongside their total lifetime spend.

SELECT c.Customer_ID, c.Name, MAX(o.Order_Date) AS most_recent_order, ROUND(SUM(o.Total_Amount), 2) AS lifetime_spend FROM customers c JOIN orders o ON c.Customer_ID = o.Customer_ID GROUP BY c.Customer_ID, c.Name ORDER BY lifetime_spend DESC;

 <img src="images/q.20.png"  width="1000"/>
 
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
