# Gold Layer – Data Catalog

## Overview

The Gold Layer represents the business-level data of the warehouse, designed to provide structured, business-oriented, and analysis-ready datasets. It consists of dimension and fact tables organized using a Star Schema data model.

The Gold Layer contains three primary objects:

- `gold.dim_customers` – Customer dimension containing customer demographic and geographic information.
- `gold.dim_products` – Product dimension containing product details, classifications, and attributes.
- `gold.fact_sales` – Sales fact table containing transactional sales information and measurable business metrics.

---

## 1. gold.dim_customers

**Purpose:** Stores customer information enriched with demographic and geographic attributes by integrating data from CRM and ERP source systems.

| Column Name | Data Type | Description |
|---|---|---|
| customer_key | INT | Surrogate key uniquely identifying each customer record in the dimension table. |
| customer_id | INT | Unique numerical identifier assigned to each customer. |
| customer_number | NVARCHAR(50) | Alphanumeric identifier representing the customer, used for tracking and referencing. |
| first_name | NVARCHAR(50) | Customer's first name as recorded in the source system. |
| last_name | NVARCHAR(50) | Customer's last name or family name. |
| country | NVARCHAR(50) | Country of residence of the customer (e.g., Australia). |
| marital_status | NVARCHAR(50) | Marital status of the customer (e.g., Married, Single). |
| gender | NVARCHAR(50) | Gender of the customer (e.g., Male, Female, n/a). |
| birthdate | DATE | Date of birth of the customer, formatted as YYYY-MM-DD. |
| create_date | DATE | Date associated with the creation of the customer record in the source system. |

---

## 2. gold.dim_products

**Purpose:** Provides detailed information about products, including their characteristics, classifications, and business-related attributes.

| Column Name | Data Type | Description |
|---|---|---|
| product_key | INT | Surrogate key uniquely identifying each product record in the product dimension table. |
| product_id | INT | Unique identifier assigned to the product for internal tracking and referencing. |
| product_number | NVARCHAR(50) | Structured alphanumeric code representing the product. |
| product_name | NVARCHAR(50) | Descriptive name of the product, including details such as type, color, and size. |
| category_id | NVARCHAR(50) | Unique identifier for the product's category. |
| category | NVARCHAR(50) | Broader classification of the product (e.g., Bikes, Components). |
| subcategory | NVARCHAR(50) | More detailed classification of the product within its category. |
| maintenance | NVARCHAR(50) | Indicates whether the product requires maintenance (e.g., Yes, No). |
| cost | INT | Cost or base price of the product, measured in monetary units. |
| product_line | NVARCHAR(50) | Specific product line or series to which the product belongs (e.g., Road, Mountain). |
| start_date | DATE | Date when the product became available for sale or use. |

---

## 3. gold.fact_sales

**Purpose:** Stores transactional sales data, including order details, customer and product references, and sales-related measures. It serves as the central fact table of the Star Schema and supports sales performance analysis.

| Column Name | Data Type | Description |
|---|---|---|
| order_number | NVARCHAR(50) | Unique alphanumeric identifier for each sales order (e.g., SO54496). |
| product_key | INT | Surrogate key linking the sales record to the product dimension table. |
| customer_key | INT | Surrogate key linking the sales record to the customer dimension table. |
| order_date | DATE | Date when the sales order was placed. |
| shipping_date | DATE | Date when the order was shipped to the customer. |
| due_date | DATE | Date when payment for the order was due. |
| sales_amount | INT | Total monetary value of the sale for the line item, in whole currency units. |
| quantity | INT | Number of units of the product ordered for the line item. |
| price | INT | Price per unit of the product for the line item, in whole currency units. |

---

## Data Model Summary

The Gold Layer follows a Star Schema approach, where the `fact_sales` table acts as the central fact table and connects to the two dimension tables through surrogate keys.

**Relationships:**

- `fact_sales.product_key` → `dim_products.product_key`
- `fact_sales.customer_key` → `dim_customers.customer_key`

The fact table stores measurable sales information, while the dimension tables provide descriptive context for customers and products.

## Purpose of the Gold Layer

The Gold Layer provides a consolidated, business-oriented, and analysis-ready representation of the data warehouse. Its dimensional model simplifies data retrieval and establishes a foundation for future analytical applications, including Business Intelligence (BI), Machine Learning (ML), and other advanced data processing technologies.

These analytical applications are potential future extensions and are not included in the current project implementation.
