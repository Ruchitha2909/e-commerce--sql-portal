# 🛒 E-Commerce Sales & Customer Analysis Portal

A comprehensive SQL project demonstrating end-to-end database design and advanced analytical querying for a simulated e-commerce platform.

## 📖 Project Overview

This project constructs a full relational database schema from the ground up, populates it with realistic sample data, and performs complex data analysis to derive key business insights. It showcases proficiency in SQL, including DDL, DML, and sophisticated SELECT queries with joins, aggregation, and conditional logic.

## 🗄️ Database Schema

The database is built around four core tables, showcasing a normalized design:

*   **`customers`**: Stores customer demographic information.
*   **`products`**: Stores product details and pricing.
*   **`orders`** : Serves as the order header table, linking customers to their transactions.
*   **`order_items`**: The order detail table, linking orders to products and capturing quantity and price at the time of sale.

## 📊 Key Analytical Queries

The `analysis.sql` file includes queries to generate the following insights:
*   **Total Sales Revenue**: Overall revenue from completed orders.
*   **Monthly Sales Trends**: Revenue broken down by year and month.
*   **Top-Selling Products**: Rankings of products by units sold and revenue generated.
*   **Customer Lifetime Value (LTV)**: Identification of the top-spending customers.
*   **Sales by Category**: Revenue distribution across product categories.
*   **Market Basket Analysis**: Identification of products frequently purchased together.
*   **Customer Order History**: A detailed view of all orders for a specific customer.

## 🚀 How to Use / Installation

1.  **Clone the repository** to your local machine.
    ```bash
    git clone https://github.com/your-username/your-repository-name.git
    ```
2.  **Open the SQL file** in MySQL Workbench or your preferred SQL client.
3.  **Run the script** sequentially from top to bottom. The file is structured in sections:
    *   **Section 1:** Drops existing tables and creates the new schema.
    *   **Section 2:** Populates all tables with sample data.
    *   **Section 3:** Contains the analytical queries. You can run these individually to see the results.
