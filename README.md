TechSimulated Store – SQL Inventory Management System

1. Project Overview

TechSimulated Store is a simulated retail business specializing in computer and laptop accessories. This project implements a relational database using MySQL to manage product information, monitor inventory levels, organize product categories, and generate basic business statistics.
The project demonstrates fundamental SQL database management capabilities, including database creation, table design, data insertion, data retrieval, sorting, filtering, and aggregate analysis.

2. Project Objectives

The primary objectives are to:
* Design and implement a structured product inventory database.
* Store and manage product information using SQL.
* Retrieve and organize products based on their prices.
* Monitor available inventory quantities.
* Generate business statistics to support inventory and pricing decisions.
* Apply SQL fundamentals to a practical business scenario.

3. Technologies Used

* Database Management System: MySQL
* Query Language: SQL
* Development Environment: MySQL Workbench
* Version Control: Git and GitHub

4. Database Design

Database Name: techsimulated_store
Table Name: Products
The database contains a single table with seven columns.
    Column	          Data Type	         Description
    ProductID	      INT	             Unique product identifier and primary key
    ProductName	      VARCHAR(100)	      Product name
    Brand	          VARCHAR(50)	      Product manufacturer
    Category	      VARCHAR(50)	      Product classification
    Price	          DECIMAL(10,2)      Product selling price
    StockQuantity	  INT	              Available inventory quantity
    WarrantyMonths	  INT	              Product warranty duration

Database Structure
The Products table stores all product information. The ProductID column serves as the primary key to ensure that every product has a unique identifier.

5. Sample Inventory

The database contains 15 products from different computer accessory categories.
Product	                        Brand	                   Price (USD)	        Stock
Wireless Mouse	                Logitech	                25.00	            20
Mechanical Keyboard	            Redragon	                65.00	            12
USB-C Hub	                    Anker	                    45.00	            15
Laptop Stand	                UGREEN	                    35.00	            18
Wireless Headphones	            JBL	                        85.00	            10
Webcam	                        Logitech	                55.00	            14
External SSD 1TB	            Samsung	                    120.00	            8
USB Flash Drive 128GB	        SanDisk	                    18.00	            30
Laptop Cooling Pad	            Havit	                    32.00	            16
Bluetooth Speaker	            JBL	                        60.00	            11
HDMI Cable	                    UGREEN	                    12.00	            40
Wireless Keyboard	            Logitech	                40.00	            17
Gaming Mouse Pad	            Redragon	                15.00	            25
Laptop Backpack	                Lenovo	                    50.00	            13
Power Bank	                    Anker	                    70.00	            9

Note: All products, prices, and inventory quantities are simulated for educational purposes.

6. SQL Implementation

The project covers the following SQL operations:
Database and Table Creation
* CREATE DATABASE
* CREATE TABLE
* Primary key constraints
* Data types and NOT NULL constraints
Data Manipulation
* INSERT INTO
* SELECT
Data Retrieval and Sorting
* ORDER BY ASC
* ORDER BY DESC
* WHERE
* BETWEEN
Aggregate Functions
* COUNT()
* AVG()
* MAX()
* MIN()
* SUM()
Data Grouping
* GROUP BY
* Sorting grouped results using ORDER BY

7. Business Statistics and Analysis

The database supports several basic business metrics.
Metric	                       Expected Result
Total Products	               15
Total Inventory Units	       258
Average Product Price	        $48.47
Highest Product Price	        $120.00
Lowest Product Price	        $12.00
Total Inventory Retail Value	$9,692.00

The total inventory retail value represents the potential selling value of all available units, assuming every unit sells at its listed price.

Business Insights
The SQL queries provide useful information for basic inventory management and business analysis.
* Pricing analysis: Sorting products by price helps identify the highest- and lowest-priced products.
* Inventory monitoring: Stock quantities help identify products with relatively low availability.
* Product evaluation: Average prices provide an overview of the store’s pricing structure.
* Inventory valuation: Total inventory value estimates the potential retail value of available products.
* Brand analysis: Grouping products by brand helps evaluate the distribution of products across manufacturers.

8. Project Structure

techsimulated-store-sql/
│
├── README.md
├── techgear_store.sql
│
└── screenshots/
    ├── database_creation.png
    ├── products_table.png
    ├── inventory_records.png
    ├── price_sorting.png
    └── business_statistics.png

9. Screenshots and Execution Results

The following screenshots demonstrate the successful implementation and execution of the SQL queries in MySQL Workbench.

9.1 Database Creation & Products Table Structure
https://github.com/wedly-p/techsimulated-store-sql/edit/main/Screenshot%20(41).png

9.2 Inventory Records
https://github.com/wedly-p/techsimulated-store-sql/edit/main/Screenshot%20(46).png


9.3 Product Price Sorting
https://github.com/wedly-p/techsimulated-store-sql/edit/main/Screenshot%20(52).png
|
https://github.com/wedly-p/techsimulated-store-sql/edit/main/Screenshot%20(56).png

9.4 Business Statistics
https://github.com/wedly-p/techsimulated-store-sql/edit/main/Screenshot%20(61).png

9.5 Brand Analysis
https://github.com/wedly-p/techsimulated-store-sql/edit/main/Screenshot%20(68).png

10. Learning Outcomes

Through this project, I developed practical experience in:
* Creating and managing MySQL databases.
* Designing structured database tables.
* Defining primary keys and column constraints.
* Inserting and retrieving records.
* Sorting and filtering data.
* Applying aggregate functions to generate business statistics.
* Using SQL to extract information for business decision-making.

11. Future Improvements

Potential extensions include:
* Introducing customer and supplier management.
* Developing a sales and order management system.
* Tracking inventory movements.
* Implementing database views and stored procedures.
* Introducing automated inventory alerts.
* Integrating Python for data analysis and automation.
* Developing an interactive Power BI inventory dashboard.

12. Conclusion

TechSimulated Store demonstrates how SQL can be applied to a practical retail inventory management scenario. By combining structured data storage, query operations, and statistical analysis, the project illustrates how database systems can support operational management and business decision-making.
This project represents an initial step toward developing more advanced database management, data analytics, and business intelligence solutions.
 
⸻
 
Project Status: Completed
Author: Wedly Pierre
Purpose: Academic learning and professional portfolio development.
