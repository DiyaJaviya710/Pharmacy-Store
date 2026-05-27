# Pharmacy-Store

A Java-based console application for managing pharmacy operations including product inventory, customer management, billing, sales tracking, and admin controls with MySQL database.

## Project Overview

This system helps pharmacies manage their daily operations including:
- Product inventory management
- Customer registration and authentication
- Purchase processing with payment options
- Reward points system
- Expiry date tracking
- Sales reporting

## Features

### Customer Features
- Register with name, phone number, password, and security question
- Login using phone number and password
- Reset forgotten password using security question
- View products filtered by usage, type, or manufacturer
- Search products by name
- Add products to cart with quantity selection
- Purchase products with OTP verification
- Pay using UPI or Reward Points
- View past purchase bills
- View profile and reward points balance

### Admin Features
- Secure admin login
- Add, update, and delete products
- View products by code, quantity, expiry date, type, or manufacturer
- View low stock alerts (quantity less than 10)
- View expired products and products expiring within 7 days
- View all customers
- Sort customers by orders count or reward points
- View all sales reports
- Filter sales by payment method or date range
- View all customer bills
- Search bills by customer name
- View activity logs of product operations
- Track total revenue

## Technology Stack

| Category | Technology |
|----------|------------|
| Programming Language | Java (JDK 8+) |
| Database | MySQL 8.0 |
| Database Connectivity | JDBC (MySQL Connector/J) |
| Architecture | Console-based (CLI) |
| Custom Data Structure | LinkedList Implementation |
| File Storage | Text Files (.txt) |
| Development Environment | IntelliJ IDEA / Eclipse / VS Code |
| Operating System | Windows / Linux / macOS |

## Database Schema

| Table Name | Description | Key Columns |
|------------|-------------|-------------|
| products | Stores all product information | prod_code, prod_name, prod_price, prod_quantity, prod_expiry |
| customer | Stores customer accounts | cust_code, cust_name, cust_mobile, cust_passwd, cust_rewardpoint |
| admin | Stores admin credentials | admin_passwd |
| cart | Temporary cart storage | cust_mobile, prod_code, prod_name, prod_price |
| sales | Main sales records | sale_code, cust_name, cust_mobile, sale_date, total, pay_type |
| saleitems | Individual items in each sale | sale_code, prod_code, prod_name, prod_quantity, prod_price |
| log | Audit trail of operations | log_code, product_code, operation, log_timestamp |

### Stored Procedures

| Procedure Name | Purpose |
|----------------|---------|
| viewAllProducts() | Retrieve all products |
| viewProductByCode() | Get product by product code |
| viewProductByType() | Filter products by type (Generic/Non Generic) |
| viewProductByMfg() | Filter products by manufacturer name |
| checkStock() | Get products with low stock (quantity < 10) |
| getExpiredProducts() | Get all expired products |
| getExpiringProducts() | Get products expiring within 7 days |
| viewAllCustomers() | Retrieve all customer records |
| getAllSales() | Get all sales transactions |
| getSalesByPayment() | Filter sales by payment method |
| getSalesByDate() | Filter sales by date range |
| sumOfAmtGain() | Calculate total revenue |
| sumOfAmtGainByUPI() | Calculate revenue from UPI payments |
| sumOfAmtGainByRp() | Calculate revenue from Reward Points |

## Prerequisites

| Requirement | Version | Download Link |
|-------------|---------|---------------|
| Java JDK | 8 or higher | https://www.oracle.com/java/technologies/downloads/ |
| MySQL Server | 5.7 or higher | https://dev.mysql.com/downloads/mysql/ |
| MySQL Connector/J | 8.0 or higher | https://dev.mysql.com/downloads/connector/j/ |
| XAMPP (optional) | Latest | https://www.apachefriends.org/ |

