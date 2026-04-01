# API Documentation - Inventory Tracking System

## Base URL
`/api`

## Products
- `GET /products`: Get all products with their categories and total stock.
- `POST /products`: Create a new product.
  - Body: `{ sku, name, category_id, reorder_level }`
- `PUT /products/:id`: Update an existing product.
  - Body: `{ sku, name, category_id, reorder_level }`
- `DELETE /products/:id`: Delete a product.

## Categories
- `GET /categories`: Get all categories.
- `POST /categories`: Create a new category.
  - Body: `{ name, description }`
- `PUT /categories/:id`: Update an existing category.
  - Body: `{ name, description }`
- `DELETE /categories/:id`: Delete a category.

## Warehouses
- `GET /warehouses`: Get all warehouses.
- `POST /warehouses`: Create a new warehouse.
  - Body: `{ name, location }`
- `PUT /warehouses/:id`: Update an existing warehouse.
  - Body: `{ name, location }`
- `DELETE /warehouses/:id`: Delete a warehouse.

## Stock & Transactions
- `GET /stock/product/:productId`: Get stock levels for a specific product across all warehouses.
- `POST /stock/update`: Update stock level and log a transaction.
  - Body: `{ product_id, warehouse_id, change_amount, transaction_type }`
- `GET /stock/transactions`: Get all stock transactions.

## Suppliers
- `GET /suppliers`: Get all suppliers.
- `POST /suppliers`: Create a new supplier.
  - Body: `{ name, contact_name, email, phone, address }`
- `PUT /suppliers/:id`: Update an existing supplier.
  - Body: `{ name, contact_name, email, phone, address }`
- `DELETE /suppliers/:id`: Delete a supplier.

## Customers
- `GET /customers`: Get all customers.
- `POST /customers`: Create a new customer.
  - Body: `{ name, email, phone, address }`
- `PUT /customers/:id`: Update an existing customer.
  - Body: `{ name, email, phone, address }`
- `DELETE /customers/:id`: Delete a customer.
