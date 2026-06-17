# COFFEE NURSERY MANAGEMENT SYSTEM DOCUMENTATION

## 1. Introduction

### 1.1 Purpose

The Coffee Nursery Management System (CNMS) is designed to automate and manage the operations of a coffee seedling nursery. The system enables efficient management of seedling inventory, customer records, sales transactions, order processing, delivery tracking, and financial reporting.

### 1.2 Objectives

* Maintain accurate records of coffee seedlings.
* Track sales and customer transactions.
* Manage customer information and order history.
* Monitor deliveries and order fulfillment.
* Generate financial and operational reports.
* Improve efficiency and reduce manual record keeping.

### 1.3 Scope

The system supports nursery administrators, sales personnel, inventory managers, and finance officers in managing daily nursery operations.

---

# 2. System Overview

The Coffee Nursery Management System is a database-driven application that stores and processes information related to nursery operations.

### Main Modules

1. Seedling Inventory Management
2. Customer Management
3. Sales Management
4. Order and Delivery Management
5. Financial Reporting
6. User Management

---

# 3. Functional Requirements

## 3.1 Seedling Inventory Management

### Description

Manages all information regarding coffee seedlings available in the nursery.

### Functions

* Add new seedling batches.
* Update seedling quantities.
* Record seedling losses or damages.
* Track available stock levels.
* Generate inventory reports.

### Data Stored

* Seedling ID
* Coffee Variety
* Batch Number
* Planting Date
* Quantity Available
* Quantity Sold
* Quantity Damaged
* Nursery Location

---

## 3.2 Customer Management

### Description

Maintains customer records and transaction history.

### Functions

* Register customers.
* Update customer information.
* Search customer records.
* View customer purchase history.

### Data Stored

* Customer ID
* Full Name
* Phone Number
* Email Address
* Physical Address
* Registration Date

---

## 3.3 Sales Records Management

### Description

Records all seedling sales transactions.

### Functions

* Create sales invoices.
* Record payments.
* Track completed sales.
* Print receipts.

### Data Stored

* Sale ID
* Customer ID
* Date of Sale
* Seedling Type
* Quantity Sold
* Unit Price
* Total Amount
* Payment Status

---

## 3.4 Orders and Deliveries Management

### Description

Handles customer orders and delivery operations.

### Functions

* Create orders.
* Update order status.
* Schedule deliveries.
* Track delivery completion.
* Generate delivery notes.

### Order Status

* Pending
* Confirmed
* Processing
* Delivered
* Cancelled

### Data Stored

* Order ID
* Customer ID
* Order Date
* Delivery Date
* Delivery Location
* Quantity Ordered
* Delivery Status

---

## 3.5 Financial Reports Module

### Description

Generates reports for management and accounting purposes.

### Functions

* Daily sales reports.
* Monthly sales reports.
* Revenue reports.
* Expense reports.
* Profit and loss reports.
* Outstanding payments reports.

### Reports Generated

* Total Sales
* Total Revenue
* Expenses
* Net Profit
* Inventory Valuation

---

## 3.6 User Management

### Description

Controls access to the system.

### User Roles

#### Administrator

* Full system access.
* Manage users.
* Generate all reports.

#### Sales Officer

* Manage customers.
* Record sales.
* Process orders.

#### Inventory Officer

* Manage seedling inventory.
* Update stock records.

#### Finance Officer

* Access financial reports.
* Monitor payments.

---

# 4. Non-Functional Requirements

## Performance

* Fast response time for transactions.
* Support multiple users simultaneously.

## Security

* User authentication.
* Password encryption.
* Role-based access control.

## Reliability

* Automatic data backup.
* Data recovery mechanisms.

## Usability

* User-friendly interface.
* Easy navigation and reporting.

---

# 5. Database Design

## Seedlings Table

| Field             | Type    |
| ----------------- | ------- |
| SeedlingID        | Integer |
| Variety           | Varchar |
| BatchNumber       | Varchar |
| PlantingDate      | Date    |
| QuantityAvailable | Integer |
| QuantitySold      | Integer |
| QuantityDamaged   | Integer |

## Customers Table

| Field      | Type    |
| ---------- | ------- |
| CustomerID | Integer |
| Name       | Varchar |
| Phone      | Varchar |
| Email      | Varchar |
| Address    | Text    |

## Sales Table

| Field       | Type    |
| ----------- | ------- |
| SaleID      | Integer |
| CustomerID  | Integer |
| SaleDate    | Date    |
| Quantity    | Integer |
| UnitPrice   | Decimal |
| TotalAmount | Decimal |

## Orders Table

| Field        | Type    |
| ------------ | ------- |
| OrderID      | Integer |
| CustomerID   | Integer |
| OrderDate    | Date    |
| DeliveryDate | Date    |
| Status       | Varchar |

## Deliveries Table

| Field            | Type    |
| ---------------- | ------- |
| DeliveryID       | Integer |
| OrderID          | Integer |
| DeliveryLocation | Text    |
| DeliveryStatus   | Varchar |

---

# 6. System Workflow

1. Seedlings are entered into inventory.
2. Customers register or are added to the system.
3. Customers place orders.
4. Orders are processed and approved.
5. Sales transactions are recorded.
6. Deliveries are scheduled and completed.
7. Financial reports are generated for management review.

---

# 7. Expected Outputs

### Inventory Reports

* Current stock levels
* Seedling availability
* Damaged stock records

### Customer Reports

* Customer list
* Purchase history

### Sales Reports

* Daily sales
* Monthly sales
* Revenue summaries

### Delivery Reports

* Pending deliveries
* Completed deliveries

### Financial Reports

* Revenue statement
* Expense statement
* Profit and loss report

---

# 8. Conclusion

The Coffee Nursery Management System provides an integrated solution for managing seedling inventory, customer information, sales records, orders, deliveries, and financial reporting. The system improves operational efficiency, enhances data accuracy, and supports informed decision-making within the coffee nursery business.
