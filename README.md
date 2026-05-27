# Pharmacy-Store

A complete console-based Pharmacy Management System built in Java with MySQL backend. This system manages products, customers, billing, sales tracking, inventory control, and admin operations with features like reward points, OTP verification, and comprehensive reporting.

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Database Design](#database-design)
- [Installation Guide](#installation-guide)
- [How to Use](#how-to-use)
- [Business Logic](#business-logic)
- [Code Structure](#code-structure)
- [OOP Concepts Demonstrated](#oop-concepts-demonstrated)
- [Sample Screenshots](#sample-screenshots)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Project Overview

The **Pharmacy Management System** is a Java-based desktop application that helps pharmacy stores manage their daily operations efficiently. It provides separate interfaces for customers and administrators, handling everything from product browsing to sales reporting.

### Problem Solved
- Manual inventory management is error-prone
- Tracking customer purchase history is difficult
- Managing expired products manually leads to losses
- No automated reward system for loyal customers
- Difficult to generate sales reports

### Solution
This system automates the entire pharmacy workflow including:
- Product inventory management
- Customer registration and authentication
- Purchase processing with multiple payment options
- Reward points system to encourage loyalty
- Automated expiry tracking and alerts
- Comprehensive sales reporting

---

## ✨ Key Features

### 👤 Customer Features

| Feature | Description |
|---------|-------------|
| **User Registration** | Register with name, phone number, password, and security question |
| **Secure Login** | Login using phone number and password with 3 attempts limit |
| **Password Reset** | Reset forgotten password using security question verification |
| **View Products** | Browse products filtered by usage, type, or manufacturer |
| **Search Products** | Search products by name with partial matching |
| **Shopping Cart** | Add multiple products to cart with quantity selection |
| **Purchase Products** | Complete purchase with OTP verification |
| **Payment Options** | Pay via UPI or Reward Points |
| **View Bills** | View all past purchase bills |
| **Profile View** | Check personal details and reward points balance |

### 👑 Admin Features

| Category | Features |
|----------|----------|
| **Product Management** | Add, Update, Delete products |
| **Product Views** | View all / by code / by quantity / by expiry / by type / by manufacturer |
| **Stock Alerts** | Automatic low stock notifications |
| **Expiry Management** | View expired products & products expiring within 7 days |
| **Customer Management** | View all customers, sort by orders count or reward points |
| **Sales Reports** | View all sales / filter by payment method / filter by date range |
| **Bill Management** | View all customer bills, search bills by customer name |
| **Activity Logs** | Track all product addition, update, deletion operations |
| **Revenue Tracking** | View total revenue, UPI revenue, and Reward Points revenue |

---

## 🛠 Technology Stack
